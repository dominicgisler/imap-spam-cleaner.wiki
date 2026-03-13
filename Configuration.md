# Overview

The full configuration is placed inside a `config.yml`. It consists of the following parts:

- [Logging](https://github.com/dominicgisler/imap-spam-cleaner/wiki/Configuration#logging)
- [Providers](https://github.com/dominicgisler/imap-spam-cleaner/wiki/Configuration#providers)
- [Whitelists](https://github.com/dominicgisler/imap-spam-cleaner/wiki/Configuration#whitelists)
- [Inboxes](https://github.com/dominicgisler/imap-spam-cleaner/wiki/Configuration#inboxes)

```yaml
logging:
  # ...

providers:
  # ...

whitelists:
  # ...

inboxes:
  # ...
```

## Logging

| Field   | Type   | Required | Default | Description         | Options                                                      |
|---------|--------|----------|---------|---------------------|--------------------------------------------------------------|
| `level` | string | no       | info    | Log verbosity level | `panic`, `fatal`, `error`, `warn`, `info`, `debug`, `trace ` |

Defining a level will enable all levels above and including the used one.
Example: setting it to `warn` will enable `panic`, `fatal`, `error` and `warn` - using `trace` will enable all possible logging messages.

At the moment only `error`, `warn`, `info` and `debug` are in use.

Example:

```yaml
logging:
  level: debug
```

## Providers

| Field    | Type   | Required | Description                     | Options                            |
|----------|--------|----------|---------------------------------|------------------------------------|
| `type`   | string | yes      | Provider implementation         | `openai`, `ollama`, `spamassassin` |
| `config` | object | yes      | Provider-specific configuration |                                    |

A list of providers, which can be reused by inboxes.
Each provider is identified by a name (`prov1` in the following example) and will be referenced by that name.
You can find a detailed description for the options on the individual provider pages.

Example:

```yaml
providers:
  prov1:
    type: openai
    config:
      apikey: some-api-key
      model: gpt-4o-mini
      maxsize: 100000
```

## Whitelists

Whitelists are individual lists identified by a name (`whitelist1` and `whitelist2` in the following example) which can be reused in inboxes.
The lists contain regexes for the sender of a mail, if the regex matches, the message will be skipped.

Example:

```yaml
whitelists:                       
  whitelist1:                     
    - ^.* <info@example.com>$
    - ^.* <contact@domain.com>$
  whitelist2:
    - ^.* <.*@example.com>$
    - ^.* <.*@domain.com>$
```

## Inboxes

| Field       | Type     | Required | Description                                             | Example           |
|-------------|----------|----------|---------------------------------------------------------|-------------------|
| `schedule`  | string   | yes      | Cron schedule defining when spam analysis runs          | `*/5 * * * *`     |
| `host`      | string   | yes      | IMAP server hostname                                    | `mail.domain.tld` |
| `port`      | integer  | yes      | IMAP port                                               | `143`             |
| `tls`       | boolean  | no       | Enable TLS                                              | `false`           |
| `username`  | string   | yes      | IMAP username                                           | `user@domain.tld` |
| `password`  | string   | yes      | IMAP password                                           | `mypass`          |
| `provider`  | string   | yes      | Provider used for spam detection                        | `prov1`           |
| `inbox`     | string   | yes      | Folder to scan                                          | `INBOX`           |
| `spam`      | string   | yes      | Folder where spam messages are moved                    | `INBOX.Spam`      |
| `minscore`  | integer  | yes      | Minimum spam score required to classify as spam (0–100) | `75`              |
| `minage`    | duration | no       | Minimum age of message before scanning                  | `0h`              |
| `maxage`    | duration | no       | Maximum age of message considered                       | `24h`             |
| `whitelist` | string   | no       | Whitelist to use                                        | `whitelist1`      |

```yaml
inboxes:
  - schedule: "* * * * *"
    host: mail.domain.tld
    port: 143
    tls: false
    username: user@domain.tld
    password: mypass
    provider: prov1
    inbox: INBOX
    spam: INBOX.Spam
    minscore: 75
    minage: 0h
    maxage: 24h
    whitelist: whitelist1
```