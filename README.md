# Event Ticket Gate Verification Linux Python Flask, a small integration example

> Match ticket holders to their photo at the venue entrance.

**Engine:** Recognition service, port 8092  
**Deployment:** On-premise Linux or Docker  
**Language:** Python  
**SDK repo:** [Face-Recognition-SDK-Linux](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux)

## Run it

1. Run `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it.
3. Run `REFERENCE_IMAGE=/path/to/reference.jpg uvicorn main:app --port 8000`.

## Troubleshooting

- **`REFERENCE_IMAGE` error.** Point it at a readable reference photo before the backend starts.
- **License rejected in Docker.** The machine code changes between environments. Request the key for the code of the environment you deploy in.

## How it works

```
Browser  ->  Backend (Python, :8000)  ->  FaceOnLive service (:8092)  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Files

- `main.py`
- `sdk_client.py`
- `requirements.txt`

## Configuration

| Setting | Default | Purpose |
|---|---|---|
| `FACE_SDK_URL` | `http://127.0.0.1:8092` | Address of the on-premise service |
| `REFERENCE_IMAGE` | none | Reference photo for 1:1 compare |

## About the use case

Gates handle many people in a short time. Keep the capture quick and make the fallback a staff check, not a rejection.

Thanks for looking. The backend layer is intentionally small so you can swap in your own service code.
