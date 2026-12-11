# 📌 内置上游版本记录（UPSTREAM-VERSIONS）

> 2026-12-12 起，LotteryAutoScript 的源码**固化在本仓库 `lottery/lottery-src/`**，Docker build 不再 clone 上游。
> 上游更新需要**手动升级**：跑 update workflow → 重新 build → 真机验证。本文件记录当前基线与升级流程。

## 当前锁定版本（均已真机验证可用）

| 源码目录 | 上游仓库 | 固化的 commit | 上游发布日期 | 验证记录 |
|---|---|---|---|---|
| `lottery/lottery-src/` | [shanmiteko/LotteryAutoScript](https://github.com/shanmiteko/LotteryAutoScript) | `accfb8ba5502688b96fcac6f47d58042b2fcadba` | 2026-11-04（main HEAD） | 2026-12-11 check×2 / start×2 / 中奖检测 / 飞书推送全部实测正常（同源码在姊妹仓 WebAction 实测） |

**bilitool（BiliBiliToolPro Web 面板）不固化**：使用官方镜像 `ghcr.io/raywangqvq/bili_tool_web`，锁版本用 `.env` 里的 `BILITOOL_TAG`（如 `BILITOOL_TAG=v2.1.2`，`latest` 跟随上游正式发布）。日常任务在面板内配置，不经脚本传参。

## 为什么固化

- Dockerfile build 时 `git clone` 上游 main = 任何时候 build 镜像，拉到的都是上游当时的状态——版本不可预测、不可复现，上游变更会悄悄改变行为。
- 固化后：升级节奏由维护者手动控制（update workflow 一键），每次升级都过一遍真机验证再上线。
- 上游均为 GPL 系开源，固化复制保留 LICENSE 与上游致谢即合规（本仓库已满足）。

## 升级流程（推荐：跑 update 任务）

**Actions → update → Run workflow**（无需参数）。该任务自动完成：拉上游最新 main → 对比版本表 → 有变化才替换 `lottery/lottery-src/`（保持上游原样，仅去 `.git`/`.github`）→ 更新本文件版本表（验证记录列改「⚠️ 待真机验证」）→ commit + push（github-actions[bot] 身份）。

**跑完 update 后必做的回归验证**：

1. 服务器上 `docker compose build lottery && docker compose up -d lottery`（重新构建并重启容器）
2. 容器内跑一次 `./run-task.sh check`（或等下一次 cron 08:33 自动跑），确认日志无「程序异常终止」、飞书卡片正常
3. 通过后把版本表「验证记录」列补上；有异常直接 revert update 的 commit 回滚，再 build 一次即回到旧版

<details>
<summary>手工升级方法（备用，update 任务不可用时）</summary>

```bash
# 1. 拉上游新版
git -C /tmp clone --depth 1 https://github.com/shanmiteko/LotteryAutoScript.git las-new
cd las-new && git rev-parse HEAD        # 记下新 commit 填入本文件

# 2. 覆盖固化目录（务必删除上游 .git 与 .github，防止污染本仓库）
rm -rf lottery/lottery-src && cp -r /tmp/las-new lottery/lottery-src
rm -rf lottery/lottery-src/.git lottery/lottery-src/.github

# 3. 对照本文件更新「当前锁定版本」表

# 4. 提交必须用 git add -f（上游嵌套 .gitignore 会挡部分源码文件，如
#    lib/data/env.js），否则会漏文件；提交前 diff -r 与上游全量比对

# 5. 服务器重新 build + 跑 check 验证，日志确认无「程序异常终止」后收尾
```
</details>

## 升级检查清单

- [ ] 上游 `CHANGELOG.md` / 新提交 diff 是否涉及配置项、任务名、命令行参数变更
- [ ] `my_config.example.js` / `env.example.js` 字段是否与本仓库注入链路（cookie-sync 写 env.js、entrypoint 软链接）兼容
- [ ] Node 版本要求是否变化（Dockerfile 基于 `node:18-slim`）
- [ ] build 后跑 `run-task.sh check` 验证通过
- [ ] 本文件版本表已更新