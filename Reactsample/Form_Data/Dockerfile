FROM node:20-alpine

# Install nginx
RUN apk add --no-cache nginx

# Set workdir
WORKDIR /app

# Copy app and install dependencies
COPY package*.json ./
RUN npm install
COPY . .

# Build React app
RUN npm run build

# Remove default Nginx html and copy build output
RUN rm -rf /usr/share/nginx/html/*
RUN cp -r build/* /usr/share/nginx/html/

# Expose port
EXPOSE 80

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]
