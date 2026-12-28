# Releases

## 0.0.7 — 2026-12-28 — 93a1b3477a82

### Functional changes
- The labels `org.opencontainers.image.base.name`, `org.opencontainers.image.base.digest` and `org.opencontainers.image.created` replace the labels `gustav.base.image` and `gustav.build.time`.

## 0.0.6 — 2026-12-22 — 9dbb333240bb

### Functional changes
- The credential daemon has the new name `maya-creds-vaultkeeper-daemon`. The bundle and `prepare.sh` use the grants files `maya-creds-vaultkeeper-daemon-grants.yaml` and `maya-creds-vaultkeeper-daemon-grants.override.yaml`. They do not use the old names.

## 0.0.5 — 2026-12-21 — 4adb38bcb6ea

### Functional changes
- The container is in the Docker network `gustav` in place of the host network. It publishes no port.
- The service listens on each address of the container by default (`server.host`: `0.0.0.0`).
- The default address of Persona DB is `http://gustav_persona_db:38446`.

## 0.0.4 — 2026-12-19 — dd1cdb5a5655

### Functional changes
- The project has the new name gustav. The image is `ghcr.io/npstash/gustav_audio_service`, and the service, its environment variables and its folders use the name `gustav_audio_service`.

## 0.0.3 — 2026-12-16 — bf77e5d8fb98

### Functional changes
- The service can listen on more than one address. `server.host` is one address or a list of addresses.

## 0.0.2 — 2026-12-14 — f552683e9614

### Functional changes
- The verbose result gives the text of each worker of the request in the field `transcriptions`.

## 0.0.1 — 2026-12-11 — 7fa18eb855ca

### Functional changes
- The service changes speech to text through the OpenAI transcription API, with synchronous calls and jobs.
- The service runs the engines Whisper and Parakeet on the GPU and the NPU.
- The service lists its configurations. A request selects a configuration by its ID or by an alias.
- The combined configuration of Whisper and Parakeet checks the text for repetitions.
- The service splits long audio at the pauses and merges the texts of the chunks.
- The request classes priority, normal and background share the GPU and the NPU.
- The service limits the memory of all requests. A request over the limit gets 413.
- A release gives a container image and a deploy bundle.
