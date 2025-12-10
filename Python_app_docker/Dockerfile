# Step 1: Use official Python image
FROM python:3.11-slim

# Step 2: Set working directory inside the container
WORKDIR /app

# Step 3: Copy requirements file
COPY requirements.txt .

# Step 4: Install required Python packages
RUN pip install --no-cache-dir -r requirements.txt

# Step 5: Copy all app files into the container
COPY . .

# Step 6: Open port 8000
EXPOSE 8000

# Step 7: Run the application
CMD ["python", "app.py"]

 


