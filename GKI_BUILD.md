# Android 14 GKI 6.1.172 Kernel (`ab16467005`)

本仓库包含与 Google 官方认证 GKI 内核 **`6.1.172-android14-11-g4538f521463f-ab16467005`** 逐字节一致的源码树、官方精确构建清单 `manifest_16467005.xml` 及 GitHub Actions 云端编译工作流。

## 版本与校验信息

| 项目 | 值 |
|---|---|
| 内核版本 | `6.1.172-android14-11-g4538f521463f-ab16467005` |
| 构建时间 | `#1 SMP PREEMPT Tue Sep 29 05:28:12 UTC 2026` |
| AOSP 分支 / Tag | `android14-6.1-2026-06` / `android14-6.1-2026-06_r13` |
| AOSP Commit SHA-1 | `4538f521463f967e11dfad96246e969afef69670` |
| 验证 Git Tree SHA-1 | `93847268336a38b53a0c2812a699545370cb9463` |
| Google CI Build | https://ci.android.com/builds/submitted/16467005/kernel_aarch64/latest |
| 官方 `Image.gz` SHA-256 | `d14ebcf3caab8946ce218f235eece70061829cb1afeea9ba21a555d2edbebbab` |
| 官方 `Image` SHA-256 | `13b0363c30c6f50c3b506a6f870ebb076c5aab900df12f8645c9cd8c52296a53` |
| 官方 `/proc/config.gz` SHA-256 | `1ae317d7c28b6dbcf156942266c37abfac12384de5ba827a367fae2ffaad8052` |

## 分支说明

- `android14-6.1-2026-06` 与 Tag `android14-6.1-2026-06_r13`：纯净未修改的 AOSP 内核源码树（Tree SHA 与上游完全一致）。
- `main`：基于上述源码树，额外添加了 `manifest_16467005.xml`、`.github/workflows/build-gki.yml` 和本说明文档（未改动任何上游内核文件）；后续可以直接在 `main` 或新分支上打补丁（如 KernelSU / SuSFS 等）。

## 使用方式

### 1. GitHub Actions 云端一键编译（推荐）
1. 打开本仓库 **Actions** → **Build Android 14 GKI 6.1.172 (ab16467005)**；
2. 点击 **Run workflow**，按需选择 `lto`（`thin` 较快 / `full` 与官方一致）及 `kmi_strict`（打自定义补丁或 KSU 时可设为 `false`）；
3. 编译完成后在 Artifacts 下载 `Image`、`Image.gz`、`boot-gz.img` 及 `SHA256SUMS.txt`。

> 注：Google 预编译工具链（Clang 17.0.2 `r487747c`、Bazel、JDK11、NDK 等）因单文件超过 GitHub 100 MB 限制未直接存入 Git，构建工作流会按 `manifest_16467005.xml` 锁定的精确版本自动从 Google AOSP 拉取。

### 2. Linux / WSL2 本地同步完整编译环境
```bash
mkdir gki-16467005 && cd gki-16467005
repo init -u https://android.googlesource.com/kernel/manifest -b common-android14-6.1-2026-06
cp /path/to/manifest_16467005.xml .repo/manifests/manifest_16467005.xml
repo init -m manifest_16467005.xml
repo sync -c --no-tags -j$(nproc)
tools/bazel run --config=stamp //common:kernel_aarch64_dist -- --destdir=out/dist
```