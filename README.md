# AWS Lambda API Gateway

Flask proxy and Lambda handlers for an AWS API Gateway–backed financial analysis workflow. The service warms compute, runs portfolio/risk analysis (including VaR), exposes cost and audit metrics, and scales resources back to zero when finished.

A Postman collection is included for local testing.

## Features

- Flask gateway that forwards requests to AWS API Gateway / Lambda
- Warmup, scale-ready, terminate, and scale-to-zero lifecycle endpoints
- Financial analysis (`/analyze`) with signal-level VaR (95% / 99%), P&amp;L, charts, and audit
- Enhanced app with health checks, request metrics, and portfolio analysis helpers
- Standalone Lambda handler modules for each AWS endpoint
- Postman collection (`flask_AWS.postman_collection.json`) for exercising the API

## Project layout

| Path | Purpose |
|------|---------|
| `enhanced_app.py` | Recommended Flask entrypoint (logging, `/health`, `/metrics`, portfolio helpers) |
| `app.py` | Original Flask proxy with the same core routes |
| `analyse.py`, `warmup.py`, `terminate.py`, … | Individual Lambda-style handlers |
| `get_*.py` | Handlers for VaR, P&amp;L, costs, audit, chart URL, endpoints |
| `flask_AWS.postman_collection.json` | Postman requests against `http://127.0.0.1:5000` |
| `.github/workflows/` | CI workflows for packaging / lint |

## Requirements

- Python 3.9+
- Dependencies used by the Flask apps and handlers:

```bash
pip install flask requests boto3 numpy matplotlib
```

AWS-backed Lambda handlers also need valid AWS credentials and access to the configured API Gateway / S3 resources.

## Quick start (Flask gateway)

```bash
# clone
git clone https://github.com/AyushAgro/AWS-Lambda-API-Gateway.git
cd AWS-Lambda-API-Gateway

# install
pip install flask requests boto3 numpy matplotlib

# run the enhanced gateway (default port 5000)
python enhanced_app.py
# or: PORT=8080 python enhanced_app.py

# alternatively, the original app
python app.py
```

Health check:

```bash
curl http://127.0.0.1:5000/health
```

Import `flask_AWS.postman_collection.json` into Postman to call the local routes.

## API overview

Base URL when running locally: `http://127.0.0.1:5000`

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Service info and endpoint list |
| GET | `/health` | Health check (`enhanced_app.py`) |
| GET | `/metrics` | In-memory request metrics (`enhanced_app.py`) |
| POST | `/warmup` | Warm up Lambda / compute |
| GET | `/scaled_ready` | Whether services are scaled and ready |
| GET | `/get_warmup_cost` | Warmup time/cost breakdown (Lambda, EC2, EMR, ECS) |
| GET | `/get_endpoints` | Discover callable endpoint curl strings |
| POST | `/analyze` | Run financial analysis on a JSON payload |
| GET | `/get_sig_vars9599` | Per-signal 95% / 99% VaR |
| GET | `/get_avg_vars9599` | Average VaR values |
| GET | `/get_sig_profit_loss` | Per-signal profit / loss |
| GET | `/get_tot_profit_loss` | Total profit / loss |
| GET | `/get_chart_url` | Chart URL for VaR visualization |
| GET | `/get_time_cost` | Time and cost analysis |
| GET | `/get_audit` | Audit information |
| GET | `/reset` | Reset analysis for another run |
| GET | `/terminate` | Terminate and scale to zero |
| GET | `/scaled_terminated` | Confirm scaled to zero |
| POST | `/analyze_portfolio` | Local portfolio analysis helper (`enhanced_app.py`) |
| GET | `/get_analysis_status` | Analysis capability status (`enhanced_app.py`) |

### Example: analyze

```bash
curl -X POST http://127.0.0.1:5000/analyze \
  -H 'Content-Type: application/json' \
  -d '{"h": 101, "d": 10000, "t": "sent", "p": 7}'
```

### Typical lifecycle

1. `POST /warmup`
2. `GET /scaled_ready` until ready
3. `POST /analyze` with your payload
4. Fetch results via `/get_sig_vars9599`, `/get_tot_profit_loss`, `/get_chart_url`, etc.
5. `GET /terminate` then `GET /scaled_terminated`

## Configuration

The Flask apps proxy to an AWS API Gateway base URL defined in code (see `AWS_API_URL` / `url_prefix` in `enhanced_app.py` and `app.py`). Update that value for your own deployment.

Lambda handlers under the repo root use `boto3` (API Gateway, S3) and expect AWS credentials in the environment or instance role.

## License

No license file is present in this repository. Add one if you intend to redistribute.
