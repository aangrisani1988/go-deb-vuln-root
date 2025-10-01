# Stage 1: Build
FROM golang:1.22-bookworm AS builder

WORKDIR /src

# Copy source code
COPY main.go .

# Build static binary
ENV CGO_ENABLED=0 \
    GO111MODULE=on \
    GOOS=linux \
    GOARCH=amd64

RUN go build -trimpath -ldflags="-s -w" -o /out/app ./main.go

# Stage 2: Runtime - Use older Debian bookworm for CVE surface
FROM debian:bookworm-20240513

# Install extensive OS package surface to maximize CVE findings
# This is a DEMO image - intentionally vulnerable for security tool testing
# NEVER use this approach in production
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    procps \
    gnupg \
    tzdata \
    ca-certificates \
    openssl \
    zlib1g \
    libxml2 \
    libxslt1.1 \
    libexpat1 \
    libjpeg62-turbo \
    libpng16-16 \
    libtiff6 \
    sqlite3 \
    libsqlite3-0 \
    krb5-user \
    libkrb5-3 \
    libk5crypto3 \
    libssl3 \
    libcurl4 \
    wget \
    tar \
    unzip \
    bzip2 \
    xz-utils \
    file \
    iproute2 \
    net-tools \
    dnsutils \
    openssh-client \
    && rm -rf /var/lib/apt/lists/*

# Create non-root user for security best practices
RUN groupadd -g 10001 appuser && \
    useradd -u 10001 -g 10001 -m -s /bin/bash appuser

# Set working directory
WORKDIR /app

# Copy the built binary from builder stage
COPY --from=builder /out/app /app/app

# Switch to non-root user
USER 10001:10001

# Set environment variable for port
ENV PORT=3000

# Expose application port
EXPOSE 3000

# Health check using curl against the /healthz endpoint
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -fsS http://127.0.0.1:3000/healthz || exit 1

# Run the application
CMD ["/app/app"]