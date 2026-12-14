FROM docker.io/library/python:3.13-alpine3.24@sha256:9ef1a599f863231c3d91e941389bfdc4a2d6070557243d54df1a4e57015b960e
WORKDIR /app
COPY server.py ./server.py
USER 10003:10003
EXPOSE 8080
CMD ["python", "server.py"]
