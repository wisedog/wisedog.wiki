Welcome to the wisedog wiki!

```python
from fastapi import FastAPI, Request, Response, HTTPException
import httpx

app = FastAPI()

TARGETS = {
    "server1": "http://192.168.1.64:8018",
    "server2": "http://afl-wms-api.app.drbdongil.net",
}


@app.api_route(
    "/{target}/{path:path}",
    methods=["GET", "POST", "PUT", "DELETE", "PATCH", "OPTIONS"]
)
async def proxy(target: str, path: str, request: Request):

    base_url = TARGETS.get(target)

    if not base_url:
        raise HTTPException(
            status_code=404,
            detail=f"Unknown target: {target}"
        )

    url = f"{base_url}/{path}"

    if request.url.query:
        url += f"?{request.url.query}"

    body = await request.body()

    headers = dict(request.headers)

    # 실제 목적지 서버에 맞게 httpx가 Host를 생성하도록 제거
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
            k: v
            for k, v in response.headers.items()
            if k.lower() not in {
                "content-length",
                "transfer-encoding",
                "connection"
            }
        }
    )

```