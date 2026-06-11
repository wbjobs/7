# DownloadThread sync 频率优化设计

## 问题

DownloadProvider 在存储较慢的设备（eMMC/UFS）上下载大文件时速度不理想。瓶颈在 `DownloadThread.updateProgress()` 的调用链上：

- 每 8KB 网络读取后调用 `updateProgress()`
- 每累积 64KB（`MIN_PROGRESS_STEP`）且间隔超过 2s（`MIN_PROGRESS_TIME`）时执行：
  1. `outFd.sync()` — fsync 刷盘（eMMC 上 ~10-50ms）
  2. `writeToDatabaseOrThrow()` — Binder IPC → SQLite 写 → notifyChange

1GB 文件 / 64KB = 16,384 次 sync + DB 写操作，大量时间花在等 I/O。

## 核心不变量

**DB 中 `CURRENT_BYTES` 必须 ≤ 实际已持久化到磁盘的字节数。**

断点续传时，DB 记录了多少字节，文件就必须至少有多少字节已落盘。否则 resume 会跳过未落盘数据，导致文件损坏。

## 方案：纯时间驱动 sync

将 sync 触发条件从字节步进改为时间间隔（30 秒）。sync 和 DB 写保持耦合（sync 后才写 DB），天然满足不变量。

### 改动范围

仅改 2 个文件：

1. **Constants.java** — 新增 `SYNC_INTERVAL_MS = 30_000`
2. **DownloadThread.java** — 重构 `updateProgress()`，新增 `mLastSyncTime` 字段

不改：
- ContentProvider 对外接口
- DownloadInfo / DownloadInfoDelta 结构
- Resume 逻辑（`mCurrentBytes != 0` → resume 路径）
- Chunked transfer encoding 处理
- Content-Length 最终校验

### 改动详情

#### Constants.java

新增常量：

```java
/** Minimum time between fsync calls during download, in milliseconds */
public static final long SYNC_INTERVAL_MS = 30_000;
```

#### DownloadThread.java

1. 新增字段：
```java
private long mLastSyncTime = 0;
```

2. 重构 `updateProgress()` 方法：
   - 速度采样逻辑（500ms EWMA）保持不变
   - 移除原有的 `bytesDelta > MIN_PROGRESS_STEP && timeDelta > MIN_PROGRESS_TIME` 判断
   - 替换为：`if (now - mLastSyncTime >= Constants.SYNC_INTERVAL_MS)` → sync → DB 写 → 更新时间戳
   - `mLastUpdateBytes` 和 `mLastUpdateTime` 字段可移除（不再需要）

3. `transferData(conn)` finally 块：保留最终 `outFd.sync()`（确保所有字节落盘）
4. `run()` finally 块：保留最终 `mInfoDelta.writeToDatabase()`（确保最终状态入库）

### 边界场景

| 场景 | 处理 |
|------|------|
| 下载完成（EOF） | finally 块 sync + 写库，所有字节持久化 |
| 暂停/取消 | `writeToDatabaseOrThrow()` 的 `SELECTION_VALID` 检测外部修改 → 抛 StopRequestException → finally sync+写库 |
| 进程被杀 | DB 中 CURRENT_BYTES = 上次 sync 时字节数 ≤ 实际落盘量 → resume 安全 |
| 快速小文件（<30s） | 中间不触发 sync，仅在 finally 块做一次 |
| Chunked（TOTAL_BYTES=-1） | 不影响 sync 逻辑；`run()` 中在 finally 写库前设置 `mTotalBytes = mCurrentBytes` |
| Resume 路径 | DB 值 ≤ 已落盘量 → lseek 到正确位置 |
| Content-Length 校验 | 在 transferData() 末尾，使用 mCurrentBytes（内存值），不受 sync 频率影响 |

### 性能预期

| 文件大小 | 网速 | 原 sync 次数 | 新 sync 次数 | 减少比例 |
|----------|------|-------------|-------------|----------|
| 1GB | 10MB/s | ~256 | ~3 | 98.8% |
| 1GB | 1MB/s | ~16,384 | ~33 | 99.8% |
| 100MB | 10MB/s | ~25 | ~0 | 100% |
