\# Go Vulnerability Demo for Root.io



A deliberately \*\*"vulnerable-enough"\*\* Go 1.22 container image designed to showcase Root.io's OS-level package remediation on a compiled binary workload running on Debian Bookworm. This demonstrates that Root.io remediates the OS layer independently of the application language or runtime.



\## ⚠️ CRITICAL WARNING



\*\*THIS IMAGE IS FOR DEMO AND TESTING PURPOSES ONLY.\*\*



\- Contains intentionally outdated Debian OS packages

\- Should NEVER be deployed to production environments

\- Should NEVER be exposed to the internet

\- Should ONLY be used in isolated, controlled environments for security tool demonstrations



\## What This Is



This repository contains a minimal Go 1.22 HTTP server built on Debian Bookworm that:



1\. \*\*Uses a frozen Debian Bookworm snapshot\*\* (May 2024) with unpatched packages

2\. \*\*Compiles to a static binary\*\* (no CGO) for maximum portability

3\. \*\*Installs 35+ OS utilities\*\* with known CVE histories (openssl, libxml2, libtiff, krb5, etc.)

4\. \*\*Has zero Go dependencies\*\* (stdlib only - no go.mod CVEs)

5\. \*\*Follows security best practices\*\* (multi-stage build, non-root user, graceful shutdown) while remaining vulnerable



\*\*Expected scan results:\*\* 30-60+ CVEs in Debian system packages



\## Why Go for This Demo?



\### Compiled Binary Advantage



Go differs from our other demos (Python, Java, Node.js) in a crucial way:



| Language | Runtime Model | OS Dependencies |

|----------|---------------|-----------------|

| \*\*Python\*\* | Interpreted | Needs Python runtime + libs |

| \*\*Java\*\* | JVM bytecode | Needs JRE + system libs |

| \*\*Node.js\*\* | V8 interpreted | Needs Node runtime + libs |

| \*\*Go\*\* | Compiled binary | Static binary (no runtime) |



\*\*Key insight:\*\* The Go binary has ZERO application dependencies, yet the container still has 30-60+ CVEs because:

1\. The OS packages (openssl, libxml2, etc.) are present for operational tooling

2\. Root.io remediates the OS layer, not the application binary

3\. This proves OS remediation works independently of application language



\### Why Debian Bookworm Runtime?



\- \*\*Root.io fully supports Bookworm\*\* for Active Vulnerability Remediation (AVR)

\- \*\*Frozen snapshot (May 2024)\*\* has accumulated CVEs without security updates

\- \*\*Stable package versions\*\* that lag behind patches (the exact problem Root.io solves)

\- \*\*Production-representative\*\* - many Go containers use Debian-based distros



\### Multi-Stage Build Strategy



This Dockerfile uses a classic Go multi-stage pattern:



\*\*Stage 1 (Builder):\*\*

\- Uses `golang:1.22-bookworm` (~1.1GB image)

\- Includes full Go toolchain and build utilities

\- Compiles `main.go` into static binary (~6MB)

\- Sets `CGO\_ENABLED=0` for true static linking

\- Discarded after build



\*\*Stage 2 (Runtime):\*\*

\- Uses `debian:bookworm-20240513` (~120MB base)

\- NO Go runtime needed (static binary)

\- Installs OS packages for CVE surface

\- Copies only the 6MB binary from builder

\- Final image: ~180-220MB



\*\*Benefits:\*\*

\- Builder toolchain doesn't bloat production image (~900MB savings)

\- Static binary runs on any Linux (even distroless or scratch)

\- Only OS packages contribute to CVE findings



\## Local Build and Run



\### Prerequisites



\- Docker installed

\- No Go required locally (containerized build)



\### Build the Image

```bash

