FROM python:3.10-slim

# Create user
RUN useradd -m -u 1000 user
ENV PATH="/home/user/.local/bin:$PATH"

WORKDIR /app

# Install system dependencies (FIXED)
RUN apt-get update && apt-get install -y \
    libgl1 \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

# Set permissions
RUN chown -R user:user /app
USER user

# Copy requirements
COPY --chown=user requirements.txt .

# Install Python deps
RUN pip install --no-cache-dir -r requirements.txt

# Copy app
COPY --chown=user . .

# Create folders
RUN mkdir -p storage instance

# Expose port
EXPOSE 8000

# Run app
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "1", "--threads", "4", "--timeout", "120", "run:app"]