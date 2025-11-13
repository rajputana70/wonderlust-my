# ✅ Use lowercase for the base image name
FROM node:25

# ✅ Set working directory inside the container
WORKDIR /app

# ✅ Copy only package files first for better build caching
COPY package*.json ./

# ✅ Install dependencies
RUN npm install --production

# ✅ Now copy the rest of the app
COPY . .

# ✅ Copy environment file if needed
COPY .env.sample .env

# ✅ Expose the backend port
EXPOSE 5000

# ✅ Command to start the app
CMD ["npm", "start"]

