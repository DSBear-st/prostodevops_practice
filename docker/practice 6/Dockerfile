FROM python:3.12-slim AS builder

LABEL maintainer="dsbear"
LABEL version="1.0.0"
LABEL description="one more something on python"

WORKDIR /app

RUN apt-get update && \
    apt-get install -y --no-install-recommends curl \
    wget \
    git \
    build-essential &&\
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN python -m venv /venv && \
    . /venv/bin/activate && \
    pip install --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

COPY . .

FROM python:3.12-alpine

WORKDIR /app

COPY --from=builder /venv /venv

COPY --from=builder /app /app

RUN adduser -D appuser && \
    chown -R appuser:appuser /app

USER appuser

ENV PATH="/venv/bin:$PATH"

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8080')" || exit 1

CMD ["python", "app.py"]

CMD python /app/app.py
