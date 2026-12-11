# 📌 内置上游版本记录（UPSTREAM-VERSIONS）

> 2026-12-12 起，两个上游项目的源码**固化在本仓库内**，运行时不再 `git clone` 上游。
> 上游更新需要**手动升级**：拉新版覆盖源码目录 → 真机验证 → 提交。本文件记录当前基线与升级流程。

## 当前锁定版本（均已真机验证可用）

| 源码目录 | 上游仓库 | 固化的 commit | 上游发布日期 | 验证记录 |
|---|---|---|---|---|
| `lottery-src/` | [shanmiteko/LotteryAutoScript](https://github.com/shanmiteko/LotteryAutoScript) | `accfb8ba5502688b96fcac6f47d58042b2fcadba` | 2026-11-04（main HEAD） | 2026-12-11 check×2 / start×2 / 中奖检测 / 飞书推送全部实测正常 |
| `bilitool-src/` | [RayWangQvQ/BiliBiliToolPro](https://github.com/RayWangQvQ/BiliBiliToolPro) | `b7fa477e547f82fd29ef5671da6ec74ffec3df65` | 2026-11-15（main HEAD） | 2026-12-11 dispatch `Daily&VipBigPoint&Manga&Silver2Coin&VipPrivilege` 五任务全真实执行、dotnet 退出码 0 |

## 为什么固化

- 上游 `RunTasks` 按 `&` 分隔的约定变更曾导致日常任务**启动即崩且静默一周**（2026-12-11 修复）。
- 运行时拉上游 main = 上游任何变更直接作用于生产定时任务，无缓冲、无测试窗口。
- 固化后：升级节奏由维护者手动控制，每次升级都过一遍真机验证再上线。

## 升级流程（推荐：跑 update 任务）

**Actions → update → Run workflow → target 选 both（或单选 lottery / bilitool）**。该任务自动完成：拉上游最新 main → 对比版本表 → 有变化才替换内置源码目录（保持上游原样，仅去 `.git`/`.github`）→ 更新本文件版本表（验证记录列改「⚠️ 待真机验证」）→ commit + push（github-actions[bot] 身份）。

**跑完 update 后必做的回归验证**：

1. Actions → **动态抽奖** → Run workflow → `cmd=check`（~3 分钟）
2. Actions → **B站日常任务** → Run workflow → `tasks=Test`（~5 分钟）
3. 日志确认无「程序异常终止」、无 `MSB3073`、退出码 0，通过后把版本表「验证记录」列补上；有异常直接 revert update 的 commit 回滚

<details>
<summary>手工升级方法（备用，update 任务不可用时）</summary>

```bash
# 1. 拉上游新版（以 LotteryAutoScript 为例）
git -C /tmp clone --depth 1 https://github.com/shanmiteko/LotteryAutoScript.git las-new
cd las-new && git rev-parse HEAD        # 记下新 commit 填入本文件

# 2. 覆盖内置源码（务必删除上游 .git 与 .github，防止污染本仓库）
rm -rf lottery-src && cp -r /tmp/las-new lottery-src
rm -rf lottery-src/.git lottery-src/.github

# 3. 对照本文件更新「当前锁定版本」表

# 4. 真机验证（Actions → 手动 dispatch，勾 force）：
#    lottery.yml   → cmd=check（轻量，~3 分钟）
#    bilitool.yml  → tasks=Test（轻量，~5 分钟）或完整 Daily 组合

# 5. 提交必须用 git add -f（上游嵌套 .gitignore 会挡部分源码文件，如
#    lottery-src/lib/data/env.js、kustomization.yaml），否则会漏文件
# 6. 日志确认无「程序异常终止」、退出码 0 后，push
```
</details>

## 升级检查清单

- [ ] 上游 `CHANGELOG.md` / 新提交 diff 是否涉及配置项、任务名、分隔符、CLI 参数变更
- [ ] `appsettings.json`（bilitool）与 `my_config.example.js` / `env.example.js`（lottery）字段是否与本仓库注入逻辑（`lottery/inject-cookie.js`、workflow 的 `Ray_*` env）兼容
- [ ] .NET / Node 版本要求是否变化（workflow 中 `setup-dotnet 10.0.x` / `setup-node 18`）
- [ ] 覆盖 bilitool-src/ 后确认 workflow env 保留 `HUSKY: 0`（内置源码无 .git，缺失会导致 `dotnet husky install` 构建失败 MSB3073）
- [ ] 真机 dispatch 验证通过
- [ ] 本文件版本表已更新