FROM python:3.11-slim
RUN apt-get update && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /src
RUN git clone -b develop https://github.com/mmenapace/SomeBankingApp .
WORKDIR /src/backend
RUN sed -i 's#PyJWKClient(f"{issuer}/protocol/openid-connect/certs")#PyJWKClient(os.environ.get("KEYCLOAK_JWKS_URL", f"{issuer}/protocol/openid-connect/certs"))#' auth.py
RUN pip install --no-cache-dir -r requirements.txt
CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]