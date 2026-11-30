# 使用 Xcode 27 ARM runner 打包 fork

GitHub 在多次尝试中未能为 `macos-15` ARM64 任务分配 runner。fork 改用 GitHub 托管的 `xcode-27` ARM64 runner。镜像的默认 Xcode 提供编译系统语音助手所需的 macOS SDK。

### 同步与退役

上游的 macOS ARM64 runner 能稳定分配任务后，可恢复原有 runner 并退役此补丁。参见 [GitHub 托管 runner 列表](https://docs.github.com/en/actions/reference/runners/github-hosted-runners#standard-github-hosted-runners-for-public-repositories)。

### 验证

运行完整候选构建，核对 macOS arm64 安装包和独立服务端的启动检查及发布校验和。
