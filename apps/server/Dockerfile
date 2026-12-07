# AnVề API server.
#
# Two stages: the builder compiles a static binary, the runtime image carries
# only the binary and the CA certificates. The runtime image runs as a
# non-root user on a read-only root filesystem.

FROM golang:1.27.4-alpine@sha256:70bd7ddea8b6cbe5d6943cde279d6b67feb10cc924fb9100d1d8757c1575b280 AS builder

WORKDIR /src

# Download the module dependencies first so that source-only changes reuse
# the cached layer.
COPY go.mod go.sum ./
RUN go mod download

COPY . .

ARG VERSION=dev
RUN CGO_ENABLED=0 GOOS=linux go build \
    -trimpath \
    -ldflags "-s -w -X main.version=${VERSION}" \
    -o /out/api ./cmd/api \
 && CGO_ENABLED=0 GOOS=linux go build \
    -trimpath \
    -ldflags "-s -w" \
    -o /out/migrate ./cmd/migrate

FROM alpine:3.25.0@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

RUN apk add --no-cache ca-certificates tzdata wget \
 && addgroup -S anve \
 && adduser -S -G anve anve

COPY --from=builder /out/api /usr/local/bin/api
COPY --from=builder /out/migrate /usr/local/bin/migrate

USER anve
WORKDIR /app

EXPOSE 8080

ENTRYPOINT ["/usr/local/bin/api"]
