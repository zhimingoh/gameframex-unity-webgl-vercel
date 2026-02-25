# Unity WebGL 自动构建并部署到 Vercel（中文执行文档）

本仓库提供 Unity WebGL 自动化构建与 Vercel 部署的完整模板，包含 HybridCLR 与 YooAsset 的可选步骤，适配 Unity 2019.4.40f1。按本文档完成配置后，主分支推送即可触发构建并部署，且运行时可从 CDN 拉取远程资源。

## 目录
- 目标与结果
- 前置条件
- 步骤一：本地准备（Unity 项目设置）
- 步骤二：GitHub Actions 配置
- 步骤三：Vercel 配置
- 步骤四：CDN 配置（YooAsset 远程资源）
- 运行与验证
- 故障排查
- 验收清单

## 目标与结果
- push 到 `main` 自动触发 Unity WebGL 构建
- 构建产物上传为 GitHub Actions artifact
- 自动部署到 Vercel 并返回可访问 URL
- 运行时从 CDN 拉取资源（YooAsset 远程资源）

## 前置条件
- Unity 2019.4.40f1 已安装
- Unity 项目已能在本地成功构建 WebGL
- 需要配置以下密钥（GitHub 仓库 Secrets）
  - `UNITY_LICENSE`（推荐只用此项）或 `UNITY_EMAIL` + `UNITY_PASSWORD` + `UNITY_SERIAL`
  - `VERCEL_TOKEN`
  - `VERCEL_ORG_ID`
  - `VERCEL_PROJECT_ID`
  - `CDN_BASE_URL`（可选，YooAsset 远程资源地址）

## 步骤一：本地准备（Unity 项目设置）
1. 在 Unity 2019.4.40f1 中打开项目，确认可手动构建 WebGL。
2. 确认 WebGL 构建输出目录为 `Build/WebGL`。
3. 将构建入口脚本放到 Unity 可识别的 Editor 目录：
   - CI 会在构建前自动把 `scripts/ci/BuildWebGL.cs` 复制到 `Assets/Editor/CI/BuildWebGL.cs`。
   - 本地构建时也建议放在 `Assets/Editor/CI/BuildWebGL.cs`。
4. 可选：HybridCLR
   - 如果项目使用 HybridCLR，请确认已有可调用的静态方法，例如 `HybridCLR.Editor.Commands.PrebuildCommand.GenerateAll`。
   - 如果你项目的方法名不同，请在工作流中修改 `HYBRIDCLR_METHOD`。
5. 可选：YooAsset
   - 如果项目使用 YooAsset，请确认已有可调用的静态方法，例如 `YooAsset.Editor.AssetBundleBuilder.BuildBundles`。
   - 如果你项目的方法名不同，请在工作流中修改 `YOOASSET_METHOD`。

## 步骤二：GitHub Actions 配置
工作流文件：`.github/workflows/unity-webgl-vercel.yml`

### 关键参数
- `UNITY_VERSION`: `2019.4.40f1`
- `BUILD_TARGET`: `WebGL`
- `BUILD_PATH`: `Build`
- `BUILD_NAME`: `WebGL`
- `BUILD_METHOD`: `CI.BuildWebGL.Build`
- `ENABLE_HYBRIDCLR`: `true|false`（默认 `false`）
- `ENABLE_YOOASSET`: `true|false`（默认 `false`）
- `HYBRIDCLR_METHOD`: HybridCLR 入口方法名（按项目实际修改）
- `YOOASSET_METHOD`: YooAsset 入口方法名（按项目实际修改）

### Secrets（必须设置）
在 GitHub 仓库 `Settings -> Secrets and variables -> Actions` 中设置：
- `UNITY_LICENSE`（推荐）
- 或 `UNITY_EMAIL`、`UNITY_PASSWORD`、`UNITY_SERIAL`
- `VERCEL_TOKEN`
- `VERCEL_ORG_ID`
- `VERCEL_PROJECT_ID`
- `CDN_BASE_URL`（可选，YooAsset 远程资源地址）

### 触发方式
1. push 到 `main` 自动触发
2. 手动触发 `workflow_dispatch`，可选择是否开启 HybridCLR/YooAsset 步骤

## 步骤三：Vercel 配置
- `vercel.json` 中配置静态托管，入口为 `Build/WebGL/index.html`。
- 部署动作使用 `amondnet/vercel-action`，默认以 `--prod` 方式发布。

## 步骤四：CDN 配置（YooAsset 远程资源）
- 在 GitHub Secrets 中配置 `CDN_BASE_URL`，例如 `https://cdn.example.com/game`。
- 运行时读取 `CDN_BASE_URL` 并传给 YooAsset 的远程地址（具体逻辑由项目侧实现）。
- 若使用 YooAsset 的 Host 模式，请在 CI 中完成资源构建并上传到 CDN（可在 `YOOASSET_METHOD` 中实现上传）。

## 运行与验证
1. `git push origin main`
2. GitHub Actions 触发构建
3. Workflow 中完成 WebGL 构建并上传 artifact
4. 使用 Vercel Action 部署并输出访问 URL
5. 访问 URL 验证 WebGL 页面加载
6. 查看网络请求确认远程资源从 CDN 拉取

## 故障排查
- 构建失败：
  - 检查 Unity 版本是否为 2019.4.40f1
  - 检查 `UNITY_LICENSE` 或账号序列是否有效
  - 检查构建方法 `CI.BuildWebGL.Build` 是否可被编辑器执行
- HybridCLR 失败：
  - 确认 HybridCLR 安装与配置正确
  - 确认 `HYBRIDCLR_METHOD` 指向实际可执行的方法
- YooAsset 失败：
  - 确认 YooAsset 构建命令存在
  - 确认 `YOOASSET_METHOD` 指向实际可执行的方法
  - 确认 `CDN_BASE_URL` 已设置
- 部署失败：
  - 检查 `VERCEL_TOKEN/ORG_ID/PROJECT_ID`
  - 确认 Vercel 项目为静态托管
  - 确认 `vercel.json` 中路由与产物路径一致

## 验收清单
- push main => build => deploy => accessible URL => runtime resource pull from CDN
