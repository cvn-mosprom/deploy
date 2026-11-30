FROM docker.io/library/postgres:19-bookworm@sha256:f8b826440669ad283328d2ac8326682539eddd91867904ad5abf4ec19269d241
RUN apt-get update && apt-get install -y --no-install-recommends python3-venv pgbackrest && rm -rf /var/lib/apt/lists/*
RUN python3 -m venv /opt/patroni
COPY requirements.lock /tmp/requirements.lock
RUN /opt/patroni/bin/pip install --no-cache-dir --require-hashes -r /tmp/requirements.lock
RUN mkdir -p /var/log/pgbackrest /var/spool/pgbackrest /run/postgresql && chown -R postgres:postgres /var/log/pgbackrest /var/spool/pgbackrest /run/postgresql
USER postgres
ENTRYPOINT []
CMD ["/opt/patroni/bin/patroni", "/etc/patroni.yml"]
