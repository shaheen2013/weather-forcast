# Weather Forecast API

A small FastAPI service that returns the current weather for a city from OpenWeatherMap. It caches responses, saves each result as JSON and logs the request, either locally or with AWS S3 and DynamoDB.

## Tech stack

- Python 3.10, FastAPI and Uvicorn
- aiohttp for calls to OpenWeatherMap
- aiobotocore for AWS S3 and DynamoDB
- Docker and Docker Compose

## How it works

1. `GET /weather?city=London` checks a file cache first.
2. On a cache miss, it fetches the data from OpenWeatherMap.
3. It saves the response as a JSON file and logs the city, time and file location.
4. It caches the response (5 minutes by default) and returns it.

## Getting started

```bash
git clone https://github.com/shaheen2013/weather-forcast.git
cd weather-forcast
cp sample_env .env      # then add your WEATHER_API_KEY
```

Run with Python:

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Or with Docker:

```bash
docker-compose up --build
```

The API runs at http://localhost:8000, with interactive docs at http://localhost:8000/docs.

## Configuration

| Variable | Purpose | Default |
| --- | --- | --- |
| `WEATHER_API_KEY` | OpenWeatherMap API key (required) | none |
| `CACHE_EXPIRY` | Cache lifetime in seconds | `300` |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | AWS credentials | empty |
| `AWS_S3_BUCKET` | Bucket for saved responses | `local-weather-bucket` |
| `DYNAMODB_TABLE` | Table for request logs | `WeatherLogs` |

For local storage, keep the two AWS credential lines in `.env` with empty values, as in `sample_env`.

Local files are written to:

- `tmp/weather_data/` for saved responses
- `tmp/weather_logs.json` for the request log
- `/tmp/weather_cache/` for the cache

## Known limitations

- If the AWS credential variables are missing altogether, the app tries to use AWS instead of local storage.
- The S3 upload calls `upload_file`, which the aiobotocore client does not provide, so AWS storage needs a fix before use.
- Errors from OpenWeatherMap, such as an unknown city, are returned as HTTP 500.
- With Docker Compose, saved responses and logs stay inside the container, because the volume is mounted at `/tmp` and the app writes to `/app/tmp`.
- There are no automated tests yet.
