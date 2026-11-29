# ---- Stage 1: Build ----
# ---- Stage 1: Build ----
FROM node:20-alpine AS builder

WORKDIR /app

# Accept the build-arg and expose it to Vite during build
ARG API_URL=http://localhost:3000
ENV VITE_API_URL=$API_URL

COPY package*.json ./
RUN npm ci
COPY . .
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
