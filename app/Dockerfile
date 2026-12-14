# syntax=docker/dockerfile:1

# Stage 1: Build
FROM cgr.dev/chainguard/python:latest-dev AS builder

USER root
WORKDIR /app

RUN apk add --no-cache gcc postgresql-17-dev

ENV PATH="/usr/lib/postgresql/17/bin:$PATH"

RUN python -m venv /opt/venv

COPY requirements.txt .

RUN --mount=type=secret,id=cg_pip_config,required=true \
    unset PIP_INDEX_URL PIP_EXTRA_INDEX_URL && \
    PIP_CONFIG_FILE=/run/secrets/cg_pip_config \
    /opt/venv/bin/python -m pip install \
    --no-cache-dir -r requirements.txt

COPY --from=cgr.dev/chainguard/python:latest / /base-chroot

RUN apk add --no-cache --no-scripts \
    --root /base-chroot libpq-17 && \
    ldconfig -r /base-chroot

# Stage 2: Runtime
FROM cgr.dev/chainguard/python:latest

COPY --link --from=builder /base-chroot /

WORKDIR /app

COPY --from=builder /opt/venv /opt/venv
COPY app.py .
COPY static ./static
COPY templates ./templates

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

USER 65532:65532

EXPOSE 8000

ENTRYPOINT ["/opt/venv/bin/python", "-m", "gunicorn"]
CMD ["--bind", "0.0.0.0:8000", "app:app"]
