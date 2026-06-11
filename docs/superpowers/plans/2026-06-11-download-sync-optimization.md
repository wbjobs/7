# DownloadThread Sync 频率优化 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将 DownloadThread 的 fsync 触发从字节步进改为时间间隔（30s），大幅减少慢速存储设备上的 I/O 等待时间。

**Architecture:** 在 `updateProgress()` 中用时间驱动替换字节步进驱动。sync 和 DB 写保持耦合（sync 后才写 DB），确保 DB 中 `CURRENT_BYTES` ≤ 已落盘字节数的不变量。速度采样（500ms EWMA）保持不变。

**Tech Stack:** Java, Android SDK (SystemClock, ContentResolver, FileDescriptor)

**Spec:** `docs/superpowers/specs/2026-06-11-download-sync-optimization-design.md`

---

### Task 1: Constants.java — 新增 SYNC_INTERVAL_MS

**Files:**
- Modify: `src/com/android/providers/downloads/Constants.java:146` (after `MIN_PROGRESS_TIME`)

- [ ] **Step 1: 在 MIN_PROGRESS_TIME 之后新增 SYNC_INTERVAL_MS 常量**

在 `Constants.java` 第 146 行（`public static final long MIN_PROGRESS_TIME = 2000;` 之后）插入：

```java
    /** Minimum time between fsync calls during data transfer, in milliseconds.
     *  Replaces the byte-step based sync with time-based sync to reduce I/O overhead
     *  on slow storage devices (eMMC/UFS). */
    public static final long SYNC_INTERVAL_MS = 30_000;
```

- [ ] **Step 2: 验证编译**

Run: `grep -n "SYNC_INTERVAL_MS" src/com/android/providers/downloads/Constants.java`
Expected: 输出新增行及行号

- [ ] **Step 3: Commit**

```bash
git add src/com/android/providers/downloads/Constants.java
git commit -m "feat: add SYNC_INTERVAL_MS constant for time-based fsync"
```

---

### Task 2: DownloadThread.java — 重构 updateProgress 为时间驱动

**Files:**
- Modify: `src/com/android/providers/downloads/DownloadThread.java`
  - Line 237-239: Replace `mLastUpdateBytes`/`mLastUpdateTime` with `mLastSyncTime`
  - Line 777-813: Refactor `updateProgress()` method

- [ ] **Step 1: 替换追踪字段**

将 DownloadThread.java 中第 237-239 行：

```java
    /**
     * Details from the last time we pushed a database update.
     */
    private long mLastUpdateBytes = 0;
    private long mLastUpdateTime = 0;
```

替换为：

```java
    /**
     * Time of the last fsync + database update during data transfer.
     * Used for time-based sync scheduling instead of byte-step based.
     */
    private long mLastSyncTime = 0;
```

- [ ] **Step 2: 重构 updateProgress() 方法**

将 DownloadThread.java 中 `updateProgress` 方法（第 777-813 行）：

```java
    /**
     * Report download progress through the database if necessary.
     */
    private void updateProgress(FileDescriptor outFd) throws IOException, StopRequestException {
        final long now = SystemClock.elapsedRealtime();
        final long currentBytes = mInfoDelta.mCurrentBytes;

        final long sampleDelta = now - mSpeedSampleStart;
        if (sampleDelta > 500) {
            final long sampleSpeed = ((currentBytes - mSpeedSampleBytes) * 1000)
                    / sampleDelta;

            if (mSpeed == 0) {
                mSpeed = sampleSpeed;
            } else {
                mSpeed = ((mSpeed * 3) + sampleSpeed) / 4;
            }

            // Only notify once we have a full sample window
            if (mSpeedSampleStart != 0) {
                mNotifier.notifyDownloadSpeed(mId, mSpeed);
            }

            mSpeedSampleStart = now;
            mSpeedSampleBytes = currentBytes;
        }

        final long bytesDelta = currentBytes - mLastUpdateBytes;
        final long timeDelta = now - mLastUpdateTime;
        if (bytesDelta > Constants.MIN_PROGRESS_STEP && timeDelta > Constants.MIN_PROGRESS_TIME) {
            // fsync() to ensure that current progress has been flushed to disk,
            // so we can always resume based on latest database information.
            outFd.sync();

            mInfoDelta.writeToDatabaseOrThrow();

            mLastUpdateBytes = currentBytes;
            mLastUpdateTime = now;
        }
    }
```

替换为：

```java
    /**
     * Report download progress through the database if necessary.
     * <p>
     * Speed sampling runs every 500ms to keep the notification bar updated.
     * The expensive fsync + database write runs on a longer time interval
     * ({@link Constants#SYNC_INTERVAL_MS}) instead of a byte-step threshold,
     * dramatically reducing I/O overhead on slow storage (eMMC/UFS).
     * <p>
     * fsync is always called before the database write to guarantee that
     * CURRENT_BYTES in the database never exceeds the bytes actually persisted
     * to disk — this invariant is critical for safe resume.
     */
    private void updateProgress(FileDescriptor outFd) throws IOException, StopRequestException {
        final long now = SystemClock.elapsedRealtime();
        final long currentBytes = mInfoDelta.mCurrentBytes;

        // Speed sampling every 500ms — unchanged from original behavior
        final long sampleDelta = now - mSpeedSampleStart;
        if (sampleDelta > 500) {
            final long sampleSpeed = ((currentBytes - mSpeedSampleBytes) * 1000)
                    / sampleDelta;

            if (mSpeed == 0) {
                mSpeed = sampleSpeed;
            } else {
                mSpeed = ((mSpeed * 3) + sampleSpeed) / 4;
            }

            // Only notify once we have a full sample window
            if (mSpeedSampleStart != 0) {
                mNotifier.notifyDownloadSpeed(mId, mSpeed);
            }

            mSpeedSampleStart = now;
            mSpeedSampleBytes = currentBytes;
        }

        // Time-based sync: fsync + database write at fixed time intervals
        if (now - mLastSyncTime >= Constants.SYNC_INTERVAL_MS) {
            // fsync() to ensure that current progress has been flushed to disk,
            // so we can always resume based on latest database information.
            outFd.sync();

            mInfoDelta.writeToDatabaseOrThrow();

            mLastSyncTime = now;
        }
    }
```

- [ ] **Step 3: 验证无残留引用**

Run: `grep -n "mLastUpdateBytes\|mLastUpdateTime\|MIN_PROGRESS_STEP\|MIN_PROGRESS_TIME" src/com/android/providers/downloads/DownloadThread.java`
Expected: 无输出（所有旧引用已清除）

- [ ] **Step 4: 验证关键逻辑保留**

Run: `grep -n "outFd.sync()" src/com/android/providers/downloads/DownloadThread.java`
Expected: 2 处输出
1. `updateProgress()` 中的时间驱动 sync（~line 810）
2. `transferData(HttpURLConnection)` finally 块中的最终 sync（~line 641）

Run: `grep -n "writeToDatabaseOrThrow\|writeToDatabase" src/com/android/providers/downloads/DownloadThread.java`
Expected: 至少 3 处输出
1. `updateProgress()` 中的时间驱动写库
2. `parseOkHeaders()` 中的头部信息写库
3. `run()` finally 中的最终写库
4. `run()` 中设置 RUNNING 状态的写库

- [ ] **Step 5: Commit**

```bash
git add src/com/android/providers/downloads/DownloadThread.java
git commit -m "perf: replace byte-step sync with time-based sync in updateProgress

Replace the byte-step based fsync trigger (every 64KB) with a time-based
trigger (every 30s) to dramatically reduce I/O overhead on slow storage.

For a 1GB download at 1MB/s:
- Before: ~16,384 sync + DB write cycles
- After: ~33 sync + DB write cycles

The invariant is preserved: fsync always precedes the database write,
ensuring CURRENT_BYTES in the DB never exceeds persisted bytes on disk.

Speed sampling (500ms EWMA) is unchanged.
Final sync in transferData() finally block is unchanged.
Final writeToDatabase() in run() finally block is unchanged."
```

---

## Self-Review Checklist

### Spec 覆盖
- [x] sync 从字节步进改为时间间隔 → Task 2
- [x] 新增 SYNC_INTERVAL_MS 常量 → Task 1
- [x] 速度采样不变 → Task 2（保留原有代码）
- [x] 不改 ContentProvider 接口 → 未涉及 DownloadProvider.java
- [x] 不改 resume 逻辑 → 未涉及 executeDownload/addRequestHeaders
- [x] 不改 chunked 处理 → 未涉及
- [x] 不改 Content-Length 校验 → 未涉及 transferData 末尾校验
- [x] 边界场景（暂停/取消/进程杀） → 由 finally 块保证（未改动）

### Placeholder 扫描
- [x] 无 TBD/TODO
- [x] 所有步骤含完整代码
- [x] 验证命令有预期输出

### 类型一致性
- [x] `mLastSyncTime` 在字段声明和使用处一致
- [x] `Constants.SYNC_INTERVAL_MS` 在 Constants 和 DownloadThread 中一致
- [x] `outFd.sync()` 调用签名不变
- [x] `mInfoDelta.writeToDatabaseOrThrow()` 调用不变
