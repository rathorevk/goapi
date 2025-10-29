# goapi

Small, idiomatic Go HTTP API service. Minimal, modular project scaffold for building REST/JSON endpoints with sensible defaults for configuration, logging, and testing.

Status: WIP

## Features
- HTTP JSON API
- Structured logging
- Unit and integration test layout

## Requirements
- Go 1.20+

## Quick start

Clone and enter the repo:
```bash
git clone git@github.com:rathorevk/goapi.git && cd goapi
```

Run (example):
```bash
go run cmd/api/main.go
```


## API (example)
- GET /account/coins?usernam=xx
    - 200 OK — Returns Balanace

Example curl:
```bash
curl -sS http://localhost:8000/account/coins?usernam=xx
# {"Code":200, "Balance":100}
```

Adjust endpoints to match the implementation in cmd/server or internal router.


## Testing
Run unit tests:
```bash
go test ./... -v
```
Run with coverage:
```bash
go test ./... -coverprofile=coverage.out
go tool cover -html=coverage.out
```

## Project layout (recommended)
- cmd/server — application entrypoint
- internal/ — application packages
- pkg/ — reusable packages (optional)
- configs/ — configuration files
- scripts/ — helper scripts

