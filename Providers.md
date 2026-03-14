# AI

The following prompt is used by the AI providers if no custom prompt is specified.

```
Analyze the following email for its spam potential.
Return a spam score between 0 and 100. Only answer with the number itself.

From: {{.From}}
To: {{.To}}
Delivered-To: {{.DeliveredTo}}
Cc: {{.Cc}}
Bcc: {{.Bcc}}
Subject: {{.Subject}}

Content:
{{.Content}}
```

# OpenAI

Uses OpenAI to analyze the message.

Configuration options:

| Field     | Type    | Required | Description                                      | Example        |
|-----------|---------|----------|--------------------------------------------------|----------------|
| `apikey`  | string  | yes      | OpenAI API key                                   | `some-api-key` |
| `model`   | string  | yes      | OpenAI model used for classification             | `gpt-5-mini`   |
| `maxsize` | integer | yes      | Maximum email size sent to the model (bytes)     | `100000`       |
| `prompt`  | string  | no       | The prompt which is sent to the model (optional) | _see above_    |

Example:

```yaml
providers:
  prov1:
    type: openai
    config:
      apikey: some-api-key
      model: gpt-5-mini
      maxsize: 100000
      prompt: |
        Analyze the following email for its spam potential.
        Return a spam score between 0 and 100. Only answer with the number itself.

        From: {{.From}}
        To: {{.To}}
        Delivered-To: {{.DeliveredTo}}
        Cc: {{.Cc}}
        Bcc: {{.Bcc}}
        Subject: {{.Subject}}

        Content:
        {{.Content}}
```

# Ollama

Uses a local LLM to analyze the message.

Configuration options:

| Field     | Type    | Required | Description                                      | Example                  |
|-----------|---------|----------|--------------------------------------------------|--------------------------|
| `url`     | string  | yes      | Ollama server URL                                | `http://127.0.0.1:11434` |
| `model`   | string  | yes      | Ollama model name used for classification        | `gpt-oss:20b`            |
| `maxsize` | integer | yes      | Maximum email size sent to the model (bytes)     | `100000`                 |
| `prompt`  | string  | no       | The prompt which is sent to the model (optional) | _see above_              |

Example:

```yaml
providers:
  prov1:
    type: ollama
    config:
      url: http://127.0.0.1:11434
      model: gpt-oss:20b
      maxsize: 100000
      prompt: |
        Analyze the following email for its spam potential.
        Return a spam score between 0 and 100. Only answer with the number itself.

        From: {{.From}}
        To: {{.To}}
        Delivered-To: {{.DeliveredTo}}
        Cc: {{.Cc}}
        Bcc: {{.Bcc}}
        Subject: {{.Subject}}

        Content:
        {{.Content}}
```

# SpamAssassin

Uses a SpamAssassin server for classification.

Configuration options:

| Field     | Type     | Required | Description                                  | Example     |
|-----------|----------|----------|----------------------------------------------|-------------|
| `host`    | string   | yes      | SpamAssassin host                            | `127.0.0.1` |
| `port`    | integer  | yes      | SpamAssassin port                            | `783`       |
| `maxsize` | integer  | yes      | Maximum email size sent to the model (bytes) | `300000`    |
| `timeout` | duration | yes      | Timeout for the request                      | `10s`       |

Example:

```yaml
providers:
  prov1:
    type: spamassassin
    config:
      host: 127.0.0.1
      port: 783
      maxsize: 300000
      timeout: 10s
```