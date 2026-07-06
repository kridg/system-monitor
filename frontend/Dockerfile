# frontend/Dockerfile

# --- STAGE 1: Build Stage ---
FROM node:18-alpine AS build
WORKDIR /app

# Copy package files and install dependencies
COPY package*.json ./
RUN npm install

# Copy the rest of the frontend code and build the React app
COPY . .
RUN npm run build

# --- STAGE 2: Serve Stage ---
FROM nginx:alpine

# Copy our custom Nginx configuration to replace the default one
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy the built React files from Stage 1 into Nginx's serving directory
COPY --from=build /app/build /usr/share/nginx/html

# Expose port 80 (Nginx default)
EXPOSE 80

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]
