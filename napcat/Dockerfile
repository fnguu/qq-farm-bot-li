# NapCat 基础镜像：从 Ubuntu 22.04 自行构建（不再依赖已从 Docker Hub 下架的
# mlikiowa/napcat-docker，该仓库 2026-11-16 被删除，pull 必失败）。
#
# 构建输入只有公开源，均可通过 --build-arg 覆盖：
#   - 底座镜像      UBUNTU_IMAGE      ubuntu:22.04（Docker Hub 官方）
#   - Linux QQ 安装包 LINUXQQ_URL      腾讯 CDN，当前钉在 3.2.36-55723 amd64
#   - NapCat 本体   NAPCAT_VERSION    NapCat.Shell.zip，钉在归档仓库 XingYunStar/NapCatQQ 的 v4.18.42
#   - NapCat 入口脚本与配置模板：napcat/assets/（从官方 v4.18.19 镜像原样提取，随仓库分发）
#
# 注意：
#   - 腾讯 CDN 会定期清理旧版本安装包；如果 LINUXQQ_URL 返回 404/403，请从
#     https://im.qq.com/linuxqq/index.shtml 或 AUR linuxqq 的 PKGBUILD 取新地址覆盖。
#   - 升级 NAPCAT_VERSION 时必须同步更新 NAPCAT_SHELL_SHA256（否则校验失败）。
#   - 容器必须以 root 启动：entrypoint.sh 需要 mount/usermod/chown，再用 gosu 降权跑 QQ。

ARG UBUNTU_IMAGE=ubuntu:22.04
FROM ${UBUNTU_IMAGE}

ARG DEBIAN_FRONTEND=noninteractive
ARG TZ=Asia/Shanghai
ARG LINUXQQ_URL=https://qqdl.gtimg.cn/qqfile/QQNT/9.9.38/beta/1f13231a/linuxqq_3.2.36-55723_amd64.deb
ARG NAPCAT_VERSION=v4.18.42
ARG NAPCAT_SHELL_SHA256=02e5ff0f79916c1e04c81c1b4590056406fb4293f1f1300c955e71fd08b2829d

ENV TZ=${TZ} \
    LANG=C.UTF-8 \
    FFMPEG_PATH=/usr/bin/ffmpeg

# 1) 运行依赖：官方 napcat-docker 所需库 + entrypoint 用到的工具（gosu/unzip/jq/ffmpeg/Xvfb）
RUN set -eux; \
    ln -snf "/usr/share/zoneinfo/${TZ}" /etc/localtime; \
    echo "${TZ}" > /etc/timezone; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        ca-certificates curl jq unzip tzdata gosu sed \
        libnss3 libnotify4 libsecret-1-0 libgbm1 xvfb libasound2 \
        fonts-wqy-zenhei gnutls-bin libglib2.0-dev libdbus-1-3 libgtk-3-0 \
        libxss1 libxtst6 libatspi2.0-0 libx11-xcb1 ffmpeg dbus-user-session; \
    rm -rf /var/lib/apt/lists/*; \
    useradd --no-log-init -d /app -s /bin/sh -u 1000 napcat; \
    mkdir -p /app/napcat/config /app/napcat/plugins /app/.config/QQ

# 2) 安装 Linux QQ（apt 自动补齐 deb 依赖）
RUN set -eux; \
    curl -fsSL --retry 3 --retry-delay 3 --connect-timeout 30 -o /tmp/linuxqq.deb "${LINUXQQ_URL}"; \
    cd /tmp; \
    apt-get update; \
    apt-get install -y --no-install-recommends ./linuxqq.deb; \
    rm -f /tmp/linuxqq.deb; \
    rm -rf /var/lib/apt/lists/*; \
    test -x /opt/QQ/qq; \
    echo "(async () => {await import('file:///app/napcat/napcat.mjs');})();" > /opt/QQ/resources/app/loadNapCat.js; \
    sed -i 's|"main": "[^"]*"|"main": "./loadNapCat.js"|' /opt/QQ/resources/app/package.json; \
    grep -q 'loadNapCat.js' /opt/QQ/resources/app/package.json

# 3) NapCat 入口脚本与配置模板（官方 NapCat-Docker 的 entrypoint.sh + templates/）
COPY napcat/assets/entrypoint.sh /app/entrypoint.sh
COPY napcat/assets/templates /app/templates
RUN chmod +x /app/entrypoint.sh

# 4) NapCat 本体：固定版本 + sha256 校验，避免构建结果漂移
RUN set -eux; \
    curl -fsSL --retry 3 --retry-delay 3 --connect-timeout 30 \
        -o /app/NapCat.Shell.zip \
        "https://github.com/XingYunStar/NapCatQQ/releases/download/${NAPCAT_VERSION}/NapCat.Shell.zip"; \
    echo "${NAPCAT_SHELL_SHA256}  /app/NapCat.Shell.zip" | sha256sum -c -; \
    unzip -tq /app/NapCat.Shell.zip > /dev/null

# 5) QQ 扫码取码插件（qq-miniapp-openauth）与自定义入口（生成 token、注入插件白名单、再交给官方 entrypoint）
COPY napcat/plugins/qq-miniapp-openauth /opt/qq-farm-bot/qq-miniapp-openauth
COPY napcat/docker-entrypoint.sh /usr/local/bin/qq-farm-napcat-entrypoint
RUN chmod +x /usr/local/bin/qq-farm-napcat-entrypoint

VOLUME ["/app/napcat/config", "/app/.config/QQ"]
EXPOSE 6099
ENTRYPOINT ["/usr/local/bin/qq-farm-napcat-entrypoint"]
