
# ==========================================
# BUILD STAGE
# ==========================================

FROM node:24-alpine AS builder

WORKDIR /app

# Native build dependencies for better-sqlite3
RUN apk add --no-cache python3 make g++

# Install production dependencies
COPY package*.json ./

RUN npm install --omit=dev --no-audit --no-fund

# ==========================================
# RUNTIME STAGE
# ==========================================

FROM node:24-alpine

# Install Tini and remove npm/npx from runtime image
RUN apk add --no-cache tini \
    && rm -rf /usr/local/lib/node_modules/npm \
              /usr/local/bin/npm \
              /usr/local/bin/npx

WORKDIR /app

# Create non-root application user
RUN addgroup -S -g 10001 skyvault \
    && adduser -S -D -H -u 10001 -G skyvault skyvault

# Copy production dependencies
COPY --from=builder /app/node_modules ./node_modules

# Copy application source
COPY . .

# Create application directories and set permissions
RUN mkdir -p /app/data /app/logs \
    && chown -R skyvault:skyvault /app

# Run as non-root user
USER skyvault

# Application configuration
ENV NODE_ENV=production
ENV PORT=5000

EXPOSE 5000

# Container health check
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD node -e "require('http').get('http://localhost:5000/health', r => process.exit(r.statusCode === 200 ? 0 : 1)).on('error', () => process.exit(1))"

# Init process
ENTRYPOINT ["/sbin/tini", "--"]

# Start application
CMD ["node", "src/server.js"]
