# Stage 1: Build Stage
FROM node:16-alpine AS builder
WORKDIR /app
COPY package.json yarn.lock* ./
RUN yarn install --frozen-lockfile

# Sara code copy karein aur build (agar koi build step hai)
COPY . .

# Stage 2: Production Stage
FROM node:16-alpine

# Yahan curl install karna zaroori hai healthcheck ke liye
RUN apk add --no-cache curl

WORKDIR /app

# Sirf production dependencies install karne ke liye package.json copy karein
COPY --from=builder /app/package.json ./
COPY --from=builder /app/yarn.lock* ./

# Sirf production dependencies install karein (no devDependencies like nodemon)
RUN yarn install --production --frozen-lockfile

# Builder stage se sirf zaroori code copy karein
COPY --from=builder /app ./

EXPOSE 5000
CMD ["node", "index.js"]