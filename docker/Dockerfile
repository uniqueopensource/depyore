# Installs this checkout, so each release image holds its own version.
FROM python:3.12-slim
RUN apt-get update && apt-get install -y --no-install-recommends git nodejs npm && rm -rf /var/lib/apt/lists/*
WORKDIR /opt/depyore
COPY pyproject.toml README.md LICENSE ./
COPY depyore depyore
RUN pip install --no-cache-dir uv .
WORKDIR /project
ENTRYPOINT ["depyore"]
