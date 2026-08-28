---
description: OpenFeature Remote Evaluation Protocol with flagd
---

# Overview

![EXPERIMENTAL](https://img.shields.io/badge/status-experimental-red)

flagd supports the [OpenFeature Remote Evaluation Protocol](https://github.com/open-feature/protocol) for flag evaluations.
The service starts on port `8016` by default and this can be changed using startup flag `--ofrep-port` (or `-r` shothand flag).

## Usage

Given flagd is running with flag configuration for `myBoolFlag`, you can evaluate the flag with OFREP API with following curl request,

```shell
curl -X POST 'http://localhost:8016/ofrep/v1/evaluate/flags/myBoolFlag'
```

To evaluate all flags currently configured at flagd, use OFREP bulk evaluation request,

```shell
curl -X POST 'http://localhost:8016/ofrep/v1/evaluate/flags'
```

See the [cheat sheet](./cheat-sheet.md#ofrep-api-http) for more OFREP examples including context-sensitive evaluation and selectors.

## Change notifications (SSE)

flagd can notify OFREP clients about flag configuration changes through a
[Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-Sent_Events) (SSE)
endpoint, following the OpenFeature protocol's event-streams specification (ADR-0008).

The endpoint is enabled by default and can be disabled with the `--ofrep-sse-enabled=false` startup flag.
The stream is served on the OFREP port at `/ofrep/v1/sse/{channel}`, where `{channel}` is the URL-escaped
[selector expression](./selector-syntax.md) the client wants notifications for.
Subscribing to the bare `/ofrep/v1/sse` path notifies about changes to every flag.

```shell
# stream change notifications for all flags
curl -N 'http://localhost:8016/ofrep/v1/sse'

# stream change notifications for the flags of the 'myFlags.json' source
curl -N 'http://localhost:8016/ofrep/v1/sse/myFlags.json'
```

### Advertising the stream to clients

Bulk evaluation responses include an `eventStreams` block that tells clients where to subscribe:

```json
{
  "flags": [],
  "metadata": {},
  "eventStreams": [
    {
      "type": "sse",
      "inactivityDelaySec": 120,
      "endpoint": {
        "requestUri": "/ofrep/v1/sse"
      }
    }
  ]
}
```

Clients resolve `endpoint.requestUri` against the OFREP base URL they are already talking to.
When flagd runs behind a proxy or a different externally visible origin, set the
`--ofrep-sse-public-url` startup flag to advertise an absolute origin
(`endpoint.origin`) in addition to the request URI.

The `inactivityDelaySec` value advises clients how long they may keep an idle stream open.
It defaults to `120` and can be changed with the `--ofrep-sse-inactivity-delay` startup flag.

### Change events

When the flag configuration changes, the stream emits an event with an envelope of type `message`
and a JSON payload of type `refetchEvaluation`, carrying the new configuration version:

```text
event: message
id: 1710000000000
data: {"type":"refetchEvaluation","etag":"<etag>","lastModified":1710000000}
```

Clients receiving this event should re-run bulk evaluation to obtain the updated flags.
Idle streams also receive SSE comments (`: keep-alive`) as heartbeats.

### Conditional (cached) evaluation

While a client is subscribed to a stream, bulk evaluation responses carry an `ETag` header and a
`flagConfigLastModified` value in the response `metadata`.
A client that already holds the current configuration version can send it back in the
`If-None-Match` request header, and flagd answers with `304 Not Modified` instead of re-evaluating
every flag:

```shell
curl -N -H 'If-None-Match: <etag>' -X POST 'http://localhost:8016/ofrep/v1/evaluate/flags'
```

## Monitoring

The OFREP endpoint is instrumented with OpenTelemetry HTTP and flag evaluation metrics.
See the [Monitoring reference](./monitoring.md#http-metrics) for the full list of exposed metrics and their attributes.
