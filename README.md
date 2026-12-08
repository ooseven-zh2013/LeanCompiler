# LeanCompiler

只做一件事：用 GitHub Actions 编译大型 Lean 4 仓库。

## 功能

- 指定任意公开 Lean 4 仓库和 ref（分支、标签或 commit）进行构建
- 自动安装 elan，按目标仓库的 `lean-toolchain` 选择 Lean 版本
- 自动检测 Mathlib 依赖并执行 `lake exe cache get`
- 缓存 `.lake`：toolchain 与 `lake-manifest.json` 不变时复用上一次构建
- 可选覆盖 `lean-toolchain`，用指定版本编译
- 构建前清理 runner 磁盘空间（大型项目需要）

## 使用

在 Actions 页面手动触发 **Build Lean project**，或：

```bash
gh workflow run build.yml \
  -f repository=leanprover-community/mathlib4 \
  -f ref=master
```

### 参数

| 输入 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- |
| `repository` | 是 | `leanprover-community/mathlib4` | 目标仓库，格式 `owner/name` |
| `ref` | 是 | `master` | 分支、标签或 commit SHA |
| `toolchain` | 否 | 空 | 覆盖目标仓库的 `lean-toolchain`，如 `leanprover/lean4:v4.37.0` |
| `build-args` | 否 | 空 | 传给 `lake build` 的额外参数，如 `MyLib` |
| `timeout-minutes` | 否 | `360` | 任务超时（托管 runner 上限 6 小时） |

只编译某个模块：

```bash
gh workflow run build.yml -f repository=owner/repo -f ref=main -f build-args=MyLib
```

## 限制

- 只支持公开仓库：工作流使用本仓库的 `GITHUB_TOKEN`，没有其他仓库的读权限。
- GitHub 托管 runner 单个 job 最多 6 小时；全量 Mathlib 在 4 核上通常跑不完，建议改用 larger runner 或 self-hosted，并相应修改 `runs-on`。
- Actions 缓存上限 10 GB/仓库；超出时 GitHub 会跳过保存，不影响构建结果。
- 不会修改目标仓库，只做编译。

## 实现

工作流文件：[`.github/workflows/build.yml`](.github/workflows/build.yml)

核心步骤使用官方 [`leanprover/lean-action`](https://github.com/leanprover/lean-action)：安装 elan → 获取 Mathlib 缓存 → `lake build` → 保存 `.lake` 缓存。
