# System Test Report (STR) — audio service

## 1. Test run

| Item | Value |
| --- | --- |
| Commit | 390d63326135 + changes |
| Version of the image `gustav_audio_service` | 0.0.6 |
| Date of the test run | 2026-12-24 |

## 2. Results

Tests passed: 405

### 2.1 Failed tests

None.

### 2.2 Skipped tests

| Test | Reason |
| --- | --- |
| `tests/test_openvino_cache_target.py::test_a_new_process_gives_the_same_text_from_the_openvino_model_cache` (3 cases) | The test host is not the target host: no Intel GPU, no NPU, no downloaded models. |
| `tests/test_parakeet_target.py::test_parakeet_loads_and_transcribes` (2 cases) | The test host is not the target host: no Intel GPU, no NPU, no downloaded models. |
| `tests/test_whisper_target.py::test_whisper_loads_on_the_gpu_and_transcribes` | The test host is not the target host: no Intel GPU, no downloaded models. |
| `tests/test_vad_target.py::test_the_model_gives_one_low_probability_for_each_frame_of_quiet_audio` | The models folder of the test host does not have the model `silero-vad`. |
| `tests/test_vad_target.py::test_the_splitter_cuts_quiet_audio_at_the_middle_of_the_window` | The models folder of the test host does not have the model `silero-vad`. |

## 3. Line coverage

| Scope | Line coverage |
| --- | --- |
| Project | 95 % |
| Main process | 96 % |
| Worker | 91 % |
