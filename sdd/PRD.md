# Product Requirements Document (PRD) — Audio service

**SDD template version:** 2/Service

## Terms

- **RAG client:** A future client. It sends long recordings, e.g. phone calls.
- **speaker provider:** The interface to the program that makes the fingerprint of a speaker and finds who spoke when.
- **voice client:** The client of gustav_voice_code. It sends short clips of voice commands.

## 1. Goal and context

- **Vision:** The audio service changes speech to text for several clients. A client sends audio and gets the transcript. On request, the service also tells who spoke.

## 4. Scope

### In scope

- Speech to text for the audio that a client uploads: short clips of voice commands and long recordings, e.g. phone calls.
- On request, the speakers of the audio.

### Out of scope (non-goals)

- The real speaker provider.
- TLS and authentication.
- Persona DB. It is a separate project.

## 6. Drivers

- **D-01** — Several clients use one service for speech to text: the voice client and the RAG client.
- **D-02** — The voice client sends voice commands. It needs the answer fast.
- **D-03** — The RAG client sends long recordings. It has no time limit.
- **D-04** — The service shares one GPU and one NPU between all requests.
- **D-05** — A fault in the service container must not give access to the host.
- **D-06** — The audio is private speech.

## 7. Constraints

- **C-01** — A client uploads its audio. The service needs no mounted media folder.
- **C-02** — The service publishes no port. Only the containers of its Docker networks reach it. These containers are trusted: the service has no TLS and no authentication.

## 8. Open issues

None.
