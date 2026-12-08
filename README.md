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

### 网页操作

1. 打开 [Actions](https://github.com/ooseven-zh2013/LeanCompiler/actions) 页，左侧选 **Build Lean project**。
2. 点 **Run workflow**，填写：
   - `repository`：目标仓库，格式 `owner/name`
   - `ref`：目标分支、标签或 commit SHA
   - 其他项按需填写，留空即可
3. 点绿色 **Run workflow**，进入运行页看 **Build** 步骤日志。

### 命令行

```bash
gh workflow run build.yml -R ooseven-zh2013/LeanCompiler --ref main \
  -f repository=leanprover-community/mathlib4 \
  -f ref=master
```

注意：`--ref main` 是 LeanCompiler 自己的工作流分支；目标仓库的版本要用 `-f ref=` 指定。

### 参数

| 输入 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- |
| `repository` | 是 | `leanprover-community/mathlib4` | 目标仓库，格式 `owner/name` |
| `ref` | 是 | `master` | 目标分支、标签或 commit SHA |
| `toolchain` | 否 | 空 | 覆盖目标仓库的 `lean-toolchain`，如 `leanprover/lean4:v4.37.0` |
| `build-args` | 否 | 空 | 传给 `lake build` 的额外参数，如 `MyLib` |
| `timeout-minutes` | 否 | `360` | 任务超时（托管 runner 上限 6 小时） |

只编译某个模块：

```bash
gh workflow run build.yml -R ooseven-zh2013/LeanCompiler --ref main \
  -f repository=owner/repo -f ref=main -f build-args=MyLib
```

查看最近运行和失败日志：

```bash
gh run list -R ooseven-zh2013/LeanCompiler -w build.yml -L 5
gh run view <run-id> -R ooseven-zh2013/LeanCompiler --log-failed
```

## 免费额度与性能

- 仓库为 public，使用 GitHub 标准托管 runner，Actions 分钟数不计量（免费）。
- 标准 runner：4 vCPU / 16 GB 内存，单 job 最多 6 小时。
- 已按免费版可用的配置优化：清理预装 SDK 腾磁盘、自动拉 Mathlib 预编译缓存、缓存 `.lake`、构建前检查磁盘空间。
- 免费额度无法突破 6 小时；Mathlib 全量或更大的项目需要 self-hosted runner（改 `runs-on`）或付费 larger runner。

## 限制

- 只支持公开仓库：工作流使用本仓库的 `GITHUB_TOKEN`，没有其他仓库的读权限。
- Actions 缓存上限 10 GB/仓库；超出时 GitHub 会跳过保存，不影响构建结果。
- 不会修改目标仓库，只做编译；默认只跑 `lake build`，不跑 test/lint。
- 编译通过只表示 Lean 接受了代码，不代表定理在语义上正确。

## 实现

工作流文件：[`.github/workflows/build.yml`](.github/workflows/build.yml)

核心步骤使用官方 [`leanprover/lean-action`](https://github.com/leanprover/lean-action)：安装 elan → 获取 Mathlib 缓存 → `lake build` → 保存 `.lake` 缓存。
