# Use Node as base image
FROM node:20-alpine

# Install nginx
RUN apk add --no-cache nginx

# Set working directory
WORKDIR /app

# Copy package.json files and install dependencies
COPY package*.json ./
RUN npm install

# Copy all project files
COPY . .

# Build the React app
RUN npm run build

# Ensure nginx html directory exists
RUN mkdir -p /usr/share/nginx/html

# Remove default Nginx static content (if any)
RUN rm -rf /usr/share/nginx/html/*

# Copy the built React files to Nginx's web directory
RUN cp -r build/* /usr/share/nginx/html/

# Expose port 80 for Nginx
EXPOSE 80

# Start Nginx in the foreground
CMD ["nginx", "-g", "daemon off;"]
