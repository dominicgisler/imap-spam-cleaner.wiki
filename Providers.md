# OpenAI

Uses OpenAI to analyze the message, the following prompt is used:

```
Analyze the following email for its spam potential
Return a spam score between 0 and 100. Only answer with the number itself.

From: <msg.From>
To: <msg.To>
Delivered-To: <msg.DeliveredTo>
Cc: <msg.Cc>
Bcc: <msg.Bcc>
Subject: <msg.Subject>

Content:
<msg.Content>
```

Configuration options:

| Field     | Type    | Required | Description                                  | Example                            |
|-----------|---------|----------|----------------------------------------------|------------------------------------|
| `apikey`  | string  | yes      | OpenAI API key                               | `some-api-key`                     |
| `model`   | string  | yes      | OpenAI model used for classification         | `gpt-5-mini`                       |
| `maxsize` | integer | yes      | Maximum email size sent to the model (bytes) | `100000`                           |

Example:

```yaml
providers:
  prov1:
    type: openai
    config:
      apikey: some-api-key
      model: gpt-5-mini
      maxsize: 100000
```

# Ollama

Uses a local LLM to analyze the message, the following prompt is used:

```
Analyze the following email for its spam potential
Return a spam score between 0 and 100. Only answer with the number itself.

From: <msg.From>
To: <msg.To>
Delivered-To: <msg.DeliveredTo>
Cc: <msg.Cc>
Bcc: <msg.Bcc>
Subject: <msg.Subject>

Content:
<msg.Content>
```

Configuration options:

| Field     | Type    | Required | Description                                  | Example                  |
|-----------|---------|----------|----------------------------------------------|--------------------------|
| `url`     | string  | yes      | Ollama server URL                            | `http://127.0.0.1:11434` |
| `model`   | string  | yes      | Ollama model name used for classification    | `gpt-oss:20b`            |
| `maxsize` | integer | yes      | Maximum email size sent to the model (bytes) | `100000`                 |

Example:

```yaml
providers:
  prov1:
    type: ollama
    config:
      url: http://127.0.0.1:11434
      model: gpt-oss:20b
      maxsize: 100000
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