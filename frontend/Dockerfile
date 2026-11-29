# ---- Stage 1: Build ----
FROM node:20-alpine AS builder

WORKDIR /app

# Copy dependency definitions first for layer caching
COPY package*.json ./
RUN npm ci

# Copy the rest of the frontend source files
COPY . .

# Run TypeScript check and Vite build (outputs to /app/dist)
RUN npm run build


# ---- Stage 2: Serve with Nginx ----
FROM nginx:alpine AS runner

# Remove default Nginx static assets
RUN rm -rf /usr/share/nginx/html/*

# Copy built files from the builder stage into Nginx's web root
COPY --from=builder /app/dist /usr/share/nginx/html

# Expose standard HTTP port
EXPOSE 80

# Start Nginx in the foreground
CMD ["nginx", "-g", "daemon off;"]
