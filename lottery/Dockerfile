# =============================================================================
# LotteryAutoScript 容器镜像
# 上游：https://github.com/shanmiteko/LotteryAutoScript  (Node.js, GPL-3.0)
# -----------------------------------------------------------------------------
# 构建策略：上游源码已固化在仓库 lottery/lottery-src/（保持上游原样，仅去 .git/.github），
#   构建时直接 COPY 进镜像，不再 git clone 上游——版本可预测、可复现，上游变更不会
#   偷偷改变行为。升级：跑仓库的 update workflow（见 UPSTREAM-VERSIONS.md），跑完重新
#   `docker compose build lottery` 即可。源码零修改，定制全走外挂胶水层/运行时注入。
# 运行时：cron 按类人类作息定时跑 start/check，Express 状态页常驻 3000 端口。
# =============================================================================
FROM node:18-slim

WORKDIR /app

# 安装运行期系统依赖：cron(定时) ca-certificates tzdata(时区)
# 设置时区为 Asia/Shanghai，确保 crontab 里的时间按北京时间执行（非 UTC）
ENV TZ=Asia/Shanghai
RUN apt-get update \
    && apt-get install -y --no-install-recommends cron ca-certificates tini tzdata \
    && ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime \
    && rm -rf /var/lib/apt/lists/*

# 使用固化的 LotteryAutoScript 源码并安装依赖
# （源码保持上游原样；env.js / my_config.js 运行时由 cookie-sync/entrypoint 注入，不固化）
COPY lottery-src/ .
RUN npm install --omit=dev

# 外挂胶水层：状态页 + 飞书推送 + 任务包装脚本（不侵入上游源码）
COPY status-server.js ./status-server.js
COPY notify-feishu.js ./notify-feishu.js
COPY run-task.sh ./run-task.sh
RUN npm install express --no-save && chmod +x ./run-task.sh

# 类人类作息定时任务（早中晚活跃时段，避开 0-7 点睡眠期）
COPY crontab-lottery /etc/cron.d/lottery
RUN chmod 0644 /etc/cron.d/lottery \
    && crontab /etc/cron.d/lottery

# 入口脚本：软链接配置 + 启动 cron + 前台跑状态页
COPY entrypoint.sh ./entrypoint.sh
RUN chmod +x ./entrypoint.sh

EXPOSE 3000

# tini 作为 1 号进程，正确回收子进程信号
ENTRYPOINT ["/usr/bin/tini", "--", "./entrypoint.sh"]
