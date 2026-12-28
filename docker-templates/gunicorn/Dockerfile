ARG PYTHON_VERSION=3.13

# ---- build: install dependencies into a virtualenv ----
FROM python:${PYTHON_VERSION}-slim AS build
RUN python -m venv /venv
ENV PATH="/venv/bin:$PATH"
COPY requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt

# ---- base: shared by dev and prod ---
FROM python:${PYTHON_VERSION}-slim AS base
ARG APP_MODULE=main:app
ARG WORKER_CLASS=uvicorn_worker.UvicornWorker
ARG PORT=8000

ENV PATH="/venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    APP_MODULE=${APP_MODULE} \
    WORKER_CLASS=${WORKER_CLASS} \
    PORT=${PORT} \
    WEB_CONCURRENCY=2

RUN useradd --system --uid 10001 --no-create-home appuser
WORKDIR /app
COPY --from=build /venv /venv
COPY . .
USER 1001
EXPOSE ${PORT}
CMD ["sh", "-c", "exec gunicorn --bind 0.0.0.0:$PORT --worker-class $WORKER_CLASS --access-logfile - \"$APP_MODULE\""]

# ---- dev: adds debugpy on port 5678 ----
FROM base AS dev
USER root
RUN pip install --no-cache-dir debugpy
USER 10001
EXPOSE 5678
# One worker and no timeout, so a breakpoint does not get the worker killed
CMD ["sh", "-c", "exec python -m debugpy --listen 0.0.0.0:5678 -m gunicorn --bind 0.0.0.0:$PORT --worker-class $WORKER_CLASS --workers 1 --timeout 0 \"$APP_MODULE\""]

# ---- prod: default target ----
FROM base AS prod