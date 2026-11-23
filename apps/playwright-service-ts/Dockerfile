FROM node:22.23.5-slim@sha256:e9f565d32859f0cbfb52125eafe8be39390f24dac302dc3cdf566e8ba3ab21ee

ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
ENV CI=true

RUN corepack enable && corepack prepare pnpm@11.4.0 --activate

# X11 / VNC stack: the browser runs headful on a virtual display, which is
# markedly harder to fingerprint as automation than headless mode.
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        tigervnc-standalone-server \
        xterm \
        fonts-liberation \
        fonts-wqy-zenhei \
        fonts-wqy-microhei \
        fonts-noto-cjk \
        xfonts-base \
        xfonts-75dpi \
        xfonts-100dpi \
        xfonts-scalable \
        ca-certificates \
        procps \
        curl && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/*

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

WORKDIR /usr/src/app
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
RUN pnpm install --frozen-lockfile

COPY . .

ENV PLAYWRIGHT_BROWSERS_PATH=/usr/local/share/playwright

# Install patchright's Chrome (drop-in playwright fork with stealth patches)
RUN pnpm exec patchright install chrome --with-deps

RUN pnpm run build

ARG PORT=3000
ARG VNC_PORT=5900
ENV PORT=${PORT}
ENV VNC_PORT=${VNC_PORT}
ENV DISPLAY=:1

EXPOSE ${PORT} ${VNC_PORT}

ENTRYPOINT [ "/entrypoint.sh" ]
CMD [ "pnpm", "start" ]
