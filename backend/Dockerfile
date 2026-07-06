# backend/Dockerfile

# 1. Use a lightweight Python base image
FROM python:3.11-slim

# 2. Set the working directory inside the container
WORKDIR /app

# 3. Copy the requirements file first
COPY requirements.txt .

# 4. Install the Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# 5. Copy the rest of the backend code into the container
COPY . .

# 6. Expose port 5000 (the port Flask runs on)
EXPOSE 5000

# 7. Define the command to start the app
CMD ["python", "app.py"]
