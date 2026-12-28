# System Test Report (STR) — audio service

**SDD template version:** 2

## 1. Test run

| Item | Value |
| --- | --- |
| Commit | 93a1b3477a82 |
| Version of the image `gustav_audio_service` | 0.0.7 |
| Date of the test run | 2026-12-28 |

## 2. Results

| Test framework | Tests passed |
| --- | --- |
| pytest | 407 |

### 2.1 Failed tests

None.

### 2.2 Expected failures

None.

### 2.3 Skipped tests

| Test | Reason |
| --- | --- |
| `tests/test_openvino_cache_target.py::test_a_new_process_gives_the_same_text_from_the_openvino_model_cache` (3 cases) | The usual run does not select the mark `target`. The test host is not the target host: no Intel GPU, no NPU, no downloaded models. |
| `tests/test_parakeet_target.py::test_parakeet_loads_and_transcribes` (2 cases) | The usual run does not select the mark `target`. The test host is not the target host: no Intel GPU, no NPU, no downloaded models. |
| `tests/test_whisper_target.py::test_whisper_loads_on_the_gpu_and_transcribes` | The usual run does not select the mark `target`. The test host is not the target host: no Intel GPU, no NPU, no downloaded models. |
| `tests/test_vad_target.py` (2 tests) | The usual run does not select the mark `target`. The test host is not the target host: no Intel GPU, no NPU, no downloaded models. |
| `tests/test_decoder_ffmpeg_target.py` (6 tests) | The usual run does not select the mark `target`. |

## 3. Line coverage

| Scope | Line coverage |
| --- | --- |
| Project | 96 % |
| `src/gustav_audio_service/` | 96 % |
| `src/gustav_audio_service/main/` | 96 % |
| `src/gustav_audio_service/worker/` | 92 % |
| `src/gustav_audio_service/__init__.py` | 100 % |
| `src/gustav_audio_service/__main__.py` | 0 % |
| `src/gustav_audio_service/cli.py` | 100 % |
| `src/gustav_audio_service/config.py` | 99 % |
| `src/gustav_audio_service/download.py` | 95 % |
| `src/gustav_audio_service/main/__init__.py` | 100 % |
| `src/gustav_audio_service/main/api.py` | 98 % |
| `src/gustav_audio_service/main/chunk_results.py` | 99 % |
| `src/gustav_audio_service/main/chunks.py` | 100 % |
| `src/gustav_audio_service/main/clock.py` | 100 % |
| `src/gustav_audio_service/main/decoder.py` | 100 % |
| `src/gustav_audio_service/main/errors.py` | 100 % |
| `src/gustav_audio_service/main/ffmpeg_decoder.py` | 96 % |
| `src/gustav_audio_service/main/forms.py` | 95 % |
| `src/gustav_audio_service/main/jobs.py` | 98 % |
| `src/gustav_audio_service/main/merger.py` | 100 % |
| `src/gustav_audio_service/main/openvino_vad.py` | 60 % |
| `src/gustav_audio_service/main/preprocess.py` | 100 % |
| `src/gustav_audio_service/main/process_pool.py` | 92 % |
| `src/gustav_audio_service/main/requests.py` | 100 % |
| `src/gustav_audio_service/main/responses.py` | 100 % |
| `src/gustav_audio_service/main/scheduler.py` | 98 % |
| `src/gustav_audio_service/main/selection.py` | 100 % |
| `src/gustav_audio_service/main/server.py` | 96 % |
| `src/gustav_audio_service/main/service.py` | 95 % |
| `src/gustav_audio_service/main/splitter.py` | 100 % |
| `src/gustav_audio_service/main/transcription.py` | 100 % |
| `src/gustav_audio_service/main/vad.py` | 100 % |
| `src/gustav_audio_service/main/worker_pool.py` | 100 % |
| `src/gustav_audio_service/shared.py` | 99 % |
| `src/gustav_audio_service/worker/__init__.py` | 100 % |
| `src/gustav_audio_service/worker/engine.py` | 100 % |
| `src/gustav_audio_service/worker/messages.py` | 100 % |
| `src/gustav_audio_service/worker/parakeet.py` | 83 % |
| `src/gustav_audio_service/worker/parakeet_features.py` | 100 % |
| `src/gustav_audio_service/worker/process.py` | 94 % |
| `src/gustav_audio_service/worker/registry.py` | 100 % |
| `src/gustav_audio_service/worker/whisper.py` | 95 % |
