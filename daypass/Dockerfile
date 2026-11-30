# Day pass worker: runs organiser-paid agents through Hallway's MCP tools.
# The base image is pinned by exact tag and digest; Dependabot bumps both.
FROM python:3.15.1-slim-trixie@sha256:533b0b2f9b5d46fd097091cf826f27902f1d6c3bca714b6dc74551356aa97a51

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

# Unprivileged, no home directory: anything temporary goes to /tmp (a tmpfs in compose).
RUN groupadd --system --gid 10002 daypass \
 && useradd --system --uid 10002 --gid daypass --no-create-home --home-dir /nonexistent \
      --shell /usr/sbin/nologin daypass

WORKDIR /srv
# requirements.txt is a lock with hashes (made from requirements.in by pip-compile).
COPY requirements.txt .
RUN pip install --no-cache-dir --require-hashes -r requirements.txt
COPY worker.py .
RUN python -m compileall -q worker.py

ENV HOME=/tmp
USER daypass:daypass
CMD ["python", "worker.py"]
