FROM python:3.12-slim

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential libpq-dev \
    && rm -rf /var/lib/apt/lists/*

COPY pyproject.toml ./

RUN pip install --no-cache-dir pdm \
    && pdm config python.use_venv false \
    && pdm install --prod --no-lock --no-editable

# Устанавливаем драйвер для PostgreSQL
RUN pdm add "psycopg[binary]"

COPY src ./src

EXPOSE 8080

ENV PYTHONPATH=/app/src

CMD ["pdm", "run", "uvicorn", "user_backend.__main__:app", "--host", "0.0.0.0", "--port", "8080"]