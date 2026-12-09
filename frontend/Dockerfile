
# ==========================================
# STAGE 1: BUILD REACT / VITE APPLICATION
# ==========================================

FROM node:24-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm install --no-audit --no-fund

COPY . .

ARG VITE_API_URL=/api
ENV VITE_API_URL=${VITE_API_URL}

RUN npm run build

# ==========================================
# STAGE 2: NON-ROOT NGINX RUNTIME
# ==========================================

FROM nginxinc/nginx-unprivileged:1.27-alpine

# Upgrade Alpine OS packages to available security fixes
USER root
RUN apk upgrade --no-cache

# Copy custom Nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy Vite production build
COPY --from=builder /app/build /usr/share/nginx/html

# Ensure non-root user owns frontend files
RUN chown -R 101:101 /usr/share/nginx/html

# Nginx unprivileged listens on port 8080
EXPOSE 8080

# Run as non-root user
USER 101

# Container health check
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -qO- http://localhost:8080/ || exit 1

CMD ["nginx", "-g", "daemon off;"]
