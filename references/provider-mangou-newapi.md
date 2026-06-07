# Mangou NewAPI Agent Gateway

NewAPI is the default Mangou image/video generation entrypoint. Use `provider: newapi` at the YAML task level so billing, auth, balance checks, and task polling all go through the hosted Mangou NewAPI Agent Gateway.

## Default routing

- Image tasks: `tasks.image.provider: newapi`, with `params.provider: bltai`, `params.model: gpt-image-2`, and `params.response_format: url`.
- Video tasks: `tasks.video.provider: newapi`, with `params.provider: kie`, `params.model: doubao-seedance-2-0-fast-260128`, and `params.quality: 720p`.

Do not directly switch image/video generation to BLTAI, KIE, Evolink, AnyInt, or another provider unless the user explicitly asks for that exception.

## Authentication

The runtime reads:

- `BILLING_TOKEN` as the bearer token.
- `MANGOU_NEWAPI_BASE` as an optional base URL override. The default base URL is `https://mangou-newapi.zeabur.app`.

All agent API calls include `Authorization: Bearer ${BILLING_TOKEN}`. Never print or commit the token.

## Runtime payload shape

The local runtime converts a storyboard task like this:

```yaml
tasks:
  image:
    provider: newapi
    params:
      provider: bltai
      model: gpt-image-2
      prompt: "cinematic keyframe, no text"
      image_size: "1024x1024"
  video:
    provider: newapi
    params:
      provider: kie
      model: doubao-seedance-2-0-fast-260128
      prompt: "cinematic camera move, no text"
      duration: "5"
      resolution: "720p"
      quality: "720p"
```

into Gateway task submissions:

```json
{
  "type": "image",
  "provider": "bltai",
  "model": "gpt-image-2",
  "prompt": "cinematic keyframe, no text",
  "params": {"image_size": "1024x1024", "response_format": "url"}
}
```

```json
{
  "type": "video",
  "provider": "kie",
  "model": "doubao-seedance-2-0-fast-260128",
  "prompt": "cinematic camera move, no text",
  "params": {"duration": "5", "resolution": "720p", "quality": "720p"}
}
```

## Task API

Submit with `POST /v1/agent/tasks`. Poll with `GET /v1/agent/tasks/{task_id}`.

HTTP 200 alone is not enough: require a task id on submit, and poll until a terminal status such as `completed`, `failed`, `error`, `cancelled`, or `timeout`.

## Balance and recharge

Before paid generation, check balance when practical. If balance is insufficient, use the NewAPI recharge/Creem QR flow instead of silently switching providers. Do not print or commit tokens, checkout URLs, QR URLs, provider keys, or email verification codes.
