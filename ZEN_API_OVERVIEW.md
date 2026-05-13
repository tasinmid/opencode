# OpenCode Zen API Detailed Overview

## 1. API Endpoints and Formats
OpenCode Zen (`/zen/v1/`) provides proxy endpoints that interact with different model providers while exposing a uniform set of APIs. The following endpoints are available:

*   **`GET /zen/v1/models`**: Retrieves the list of available models.
*   **`POST /zen/v1/chat/completions`**: OpenAI-compatible endpoint. Parses requests and returns responses using the standard OpenAI format (`oa-compat` format internally).
*   **`POST /zen/v1/responses`**: Pure OpenAI format endpoint (uses the newer `openai` internal format routing for OpenAI endpoints like `response.completed`).
*   **`POST /zen/v1/messages`**: Anthropic format endpoint (`anthropic` format internally).
*   **`POST /zen/v1/models/[model]` / `POST /zen/v1/models/[model]:streamGenerateContent`**: Google Gemini format endpoint (`google` format internally).
*   **Go Endpoints**: It also supports `zen/go/v1/*` endpoints similarly mapped.

## 2. Authentication Headers
The way API keys are parsed depends on the targeted endpoint format:
*   **OpenAI/Compatible (`/chat/completions`, `/responses`)**: Uses the `Authorization: Bearer <token>` header. (Handled via `headers.get("authorization")?.split(" ")[1]`).
*   **Anthropic (`/messages`)**: Uses the `x-api-key: <token>` header.
*   **Google (`/models/[model]`)**: Uses the `x-goog-api-key: <token>` header.

## 3. Request Styles (Unary vs Streaming)
Streaming is determined by parsing the request body or URL:
*   **OpenAI/Anthropic**: Determined by the `stream: true` boolean in the JSON body (`!!body.stream`).
*   **Google**: Determined by the URL suffix. If the URL contains `:streamGenerateContent?alt=sse`, it sets the stream flag to true.

## 4. Models List and Fingerprinting
The list of models is pulled dynamically in `GET /zen/v1/models`:
1.  **Auth parsing**: It extracts the API key from the `Authorization` header.
2.  **Disabled Models**: It queries the database (`KeyTable`, `WorkspaceTable`, `ModelTable`) to find if any models have been explicitly disabled for that workspace/key.
3.  **Filtration**: It reads from `ZenData.list("full").models`, filters out any global IDs ending in `:global`, filters out disabled models, and models starting with `alpha-`.
4.  **Response Format**: Returns a standard OpenAI style list `{"object": "list", "data": [{"id": "model-id", "object": "model", ...}]}`.

## 5. Rate Limiting
OpenCode Zen implements multiple tiers of rate limiting:
*   **IP Rate Limiter (`ipRateLimiter.ts`)**: Limits requests per IP. Checks lifetime requests (e.g. for default free models) vs daily limit thresholds to avoid abuse.
*   **API Key Rate Limiter (`keyRateLimiter.ts`)**: Tracks requests per API key. Tracks request counts grouped by `modelId` and an interval string formatted to the minute (`yyyyMMddHHmm`), defaulting to 500 requests per minute unless specified.
*   **Model TPM Limiter (Tokens Per Minute) (`modelTpmLimiter.ts`)**: Limits input token usage. Groups by `provider/model` and tracks input tokens used in the current minute interval.
*   **Model TPS Limiter (Tokens Per Second) (`modelTpsLimiter.ts`)**: Tracks the generation speed. Calculates `tps = (tokens / (tsLastByte - tsFirstByte)) * 1000`. Keeps track of `qualify` vs `unqualify` requests to determine if a model is responding slowly.
*   **Trial Limiter (`trialLimiter.ts`)**: Enforces promo token limits for trial users based on IP. Disables specific trial providers once the combined token usage exceeds the free limit bounds.

## 6. File Uploads (Images)
OpenCode Zen handles image inputs natively by standardizing the content payload block across different providers (OpenAI, Anthropic, Google).
*   **Standardization**: Internally, it converts provider-specific blocks into a `CommonContentPart` format.
*   **Image URL**: If an `image_url` property is found, it will proxy it. `image_url` can either be an external `url: "https://..."` or a Base64 string payload (`data:image/jpeg;base64,...`).
*   Example in Anthropic conversion (`anthropic.ts`): It correctly maps `image_url` payloads back to the Anthropic `image` type `source` block (`{ type: 'base64', media_type: ..., data: ... }`).

## 7. Request and Response Handling
The routing is centralized in `handler.ts`.
1.  **Parsing**: The handler receives the raw event, determines the target model, API key, and whether it's streaming.
2.  **Format Converters**: It utilizes `createBodyConverter` (`provider.ts`) to convert the incoming body to an internal generic `CommonRequest` type (`fromAnthropicRequest`, `fromOpenaiRequest`, etc.) and then maps it into the specific provider's expected body format.
3.  **Forwarding**: It makes a fetch request to the provider's upstream URL, modifying the headers to inject the provider API key via `modifyHeaders` (e.g., `googleHelper` in `google.ts`).
4.  **Response Transformation**:
    *   **Unary**: Uses `createResponseConverter` to convert the provider's `CommonResponse` back into the format requested by the user.
    *   **Streaming**: Processes Server-Sent Events (SSE). Uses `createStreamPartConverter` to convert `CommonChunk` formats line by line (e.g., Anthropic's `message_delta` to OpenAI's `response.output_text.delta`) via `fromAnthropicChunk` -> `toOpenaiChunk` or similar.
5.  **Cost and Usage Tracking**: Parses the chunk deltas or response usage to calculate input/output/reasoning/cache tokens, calculates cost in microcents, and persists usage data to the billing Database (`trackUsage()`).
