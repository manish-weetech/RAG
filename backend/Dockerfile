FROM python:3.11-slim

WORKDIR /app

# Install system dependencies (for building psycopg2)
RUN apt-get update && apt-get install -y \
    libpq-dev gcc \
    && rm -rf /var/lib/apt/lists/*

COPY requirement.txt .
RUN pip install --no-cache-dir -r requirement.txt

COPY . .

# Render provides the PORT environment variable
ENV PORT=10000
EXPOSE $PORT

# Automatically run database migrations and start FastAPI
CMD alembic upgrade head && uvicorn main:app --host 0.0.0.0 --port $PORT
