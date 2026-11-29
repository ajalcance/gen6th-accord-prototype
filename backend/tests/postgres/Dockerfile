# The PostgreSQL the backend test suite runs against (TA-015, ADR-0016): the same major version
# as deploy/docker-compose.yml, pinned by digest so every run tests the same bytes.
#
# This file is never built. backend/tests/conftest.py reads the FROM line below and runs the
# image as it is. It lives in a Dockerfile only so that Dependabot refreshes the digest (after
# the same 7-day cooldown as every other image) and hadolint lints it. A new PostgreSQL major
# version is a deliberate PR, taken together with production, never a weekly bump.
FROM postgres:17-alpine@sha256:f9cf3e1f0066f0eb0c48707d864f0ac5941e9ff454a072077d97a4d278d07d73
