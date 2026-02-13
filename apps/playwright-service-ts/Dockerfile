FROM node:18-bookworm

# Install noVNC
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
        wget \
        ca-certificates && \
    apt-get autoremove -y && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/*

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

# Install dependencies
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install

# Install Playwright dependencies
ENV PLAYWRIGHT_BROWSERS_PATH=/usr/local/share/playwright
RUN npx patchright install chrome --with-deps

# Build
COPY . .
RUN npm run build

ARG PORT=3000 VNC_PORT=5900
ENV PORT=${PORT} VNC_PORT=${VNC_PORT} DISPLAY=:1

EXPOSE ${PORT} ${VNC_PORT}

ENTRYPOINT [ "/entrypoint.sh" ]
CMD [ "npm", "start" ]
