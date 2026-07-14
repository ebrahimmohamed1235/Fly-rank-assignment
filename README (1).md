# My First API

A minimal ASP.NET Core Web API with two JSON endpoints, built for FlyRank AI Internship assignment BE-01.

## Endpoints

- `GET /` → returns a simple status message
- `GET /greet/{name}` → returns a personalized greeting

## Run locally

```bash
dotnet run
```

Then open in your browser:
- http://localhost:5000/
- http://localhost:5000/greet/Mohamed

Or test with curl:

```bash
curl http://localhost:5000/
curl http://localhost:5000/greet/Mohamed
```
