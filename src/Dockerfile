FROM python:3.12

WORKDIR /app

COPY . /app

RUN apt-get update && \
    apt-get install -y build-essential && \
    pip install --no-cache-dir -r requirements.txt && \
    pip install --upgrade pip && \
    pip install --upgrade setuptools

EXPOSE 80

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "80"]