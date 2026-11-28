# Staging image. Pin a verified image digest before release.
FROM node:22-bookworm-slim
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY gateway/ ./gateway/
RUN mkdir -p /data && chown node:node /data
ENV NODE_ENV=production
USER node
EXPOSE 8765
ENTRYPOINT ["node", "gateway/server.js"]
CMD ["--host", "0.0.0.0", "--port", "8765", "--db", "/data/remote-mcp.db"]
