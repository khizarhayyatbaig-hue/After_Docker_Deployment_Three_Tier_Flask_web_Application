# 1. Base Image select karein (Python ka chota version)
FROM python:3.9-slim

# 2. MySQL client ke liye zaroori system libraries install karein
RUN apt-get update && apt-get install -y \
    default-libmysqlclient-dev \
    build-essential \
    pkg-config \
    && rm -rf /var/lib/apt/lists/*

# 3. Container ke andar folder banayein
WORKDIR /app

# 4. Requirements file copy karein aur install karein
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 5. Sara code copy karein
COPY . .

# 6. Port define karein
EXPOSE 5001

# 7. App chalane ki command
CMD ["python", "api.py"]