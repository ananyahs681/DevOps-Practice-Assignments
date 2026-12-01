# Stage 1: Build Stage
FROM python:3.9-slim AS build-stage

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

COPY app.py .

# Stage 2: Production Stage
FROM python:3.9-slim AS production-stage

WORKDIR /app

COPY --from=build-stage /install /usr/local
COPY --from=build-stage /app/app.py .

EXPOSE 5000

CMD ["python", "app.py"]
