# Wanwei Buddy 构建与发布

本公开仓库保存构建工作流。应用源码保存在私有仓库 `jinmatao666/dsh_new_dsk`，由 GitHub Actions 在运行时使用只读部署密钥临时检出，不提交到本仓库。

## 首次配置

1. 在源码仓库的 **Settings → Deploy keys** 添加本构建仓库的专用公钥，不勾选 **Allow write access**。
2. 在本仓库 **Settings → Secrets and variables → Actions** 添加 Secret `SOURCE_REPO_SSH_KEY`，值为配套的完整私钥。
3. 运行 **Verify source access**，`source_ref` 默认 `new-version`；确认通过后使用下面的构建工作流。

工作流运行分支选择本仓库的 `main`；`source_ref` 指私有源码仓库的分支、标签或提交 SHA。这两处不是同一个分支选择。

## Build single-exe

进入 **Actions → Build single-exe → Run workflow**。

| 参数 | 含义 |
| --- | --- |
| `source_ref` | 源码版本，默认 `new-version` |
| `targets` | 留空构建全部四个目标；也可填写下面目标的逗号分隔子集 |

支持目标：`node24-linux-x64`、`node24-linux-arm64`、`node24-macos-arm64`、`node24-win-x64`。

例如只构建 Windows：`targets=node24-win-x64`。

沿用源码仓库原流程，最终 Artifacts 为一个 Python SDK wheel 和所选平台的运行时 wheel（`.whl`）；裸可执行文件用于构建与安装测试，不单独上传。该工作流不发布 GitHub Release，也不发布 PyPI。版本号从源码仓库解析，各任务构建同一次解析出的源码提交。

保留原始 wheel 安装、黑盒测试和平台兼容性校验。手动运行不启用原流程中仅供 `ci=true` 调用时使用的真实 API 测试。

## Wanwei Buddy desktop

进入 **Actions → Wanwei Buddy desktop → Run workflow**。

| 参数 | 含义与默认值 |
| --- | --- |
| `build_scope` | `all` 构建五个桌面目标；`kylin` 仅构建麒麟兼容包；默认 `all` |
| `source_ref` | 源码版本，默认 `new-version` |
| `version` | 安装包版本号，不加 `v`；默认 `1.0.2` |
| `brand_config` | 源码中的品牌 JSON 路径；留空使用项目默认品牌 |
| `official_release` | 项目正式版标记，默认关闭 |
| `publish_github_release` | 构建成功后发布安装包到本仓库 Releases，默认关闭 |
| `build_update_bundles` | 生成签名更新包，默认关闭，需要额外签名配置 |
| `build_kylin` | 附加麒麟兼容构建，默认开启 |

`all` 包含 Windows x64、macOS ARM64、macOS Intel x64、Linux x64 和 Linux ARM64。勾选 `build_kylin` 时，还包含麒麟兼容 x64/ARM64 构建。依赖的 `wanwei-kylin.yml` 已放在本仓库，由桌面流程传入源码读取 Secret。

安装包从对应运行记录的 **Artifacts** 下载。开启 Release 发布且相关任务满足成功条件时，发布位置为**本仓库**，标签为 `wanwei-v<version>`。麒麟单独构建模式仅上传 Artifacts，不会执行桌面 Release 发布。

名称带 `wanwei-kylin-evidence` 的 Artifact 是构建诊断资料，不是安装包；应查看对应任务状态和安装文件判断构建结果。

## 可选变量与更新签名

在本仓库 Actions Variables 设置 `DSH_ONEAPI_URL` 可替换安装包内的服务地址；未设置时沿用原流程的 `http://ac.zjugis.com:3300`。

生成签名更新包前，在本仓库配置 Secrets `TAURI_SIGNING_PRIVATE_KEY`、`TAURI_SIGNING_PRIVATE_KEY_PASSWORD`，以及 Variable `DSH_DESKTOP_UPDATE_PUBLIC_KEY`。源码仓库的 Secrets 不会自动复制到这里。

## 运行与维护

- Artifacts 保留 **1 天**，请及时下载；已发布的 Release 附件单独保留。
- 本公开仓库的构建缓存已关闭。
- 两条主要工作流由手动触发；源码仓库的提交不会自动启动本仓库构建。
- `Build single-exe` 还保留可复用工作流入口；调用方需要传入源码读取 Secret。
- 源码中的编译命令、目录结构或依赖发生变化时，需要同步更新本仓库工作流。
