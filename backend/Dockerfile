FROM python:3.12-slim

WORKDIR /app

COPY pyproject.toml uv.lock ./

RUN pip install uv && uv sync --frozen

COPY . .

EXPOSE 10000

CMD ["uv", "run", "--active", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "10000"]