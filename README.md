# FutureToken API examples

Small, provider-neutral examples for calling [FutureToken](https://futuretoken.threatsoft.org/) from an existing OpenAI-compatible client.

FutureToken is a prepaid gateway. The public catalog at [/models](https://futuretoken.threatsoft.org/models) is the source of truth for supported model IDs and live per-token prices.

## OpenAI Python SDK

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://futuretoken.threatsoft.org/v1",
    api_key=os.environ["FUTURETOKEN_KEY"],
)

response = client.chat.completions.create(
    model="futuretoken-797f90/deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "Give me one concise deployment check."}],
)
print(response.choices[0].message.content)
```

## curl

```bash
curl https://futuretoken.threatsoft.org/v1/chat/completions \\
  -H "Authorization: Bearer $FUTURETOKEN_KEY" \\
  -H "Content-Type: application/json" \\
  -d '{
    "model": "futuretoken-797f90/gpt-5.6-luna",
    "messages": [{"role": "user", "content": "Say hello in one sentence."}]
  }'
```

## Migration checklist

1. Create a FutureToken key and keep it in a server-side secret store.
2. Change the client `base_url` to `https://futuretoken.threatsoft.org/v1`.
3. Replace the model ID with one from the live catalog.
4. Set per-key limits and review usage in the dashboard.

The gateway documents chat completions, embeddings, streaming, tool calls, webhooks, and native Anthropic/Gemini wire formats. Availability and pricing can change; verify the live documentation before deploying.

- [Quickstart](https://futuretoken.threatsoft.org/docs/quickstart)
- [API reference](https://futuretoken.threatsoft.org/docs/api-reference)
- [Authentication and key limits](https://futuretoken.threatsoft.org/docs/authentication)
- [Streaming](https://futuretoken.threatsoft.org/docs/streaming)
- [Pricing](https://futuretoken.threatsoft.org/pricing)

<!-- GitAds-Verify: 802EB46892B67DE5E158CA6AB7C16AD5 -->

[![Sponsored by GitAds](https://gitads.dev/v1/ad-serve?source=syrex1013%2Ffuturetoken-examples%40github&report=1)](https://gitads.dev/v1/ad-track?source=syrex1013%2Ffuturetoken-examples%40github)

[![Report](https://gitads.dev/report-ad-flag.svg)](https://gitads.dev/report-ad?source=syrex1013%2Ffuturetoken-examples%40github "Report this sponsored post")

