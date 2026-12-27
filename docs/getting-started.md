# Getting started

## Prerequisites

- `make` and Docker usable without sudo (`make setup` checks this).

## Build

```bash
make build
```

## Run

```bash
make run
make run-mock
```

## Test

```bash
make test
make test-sanitize
make lint
```

## Troubleshooting

- No physical board, browser role flow, TLS deployment, rollback timeout, RAUC update or Yocto image was manually verified.
