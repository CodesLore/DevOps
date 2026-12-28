ARG PYTHON_VERSION=3.13

# ---- build: install dependencies into a virtualenv ----
FROM python:${PYTHON_VERSION}-slim AS build
RUN python -m venv /venv
ENV PATH="/venv/bin:$PATH"
COPY requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt