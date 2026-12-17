FROM python:3.10-slim-bullseye

RUN apt-get update && apt-get install -y --no-install-recommends libgl1 libglib2.0-0 \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt gunicorn
COPY . .

# folder data dimiliki user non-root agar volume baru mewarisi izinnya
RUN useradd --uid 10001 --create-home appuser \
 && mkdir -p /app/data && chown -R appuser:appuser /app/data
USER appuser

EXPOSE 5000
CMD ["gunicorn", "-b", "0.0.0.0:5000", "-w", "2", "--timeout", "60", "app:app"]
