FROM localstack/localstack:3@sha256:b279c01f4cfb8f985a482e4014cabc1e2697b9d7a6c8c8db2e40f4d9f93687c7
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends --only-upgrade ca-certificates && update-ca-certificates && apt-get clean

# Use the patched system trust store in both embedded Python environments.
RUN set -eu; \
    for root in /usr/local /opt/code/localstack/.venv; do \
        for pkg in certifi pip/_vendor/certifi botocore; do \
            bundle="$root/lib/python3.11/site-packages/$pkg/cacert.pem"; \
            test -f "$bundle"; \
            cp /etc/ssl/certs/ca-certificates.crt "$bundle"; \
            cmp /etc/ssl/certs/ca-certificates.crt "$bundle"; \
        done; \
    done
