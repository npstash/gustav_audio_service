# Requirement Trace (TRACE) — Audio service

**SDD template version:** 2/Service

## Terms

None.

## 1. Requirements

| DESIGN item | Container | Component | Module |
| --- | --- | --- | --- |
| DESIGN 6.1.1 | Main process | api | `src/gustav_audio_service/main/api.py` |
| DESIGN 6.1.1: Request | Main process | api | `src/gustav_audio_service/main/forms.py` |
| DESIGN 6.1.1: Result | Main process | api | `src/gustav_audio_service/main/responses.py` |
| DESIGN 6.1.1: Errors | Main process | api | `src/gustav_audio_service/main/errors.py` |
| DESIGN 6.1.1: Errors | Main process | api | `src/gustav_audio_service/main/responses.py` |
| DESIGN 6.1.1: Failures | Main process | worker pool | `src/gustav_audio_service/main/process_pool.py` |
| DESIGN 6.1.1: Failures | Main process | transcription | `src/gustav_audio_service/main/service.py` |
| DESIGN 6.1.1: Cancellation | Main process | transcription | `src/gustav_audio_service/main/service.py` |
| DESIGN 6.1.1: Jobs | Main process | job store | `src/gustav_audio_service/main/jobs.py` |
| DESIGN 6.1.1: Configurations | Main process | selection | `src/gustav_audio_service/main/selection.py` |
| DESIGN 6.1.1: Configurations | Main process | — | `src/gustav_audio_service/config.py` |
| DESIGN 6.1.1: Configurations | Main process | — | `config/config.yaml` |
| DESIGN 6.1.2 | Main process | selection | `src/gustav_audio_service/main/selection.py` |
| DESIGN 6.1.3: Request list | Main process | request list | `src/gustav_audio_service/main/requests.py` |
| DESIGN 6.1.3: Memory | Main process | request list | `src/gustav_audio_service/main/requests.py` |
| DESIGN 6.1.3: Memory | Main process | transcription | `src/gustav_audio_service/main/service.py` |
| DESIGN 6.1.3: Slots | Main process | chunk scheduler | `src/gustav_audio_service/main/scheduler.py` |
| DESIGN 6.1.3: Ready requests | Main process | transcription | `src/gustav_audio_service/main/service.py` |
| DESIGN 6.1.3: Rules | Main process | chunk scheduler | `src/gustav_audio_service/main/scheduler.py` |
| DESIGN 6.1.4: Decode | Main process | decoder | `src/gustav_audio_service/main/ffmpeg_decoder.py` |
| DESIGN 6.1.4: Split | Main process | splitter | `src/gustav_audio_service/main/splitter.py` |
| DESIGN 6.1.4: Split | Main process | voice activity detector | `src/gustav_audio_service/main/vad.py` |
| DESIGN 6.1.4: Split | Main process | voice activity detector | `src/gustav_audio_service/main/openvino_vad.py` |
| DESIGN 6.1.4: Preprocessing | Main process | preprocessing | `src/gustav_audio_service/main/preprocess.py` |
| DESIGN 6.1.4: Preprocessing | Main process | transcription | `src/gustav_audio_service/main/service.py` |
| DESIGN 6.1.4: Repetition check | Main process | chunk results | `src/gustav_audio_service/main/chunk_results.py` |
| DESIGN 6.1.4: Combined configuration | Main process | chunk results | `src/gustav_audio_service/main/chunk_results.py` |
| DESIGN 6.1.4: Merge | Main process | merger | `src/gustav_audio_service/main/merger.py` |
| DESIGN 6.1.4: Language | Main process | merger | `src/gustav_audio_service/main/merger.py` |
| DESIGN 6.1.5 | Main process | speakers | TRACE-OI-01 |
| DESIGN 6.1.5 | Main process | persona client | TRACE-OI-01 |
| DESIGN 6.1.6 | Main process | — | `src/gustav_audio_service/__main__.py` |
| DESIGN 6.1.6 | Main process | — | `src/gustav_audio_service/cli.py` |
| DESIGN 6.1.6 | Main process | — | `src/gustav_audio_service/download.py` |
| DESIGN 6.1.6 | Main process | — | `src/gustav_audio_service/main/server.py` |
| DESIGN 6.1.6 | — | — | `run.sh` |
| DESIGN 6.1.6 | — | — | `prepare.sh` |
| DESIGN 6.2.1 | Main process | speakers | TRACE-OI-01 |
| DESIGN 6.2.2 | Worker | engine provider | `src/gustav_audio_service/worker/engine.py` |
| DESIGN 6.2.2 | Worker | engine provider | `src/gustav_audio_service/worker/whisper.py` |
| DESIGN 6.2.2 | Worker | engine provider | `src/gustav_audio_service/worker/parakeet.py` |
| DESIGN 6.2.2 | Worker | engine provider | `src/gustav_audio_service/worker/parakeet_features.py` |
| DESIGN 6.2.2 | Worker | registry | `src/gustav_audio_service/worker/registry.py` |
| DESIGN 6.2.2 | Main process | — | `src/gustav_audio_service/shared.py` |
| DESIGN 6.2.3 | Main process | worker pool | `src/gustav_audio_service/main/worker_pool.py` |
| DESIGN 6.2.3 | Main process | worker pool | `src/gustav_audio_service/main/process_pool.py` |
| DESIGN 6.2.3: Errors | Main process | — | `src/gustav_audio_service/shared.py` |
| DESIGN 6.2.4 | Worker | worker loop | `src/gustav_audio_service/worker/process.py` |
| DESIGN 6.2.4 | Worker | worker loop | `src/gustav_audio_service/worker/messages.py` |
| DESIGN 6.2.5: Decoder | Main process | decoder | `src/gustav_audio_service/main/decoder.py` |
| DESIGN 6.2.5: Decoder | Main process | decoder | `src/gustav_audio_service/main/ffmpeg_decoder.py` |
| DESIGN 6.2.5: Splitter | Main process | splitter | `src/gustav_audio_service/main/splitter.py` |
| DESIGN 6.2.5: Splitter | Main process | splitter | `src/gustav_audio_service/main/chunks.py` |
| DESIGN 6.2.5: Voice activity detector | Main process | voice activity detector | `src/gustav_audio_service/main/vad.py` |
| DESIGN 6.2.5: Voice activity detector | Main process | voice activity detector | `src/gustav_audio_service/main/openvino_vad.py` |
| DESIGN 6.2.5: Merger | Main process | merger | `src/gustav_audio_service/main/merger.py` |
| DESIGN 6.2.5: Use by the request owner | Main process | transcription | `src/gustav_audio_service/main/service.py` |
| DESIGN 6.2.6: Transcription service | Main process | transcription | `src/gustav_audio_service/main/transcription.py` |
| DESIGN 6.2.6: Transcription service | Main process | transcription | `src/gustav_audio_service/main/service.py` |
| DESIGN 6.2.6: Request handle | Main process | transcription | `src/gustav_audio_service/main/transcription.py` |
| DESIGN 6.2.6: Request handle | Main process | transcription | `src/gustav_audio_service/main/service.py` |
| DESIGN 6.2.6: Errors | Main process | — | `src/gustav_audio_service/main/errors.py` |
| DESIGN 6.2.6: Selection | Main process | selection | `src/gustav_audio_service/main/selection.py` |
| DESIGN 6.2.6: Request list | Main process | request list | `src/gustav_audio_service/main/requests.py` |
| DESIGN 6.2.6: Chunk scheduler | Main process | chunk scheduler | `src/gustav_audio_service/main/scheduler.py` |
| DESIGN 6.2.6: Chunk scheduler | Main process | chunk scheduler | `src/gustav_audio_service/main/clock.py` |
| DESIGN 6.2.6: Chunks | Main process | transcription | `src/gustav_audio_service/main/service.py` |
| DESIGN 8.1 | Main process | request list | `src/gustav_audio_service/main/requests.py` |
| DESIGN 8.1 | Main process | chunk scheduler | `src/gustav_audio_service/main/scheduler.py` |
| DESIGN 8.1 | Main process | job store | `src/gustav_audio_service/main/jobs.py` |
| DESIGN 8.1 | Main process | decoder | `src/gustav_audio_service/main/decoder.py` |
| DESIGN 8.2 | Main process | — | `src/gustav_audio_service/config.py` |
| DESIGN 8.2 | Main process | — | `config/config.yaml` |

## 2. Open issues

- **TRACE-OI-01** — Not implemented: the speakers ([#1](https://github.com/npstash/gustav_audio_service/issues/1), [#2](https://github.com/npstash/gustav_audio_service/issues/2), [#3](https://github.com/npstash/gustav_audio_service/issues/3)).
