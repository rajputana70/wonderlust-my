# Use official Node 25 image
FROM node:25

# Set working directory
WORKDIR /app

# Copy only package files first (for better Docker layer caching)
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy all source code
COPY . .

# Copy environment configuration
COPY .env.sample .env.local

# Expose Vite dev server port
EXPOSE 5173

# Default command: run Vite dev server and bind to all network interfaces
CMD ["npm", "run", "dev", "--", "--host"]

