Welcome to the wisedog wiki!

```python
from fastapi import FastAPI, Request, Response
import httpx

app = FastAPI()

TARGET = "http://192.168.1.64:8018"

@app.api_route(
    "/{path:path}",
    methods=["GET", "POST", "PUT", "DELETE", "PATCH", "OPTIONS"]
)
async def proxy(path: str, request: Request):

    url = f"{TARGET}/{path}"

    if request.url.query:
        url += f"?{request.url.query}"

    body = await request.body()

    headers = dict(request.headers)

    # 대상 서버의 Host로 다시 만들어지도록 제거
    headers.pop("host", None)
    headers.pop("content-length", None)

    async with httpx.AsyncClient() as client:
        response = await client.request(
            method=request.method,
            url=url,
            content=body,
            headers=headers,
            timeout=30.0
        )

    return Response(
        content=response.content,
        status_code=response.status_code,
        headers={
            k: v for k, v in response.headers.items()
            if k.lower() not in {
                "content-length",
                "transfer-encoding",
                "connection"
            }
        }
    )

```