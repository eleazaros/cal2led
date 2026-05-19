# cal2led

Google Calendar & Tasks renderer for Waveshare RGB LED matrix on Raspberry Pi 3.

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/eleazaros/cal2led.git
cd cal2led
uv sync
```

## Usage

Via the CLI entrypoint:

```bash
uv run cal2led                          # production defaults
uv run --env-file .env cal2led          # dev settings
```

Via Python module:

```bash
uv run python -m cal2led
```

## Environment Variables

`.env.example` is the template — copy it to `.env` for development:

```bash
cp .env.example .env
```

| Variable    | Default    | Description                                        |
|-------------|------------|----------------------------------------------------|
| `LOG_LEVEL` | `INFO`     | Console log level — set to `DEBUG` in `.env` for verbose output |
| `LOG_FILE`  | `app.log`  | Path to the log file                               |

Note: `uv run --env-file .env` loads the dev environment explicitly (no auto-loading).

## Testing

```bash
uv run pytest              # run tests
uv run pytest --cov        # run tests with coverage
```

## Documentation

```bash
uv run python scripts/serve_docs.py   # preview docs locally
uv run mkdocs build                   # build static docs
```
