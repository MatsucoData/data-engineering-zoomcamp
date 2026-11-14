FROM python:3.14
COPY --from=ghcr.io/astral-sh/uv:latest /uv /bin/

WORKDIR /code

COPY "pyproject.toml" ".python-version" "uv.lock" ./
COPY pipeline.py .

RUN uv sync --locked

ENTRYPOINT ["uv", "run", "python", "pipeline.py"]