Example configuration of `docker-compose.override.yml` which includes PostgreSQL server

```yaml
services:
  app:
    ports:
      - "8000:8000"
    environment:
      PORT: "8000"
      DATABASE_URI: "postgresql://postgres:test@postgres"
      AUTH_OPENID_CONFIGURATION_URL: "https://accounts.google.com/.well-known/openid-configuration"
      # LOG_FORMAT: json
      # EVENT_PRODUCER: kafka
      # KAFKA_BOOTSTRAP_SERVERS: "172.17.0.1:9092"
      # KAFKA_SASL_USERNAME: ""
      # KAFKA_SASL_PASSWORD: ""
    depends_on:
      postgres:
        condition: service_healthy

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_PASSWORD: test
    healthcheck:
      test: ["CMD-SHELL", "pg_isready"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 5s
```