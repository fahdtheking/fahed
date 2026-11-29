FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PYTHONFAULTHANDLER=1 \
    PORT=10000

RUN apt-get update \
    && apt-get install -y --no-install-recommends git build-essential libmagic1 \
    && rm -rf /var/lib/apt/lists/*

RUN git clone --filter=blob:none https://github.com/assafelovic/gpt-researcher.git /opt/gpt-researcher \
    && git -C /opt/gpt-researcher checkout 38bfe6814ef48dd9b8787b5f851a3c18236848ef \
    && pip install --upgrade pip \
    && pip install -e /opt/gpt-researcher \
    && pip install "uvicorn[standard]>=0.30,<1" "httpx>=0.28,<1"

WORKDIR /app
COPY app.py /app/app.py

RUN useradd --create-home --uid 10001 appuser \
    && chown -R appuser:appuser /app /opt/gpt-researcher
USER appuser

EXPOSE 10000
CMD ["sh", "-c", "uvicorn app:app --host 0.0.0.0 --port $PORT --workers 1"]
