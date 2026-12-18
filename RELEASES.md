# Releases

## 0.0.3 — 2026-12-16 — e7c1e689825a

### Functional changes
- The service can listen on more than one address. `server.host` is one address or a list of addresses.

## 0.0.2 — 2026-12-14 — c3582f872b69

### Functional changes
- The verbose result gives the text of each worker of the request in the field `transcriptions`.

## 0.0.1 — 2026-12-11 — 84663846d451

### Functional changes
- Speech to text through the OpenAI transcription API, with synchronous calls and jobs.
- The engines Whisper and Parakeet on the GPU and the NPU.
- A list of the configurations. A request selects a configuration by its ID or by an alias.
- The combined configuration of Whisper and Parakeet with a check for repetitions.
- The service splits long audio at the pauses and merges the texts of the chunks.
- The request classes priority, normal and background share the GPU and the NPU.
- A limit of the memory of all requests. A request over the limit gets 413.
- A release gives a container image and a deploy bundle.
