<div align="center">

<img src="https://traduck.com/images/logo-traduck.png" alt="Traduck" width="120">

# Traduck

**Private machine translation on the web and through a simple API.**
Self-hosted engine, no third-party translation API, text deleted right after processing.

[**Translate now**](https://traduck.com) · [**API docs**](https://traduck.com/api-docs) · [**Pricing**](https://traduck.com/pricing) · [**FAQ**](https://traduck.com/faq)

</div>

---

## What it is

[Traduck](https://traduck.com) translates text between 35 languages. You can use it in the browser, with no account, or call it from your own code with an API key.

- **Runs on its own engine.** Translations are produced on Traduck's own servers. Your text is not forwarded to a third-party translation API.
- **Nothing is kept.** Text is deleted as soon as the translation is returned. Only usage metadata is kept (when, which language pair, how many characters), never the text itself.
- **One request is one request.** A single word and a 5,000-character page both count as one translation. Long texts never burn through a quota faster.
- **One quota for everything.** The website and the API share the same monthly allowance.
- **Language detection.** Set the source language to `auto` and Traduck works it out.

> This repository holds the public documentation of the service. Traduck itself is a hosted product; its source code is not published here.

## Plans

| | Free | Pro | Business |
|---|---|---|---|
| **Price** | €0 | €5 / month | €15 / month |
| **Translations per month** | 200 | 100,000 | Unlimited |
| **Languages** | All | All | All |
| **Web translator** | ✓ | ✓ | ✓ |
| **API access** | ✓ | ✓ | ✓ priority |
| **Processing** | Standard | Priority | Priority |
| **Support** | Community | E-mail | Priority |

Paid plans are billed monthly through Stripe and can be cancelled at any time from the billing page. Current prices are always on [traduck.com/pricing](https://traduck.com/pricing).

## API quick start

**1. Create a key** in your account, under *API Keys*. The full key is shown once, at creation.

**2. Send a request:**

```bash
curl -X POST https://traduck.com/api/v1/translate \
  -H "Authorization: Bearer tk_live_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{"text":"Hello, world!","source_lang":"en","target_lang":"fr"}'
```

**3. Read the answer:**

```json
{
  "translation": "Bonjour le monde !",
  "detected_language": null,
  "requests_remaining": 99999
}
```

## API reference

```
POST https://traduck.com/api/v1/translate
```

### Request body (JSON)

| Field | Type | Description |
|---|---|---|
| `text` | string | Text to translate, up to 5,000 characters. |
| `source_lang` | string | Language code of the text, or `auto` to detect it. |
| `target_lang` | string | Language code to translate into. |

### Response

| Field | Type | Description |
|---|---|---|
| `translation` | string | The translated text. |
| `detected_language` | string or null | Detected source language when `source_lang` is `auto`. |
| `requests_remaining` | integer or null | Translations left this month; `null` on the unlimited plan. |

### Errors

Errors come back as `{"error": {"code": "...", "message": "..."}}`.

| HTTP | `code` | Meaning |
|---|---|---|
| 400 | `invalid_request` | The body is not JSON with `text`, `source_lang` and `target_lang`. |
| 400 | `empty_text` | `text` is empty. |
| 400 | `text_too_long` | `text` is longer than 5,000 characters. |
| 401 | `missing_api_key` | No `Authorization: Bearer` header. |
| 401 | `invalid_api_key` | The key is wrong or has been revoked. |
| 405 | `method_not_allowed` | Use `POST`. |
| 429 | `quota_exceeded` | Monthly quota used up. |
| 429 | `concurrent_requests` | Send one request at a time per key. |

## Examples

### Python

```python
import requests

resp = requests.post(
    "https://traduck.com/api/v1/translate",
    headers={"Authorization": "Bearer tk_live_your_key_here"},
    json={"text": "Hello, world!", "source_lang": "auto", "target_lang": "de"},
    timeout=60,
)
data = resp.json()
if resp.ok:
    print(data["translation"])
else:
    print(data["error"]["code"], data["error"]["message"])
```

### JavaScript

```js
const res = await fetch("https://traduck.com/api/v1/translate", {
  method: "POST",
  headers: {
    "Authorization": "Bearer tk_live_your_key_here",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({ text: "Hello, world!", source_lang: "en", target_lang: "es" }),
});
const data = await res.json();
console.log(res.ok ? data.translation : data.error.message);
```

### PHP

```php
$ch = curl_init("https://traduck.com/api/v1/translate");
curl_setopt_array($ch, [
    CURLOPT_POST           => true,
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_HTTPHEADER     => [
        "Authorization: Bearer tk_live_your_key_here",
        "Content-Type: application/json",
    ],
    CURLOPT_POSTFIELDS     => json_encode([
        "text" => "Hello, world!", "source_lang" => "en", "target_lang" => "it",
    ]),
]);
$data = json_decode(curl_exec($ch), true);
echo $data["translation"] ?? $data["error"]["message"];
```

### Translating a list of strings

The API takes one text per call and one call at a time per key, so loop in sequence:

```python
import requests

API = "https://traduck.com/api/v1/translate"
HEADERS = {"Authorization": "Bearer tk_live_your_key_here"}

def translate(text, target, source="auto"):
    r = requests.post(API, headers=HEADERS, timeout=60,
                      json={"text": text, "source_lang": source, "target_lang": target})
    r.raise_for_status()
    return r.json()["translation"]

for line in ["Good morning", "Where is the station?", "Thank you very much"]:
    print(translate(line, "ja"))
```

## Language codes

| | | |
|---|---|---|
| `en` English | `fr` French | `es` Spanish |
| `de` German | `it` Italian | `pt` Portuguese |
| `nl` Dutch | `ru` Russian | `zh` Chinese |
| `ja` Japanese | `ko` Korean | `ar` Arabic |
| `bg` Bulgarian | `cs` Czech | `da` Danish |
| `el` Greek | `et` Estonian | `fi` Finnish |
| `hi` Hindi | `hu` Hungarian | `id` Indonesian |
| `lt` Lithuanian | `lv` Latvian | `nb` Norwegian |
| `pl` Polish | `ro` Romanian | `sk` Slovak |
| `sl` Slovenian | `sv` Swedish | `th` Thai |
| `tr` Turkish | `uk` Ukrainian | `vi` Vietnamese |
| `he` Hebrew | `hr` Croatian |  |

## Links

- Translator: [traduck.com](https://traduck.com)
- API documentation: [traduck.com/api-docs](https://traduck.com/api-docs)
- Pricing: [traduck.com/pricing](https://traduck.com/pricing)
- Questions and support: [traduck.com/contact](https://traduck.com/contact)

---

<div align="center">

© 2026 Traduck · [traduck.com](https://traduck.com)

</div>
