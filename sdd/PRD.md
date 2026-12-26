# Product Requirements Document (PRD) — Audio service

**SDD template version:** 2

## Terms

- **client:** A program that sends audio to the service and gets the transcript.
- **fingerprint:** The voice fingerprint of a speaker: a value that the speaker provider makes from audio.
- **identity:** The entry of one known speaker in Persona DB.
- **job:** A request that the service answers at once with a job ID. The client reads the state and the result later.
- **Persona DB:** The project gustav_persona_db. It holds the voice fingerprints and the metadata of each identity.
- **RAG client:** A future client. It sends long recordings, e.g. phone calls.
- **request:** One upload of a client with its form fields, from its acceptance to its result. It is a synchronous call or a job.
- **segment:** A part of a text, with its start time and its end time.
- **speaker provider:** The interface to the program that makes the fingerprint of a speaker and finds who spoke when.
- **transcript:** The text of the audio of a request, with its language and its segments.
- **upload:** The audio file of a request.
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

## 7. Constraints

- **C-01** — A client uploads its audio. The service needs no mounted media folder.

## 8. Open issues

None.
