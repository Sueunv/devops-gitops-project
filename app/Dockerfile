# --- Stage 1: Dependency Builder ---
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev && mkdir -p node_modules

# --- Stage 2: Production Runtime ---
FROM node:20-alpine AS production
WORKDIR /app

# Copy production dependencies (if any) and application code from builder
COPY --from=builder /app/node_modules ./node_modules
COPY app.js package.json ./

# Drop root privileges for security
USER node

EXPOSE 3000

CMD ["node", "app.js"]
