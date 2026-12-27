# Software Test Plan (STP) — audio service

**SDD template version:** 2

## Terms

- **target test:** A test with the mark `target`. It needs an item of the target environment.

## Test environment

### Test doubles

| Test double | File | Stands for |
| --- | --- | --- |
| Fake engine provider | `tests/fake_engine.py` | An engine provider. The tests of the configuration, the worker and the worker pool use it in real worker processes. The first sample of a chunk selects its behaviour: a result, an error, an exit of the process, no answer or a slow answer. It writes its loads and its state into files of a temporary folder. |
| Fake ffmpeg | `tests/fake_ffmpeg.py` | The ffmpeg command line, for the tests of the decoder. The first bytes of the input file select its behaviour: a failure, no samples, a slow run or no end. It writes one line for each start and each end into a file of the test. |
| Fake voice activity detector | `tests/fake_vad.py` | The voice activity detector, for the tests of the splitter, of the transcription, of the api and of `serve`. It gives the probability 0 to each frame that starts in a pause of the test, and 1 to each other frame. It counts its calls. |
| Fake worker pool | `tests/fake_worker_pool.py` | The worker pool, for the tests of the transcription, of the api and of `serve`. It is a verified fake: the contract suite `tests/test_worker_pool_contract.py` runs against the worker pool with real worker processes and against the fake. The test ends each chunk with a result or a failure. |
| Fake decoder, fake splitter, fake clock | `tests/fake_pipeline.py` | The decoder, the splitter and the clock, for the tests of the transcription, of the api and of `serve`. An upload is a text with a tag and a number of chunks. A gate stops the decode or the split of a tag until the test opens it. The test moves the fake clock. |
| Fake snapshot function | `tests/test_download.py` | The download from Hugging Face. It records each call and writes one file, or raises an error. |
| Fake result objects, fake joint network and fake model | `tests/test_whisper.py`, `tests/test_parakeet.py` | The objects of OpenVINO and OpenVINO GenAI, for the tests of the two engine providers. These tests load no model. |

- The tests of the preprocessing functions, of the repetition check and of the merge of a combined configuration use no fake.
- The selection, the transcription and the api use the configuration set of `tests/test_selection.py`: four workers of the fake engines `engine-a` and `engine-b`, a combined configuration and aliases, in the structure of the default set.
- The tests that do not test an engine provider name no engine of the configuration file.

### Test data

The test data is in `tests/data/`.

| File | Content | Source and licence |
| --- | --- | --- |
| `fleurs_pl_1.wav` | 6.48 s of read Polish speech, 16 kHz, mono, 16-bit WAV. | The dev set `pl_pl` of [FLEURS](https://huggingface.co/datasets/google/fleurs), file `15287214836730084554.wav` (Google, CC BY 4.0). It is changed from 32-bit float to 16-bit. Reference: Conneau et al., "FLEURS: Few-shot Learning Evaluation of Universal Representations of Speech", 2022. |
| `parakeet_mel_reference.npy` | The mel features of `nemo128.onnx` for the test signal of `make_parakeet_mel_reference.py`. | Made by `make_parakeet_mel_reference.py` of this project. |
| `make_parakeet_mel_reference.py` | The script that makes `parakeet_mel_reference.npy` with onnxruntime, outside the image. The tests do not run it. They use its test signal: tones and noise with a fixed seed. | This project. |

### Isolation

- Each file that a test writes is in `.local_assets/` of the project: the temporary folders of pytest in `.local_assets/pytest/`, the cache of pytest in `.local_assets/pytest-cache/`.
- Each test of `tests/test_download.py` sets `XDG_CONFIG_HOME` to a folder without `gustav_audio_service/config.yaml`. The command line then uses `config/config.yaml` of the project, unless the test writes a user file. The tests of the command line set the models folder to a temporary folder.
- The tests of the worker and of the worker pool start real worker processes in the `spawn` mode. Each test stops its processes.
- The tests of `serve` open a real HTTP server on a free port of the loopback addresses. The tests of the api use the test client of aiohttp.
- A test that is no target test uses no network outside the host, no GPU, no NPU, no ffmpeg and no downloaded model.
- A target test of an engine provider uses new compile caches in a temporary folder and deletes them after the test. It does not write into the cache folder of the service.

## 1. Automatic tests

- **Framework:** pytest
- **Command:** `run.sh test [pytest args]`, or `.venv/bin/python -m pytest` in the venv that `run.sh test` makes.
- **Marks:** none. `pytest.ini` deselects the mark `target`.
- **Needs:** none

| Item | Tests |
| --- | --- |
| DESIGN 6.1.1: Request | `tests/test_api_forms.py::test_parse_fields_gives_the_defaults_and_normalizes_the_values`, `tests/test_api_forms.py::test_parse_fields_reads_priority`, `tests/test_api_forms.py::test_parse_fields_reads_audio_preprocessing`, `tests/test_api_forms.py::test_parse_fields_rejects_a_missing_or_bad_field`, `tests/test_api_forms.py::test_the_limits_are_in_binary_megabytes`, `tests/test_api.py::test_transcription_errors_give_the_error_form`, `tests/test_api.py::test_the_fields_priority_and_audio_preprocessing_reach_the_request`, `tests/test_api.py::test_a_body_that_is_not_a_multipart_form_gives_400`, `tests/test_api.py::test_a_body_over_the_limit_gives_413_before_the_read`, `tests/test_service.py::test_a_prompt_without_the_capability_gives_a_warning`, `tests/test_service.py::test_a_prompt_with_a_guard_without_the_capability_gives_no_warning` |
| DESIGN 6.1.1: Result | `tests/test_api_forms.py::test_format_result_json_has_only_the_text`, `tests/test_api_forms.py::test_format_result_verbose_json_has_each_field_with_times_in_milliseconds`, `tests/test_api.py::test_transcription_returns_json_and_verbose_json`, `tests/test_api.py::test_a_combined_result_lists_the_primary_then_the_guard` |
| DESIGN 6.1.1: Errors | `tests/test_api_forms.py::test_error_body_and_service_error`, `tests/test_api.py::test_transcription_errors_give_the_error_form`, `tests/test_api.py::test_a_body_over_the_limit_gives_413_before_the_read`, `tests/test_api.py::test_a_full_request_list_gives_429_with_retry_after`, `tests/test_api.py::test_audio_over_the_free_memory_gives_413_request_memory_exceeded`, `tests/test_api.py::test_a_failed_request_gives_500`, `tests/test_api.py::test_a_waiting_request_gets_503_when_the_service_stops`, `tests/test_api.py::test_unknown_paths_and_methods_give_the_error_form` |
| DESIGN 6.1.1: Failures | `tests/test_api.py::test_a_failed_request_gives_500`, `tests/test_service.py::test_a_failed_chunk_fails_the_request_and_other_requests_continue`, `tests/test_service.py::test_load_failed_fails_the_waiting_requests_of_that_worker` |
| DESIGN 6.1.1: Cancellation | `tests/test_api.py::test_a_client_that_closes_the_connection_cancels_the_request`, `tests/test_api.py::test_delete_cancels_a_running_job_and_removes_a_done_job`, `tests/test_service.py::test_cancel_of_a_request_with_a_running_chunk`, `tests/test_service.py::test_cancel_during_the_decode_and_during_the_split` |
| DESIGN 6.1.1: Jobs | `tests/test_api.py::test_the_fields_priority_and_audio_preprocessing_reach_the_request`, `tests/test_api.py::test_a_full_request_list_gives_429_with_retry_after`, `tests/test_api.py::test_a_waiting_request_gets_503_when_the_service_stops`, `tests/test_api.py::test_job_errors_of_the_form_give_the_error_form`, `tests/test_api.py::test_job_lifecycle_and_ttl`, `tests/test_api.py::test_a_failed_job_has_the_error_and_stays_for_the_ttl`, `tests/test_api.py::test_unknown_jobs_give_404`, `tests/test_api.py::test_delete_cancels_a_running_job_and_removes_a_done_job` |
| DESIGN 6.1.1: Configurations | `tests/test_api_forms.py::test_model_entries_of_the_configurations_and_of_the_aliases`, `tests/test_api.py::test_models_lists_the_configurations_then_the_aliases`, `tests/test_config.py::test_default_config_has_the_design_configurations`, `tests/test_selection.py::test_the_traits_are_properties_of_the_workers`, `tests/test_selection.py::test_the_guard_is_the_worker_with_the_trait_no_hallucination_in_each_order` |
| DESIGN 6.1.2 | `tests/test_selection.py::test_selection_of_configurations_and_aliases`, `tests/test_selection.py::test_the_field_priority_gives_the_class`, `tests/test_selection.py::test_the_combined_configuration_has_a_primary_and_a_guard`, `tests/test_selection.py::test_selection_errors_have_the_codes_of_the_design`, `tests/test_selection.py::test_unknown_values_of_model_are_not_found`, `tests/test_selection.py::test_the_errors_of_model_come_before_the_errors_of_the_language`, `tests/test_service.py::test_selection_errors_raise_at_once_and_add_no_request`, `tests/test_service.py::test_each_worker_of_the_configuration_must_know_the_language` |
| DESIGN 6.1.3: Request list | `tests/test_service.py::test_request_list_limits`, `tests/test_service.py::test_the_request_list_rejects_limits_that_are_not_valid`, `tests/test_api.py::test_a_full_request_list_gives_429_with_retry_after` |
| DESIGN 6.1.3: Memory | `tests/test_service.py::test_the_memory_of_the_request_list_has_a_limit_with_a_reserve_for_priority`, `tests/test_service.py::test_an_upload_over_the_free_memory_of_its_class_is_not_accepted`, `tests/test_service.py::test_a_decode_that_ends_after_another_decode_checks_the_limit_again`, `tests/test_api.py::test_audio_over_the_free_memory_gives_413_request_memory_exceeded` |
| DESIGN 6.1.3: Slots | `tests/test_service.py::test_a_request_runs_each_chunk_on_its_worker_in_the_order_of_the_audio`, `tests/test_service.py::test_a_combined_chunk_runs_on_both_slots_and_starts_only_when_both_are_free`, `tests/test_service.py::test_a_failed_guard_chunk_fails_the_combined_request_when_both_chunks_end` |
| DESIGN 6.1.3: Rules | `tests/test_service.py::test_priority_request_excludes_other_requests_also_during_its_decode`, `tests/test_service.py::test_priority_requests_run_in_arrival_order_one_chunk_at_a_time_and_lock_each_slot`, `tests/test_service.py::test_a_running_chunk_of_a_priority_request_locks_each_slot_also_after_its_end`, `tests/test_service.py::test_grace_starts_at_the_end_of_the_last_chunk_and_blocks_only_the_gpu`, `tests/test_service.py::test_a_priority_request_with_no_chunk_that_ran_starts_no_grace`, `tests/test_service.py::test_a_priority_request_that_ends_after_a_chunk_ran_starts_the_grace`, `tests/test_service.py::test_normal_requests_run_by_readiness_and_keep_the_gpu`, `tests/test_service.py::test_a_normal_request_keeps_the_npu_and_runs_beside_a_normal_request_on_the_gpu`, `tests/test_service.py::test_the_grace_keeps_a_combined_normal_request_from_both_slots` |
| DESIGN 6.1.4: Decode | `tests/test_decoder.py::test_wav_fast_path_converts_the_samples_without_ffmpeg`, `tests/test_decoder.py::test_other_wav_goes_to_ffmpeg`, `tests/test_decoder.py::test_bytes_that_are_not_wav_go_to_ffmpeg`, `tests/test_decoder.py::test_ffmpeg_failure_raises_decode_error_and_leaves_no_file`, `tests/test_decoder.py::test_max_samples_limits_the_wav_fast_path_and_ffmpeg`, `tests/test_decoder.py::test_ffmpeg_arguments_have_a_time_limit_only_with_max_samples`, `tests/test_decoder.py::test_at_most_concurrency_ffmpeg_processes_run`, `tests/test_decoder.py::test_decode_keeps_the_event_loop_free` |
| DESIGN 6.1.4: Split | `tests/test_splitter.py::test_audio_up_to_the_maximum_is_one_chunk_without_the_detector`, `tests/test_splitter.py::test_one_sample_over_the_maximum_runs_the_detector_and_cuts_with_an_overlap`, `tests/test_splitter.py::test_the_splitter_cuts_at_the_middle_of_the_last_silence_of_the_window`, `tests/test_splitter.py::test_plan_uses_the_part_of_a_silence_in_the_window`, `tests/test_splitter.py::test_plan_without_silences_cuts_at_the_maximum_with_an_overlap`, `tests/test_splitter.py::test_the_window_of_a_chunk_after_an_overlap_starts_at_its_own_start`, `tests/test_splitter.py::test_plan_chunks_cover_the_audio_and_are_not_longer_than_the_maximum`, `tests/test_splitter.py::test_plan_with_silence_at_the_ends_and_with_only_silence`, `tests/test_splitter.py::test_plan_of_three_hours_with_no_silence` |
| DESIGN 6.1.4: Preprocessing | `tests/test_preprocess.py`, `tests/test_service.py::test_the_workers_get_only_the_speech_parts_and_the_times_map_back`, `tests/test_service.py::test_a_chunk_with_no_speech_gets_an_empty_result_and_no_worker_runs_it`, `tests/test_service.py::test_a_request_with_no_speech_completes_without_a_slot`, `tests/test_service.py::test_without_audio_preprocessing_the_workers_get_the_full_chunk`, `tests/test_service.py::test_a_combined_request_maps_both_results_before_the_merge`, `tests/test_service.py::test_the_detector_of_the_preprocessing_runs_in_a_thread` |
| DESIGN 6.1.4: Repetition check | `tests/test_chunk_results.py::test_a_phrase_over_repeat_max_keeps_only_its_first_occurrence`, `tests/test_chunk_results.py::test_a_phrase_with_repeat_max_occurrences_is_no_repetition`, `tests/test_chunk_results.py::test_overlapping_occurrences_count_once`, `tests/test_chunk_results.py::test_the_check_uses_normalized_words_and_skips_punctuation`, `tests/test_chunk_results.py::test_two_repeated_phrases_are_both_removed`, `tests/test_chunk_results.py::test_without_word_times_the_check_uses_the_texts_of_the_segments`, `tests/test_chunk_results.py::test_remove_tokens_removes_an_empty_segment_and_keeps_the_others`, `tests/test_chunk_results.py::test_a_rule_needs_at_least_one_word_and_one_occurrence`, `tests/test_service.py::test_the_repetition_check_runs_only_for_a_model_without_no_hallucination` |
| DESIGN 6.1.4: Combined configuration | `tests/test_chunk_results.py::test_guard_gaps_include_the_start_and_the_end_of_the_chunk`, `tests/test_chunk_results.py::test_combine_removes_the_primary_words_in_the_gaps_of_the_guard`, `tests/test_chunk_results.py::test_combine_replaces_a_primary_with_a_repetition_by_the_guard`, `tests/test_chunk_results.py::test_combine_without_word_times_keeps_the_primary`, `tests/test_service.py::test_a_combined_request_merges_the_primary_and_the_guard_of_each_chunk` |
| DESIGN 6.1.4: Merge | `tests/test_merger.py::test_normalize_word_removes_case_and_punctuation`, `tests/test_merger.py::test_after_a_silence_cut_the_texts_join_and_the_times_shift`, `tests/test_merger.py::test_after_an_overlap_cut_the_texts_join_at_the_first_match`, `tests/test_merger.py::test_a_match_after_the_end_of_the_overlap_is_not_used`, `tests/test_merger.py::test_without_a_match_the_join_is_at_the_start_of_the_overlap`, `tests/test_merger.py::test_without_word_times_of_the_second_chunk_the_join_is_at_the_start_of_the_overlap`, `tests/test_merger.py::test_without_word_times_of_the_first_chunk_both_texts_stay_with_a_warning` |
| DESIGN 6.1.4: Language | `tests/test_merger.py::test_each_segment_has_the_language_of_its_chunk_and_the_result_the_language_with_most_audio`, `tests/test_merger.py::test_the_language_count_leaves_out_the_overlaps` |
| DESIGN 6.1.5 | STP-OI-01 |
| DESIGN 6.1.6 | `tests/test_download.py`, `tests/test_server.py` |
| DESIGN 6.2.1 | STP-OI-01 |
| DESIGN 6.2.2 | `tests/test_shared.py::test_capability_names_follow_the_design_order`, `tests/test_whisper.py::test_convert_result_strips_the_texts_and_clamps_the_times`, `tests/test_whisper.py::test_convert_result_without_times_has_one_segment_and_no_words`, `tests/test_whisper.py::test_convert_result_of_no_text_is_empty`, `tests/test_whisper.py::test_pipeline_options_have_cache_dir_only_with_a_cache_folder`, `tests/test_whisper.py::test_transcribe_calls_generate_with_the_samples`, `tests/test_whisper.py::test_the_provider_runs_only_on_the_gpu_with_no_chunk_limit`, `tests/test_whisper.py::test_the_default_configuration_has_the_whisper_provider`, `tests/test_whisper.py::test_the_main_process_modules_do_not_import_openvino`, `tests/test_whisper.py::test_languages_come_from_the_generation_config_of_the_model`, `tests/test_whisper.py::test_languages_fall_back_to_the_whisper_list`, `tests/test_parakeet.py::test_words_join_the_tokens_and_end_after_the_duration`, `tests/test_parakeet.py::test_words_are_limited_to_the_chunk_and_drop_empty_text`, `tests/test_parakeet.py::test_words_drop_the_special_tokens`, `tests/test_parakeet.py::test_segments_end_after_a_sentence_end_and_at_the_end_of_the_chunk`, `tests/test_parakeet.py::test_result_has_the_segment_texts_and_the_request_language`, `tests/test_parakeet.py::test_transcribe_pads_the_features_and_ignores_the_prompt`, `tests/test_parakeet.py::test_a_chunk_longer_than_the_window_fails`, `tests/test_parakeet.py::test_compile_config_has_cache_dir_only_with_a_cache_folder`, `tests/test_parakeet.py::test_capabilities_and_languages_need_no_model`, `tests/test_parakeet.py::test_the_provider_runs_on_each_backend_with_the_parakeet_window_as_chunk_limit`, `tests/test_parakeet.py::test_the_default_configuration_has_the_parakeet_provider`, `tests/test_parakeet.py::test_the_parakeet_module_does_not_import_openvino` |
| DESIGN 6.2.3 | `tests/test_process_pool.py::test_run_keeps_the_event_loop_free`, `tests/test_process_pool.py::test_two_workers_for_one_configuration_are_rejected`, `tests/test_process_pool.py::test_worker_specs_have_one_worker_for_each_worker_configuration`, `tests/test_worker_pool_contract.py::test_ids_and_capabilities`, `tests/test_worker_pool_contract.py::test_languages` |
| DESIGN 6.2.3: Start | `tests/test_process_pool.py::test_start_waits_until_each_worker_is_ready`, `tests/test_process_pool.py::test_failed_load_at_start_raises_and_stops_each_worker`, `tests/test_process_pool.py::test_a_restart_keeps_the_openvino_cache_off` |
| DESIGN 6.2.3: Run | `tests/test_process_pool.py::test_run_returns_the_chunk_result`, `tests/test_process_pool.py::test_a_failed_chunk_runs_again_on_a_new_worker`, `tests/test_process_pool.py::test_a_second_failure_raises_chunk_failed`, `tests/test_process_pool.py::test_a_failed_load_at_a_restart_fails_the_chunk_and_the_next_chunk_tries_again`, `tests/test_worker_pool_contract.py::test_run_returns_a_result_in_arrival_order` |
| DESIGN 6.2.3: Cancellation | `tests/test_process_pool.py::test_a_cancelled_call_lets_the_chunk_finish`, `tests/test_process_pool.py::test_a_cancelled_call_does_not_run_again`, `tests/test_process_pool.py::test_a_cancelled_restart_still_replaces_the_worker` |
| DESIGN 6.2.3: Restart and stop | `tests/test_process_pool.py::test_restart_starts_a_new_worker`, `tests/test_process_pool.py::test_restart_with_a_failed_load_raises`, `tests/test_process_pool.py::test_stop_ends_a_running_chunk`, `tests/test_process_pool.py::test_stop_fails_a_running_call_and_a_waiting_call`, `tests/test_process_pool.py::test_stop_during_a_load_raises_pool_stopped`, `tests/test_worker_pool_contract.py::test_restart_then_run_and_run_after_stop` |
| DESIGN 6.2.3: Errors | `tests/test_process_pool.py::test_run_rejects_an_unknown_configuration_and_bad_audio`, `tests/test_worker_pool_contract.py::test_run_rejects_an_unknown_configuration_and_bad_audio`, `tests/test_shared.py::test_check_audio_accepts_only_float32_mono_with_samples`, `tests/test_shared.py::test_chunk_failed_error_has_its_fields` |
| DESIGN 6.2.4 | `tests/test_shared.py::test_messages_survive_pickle`, `tests/test_shared.py::test_a_message_of_the_wrong_direction_raises_message_error`, `tests/test_shared.py::test_describe_error_names_the_type`, `tests/test_worker_process.py` |
| DESIGN 6.2.5: Decoder | `tests/test_decoder.py` |
| DESIGN 6.2.5: Splitter | `tests/test_splitter.py` |
| DESIGN 6.2.5: Voice activity detector | `tests/test_vad.py` |
| DESIGN 6.2.5: Merger | `tests/test_merger.py` |
| DESIGN 6.2.6: Transcription service | `tests/test_service.py::test_selection_errors_raise_at_once_and_add_no_request`, `tests/test_service.py::test_request_list_limits`, `tests/test_service.py::test_close_cancels_each_request_and_rejects_a_later_submit`, `tests/test_service.py::test_a_configuration_without_a_worker_is_rejected` |
| DESIGN 6.2.6: Request handle | `tests/test_service.py::test_progress_state_language_and_result`, `tests/test_service.py::test_cancel_of_a_request_with_a_running_chunk`, `tests/test_service.py::test_cancel_during_the_decode_and_during_the_split`, `tests/test_service.py::test_the_audio_is_closed_after_a_decode_or_split_failure`, STP-OI-02 |
| DESIGN 6.2.6: Errors | `tests/test_api_forms.py::test_error_body_and_service_error`, `tests/test_selection.py::test_selection_errors_have_the_codes_of_the_design` |
| DESIGN 6.2.6: Selection | `tests/test_selection.py` |
| DESIGN 6.2.6: Request list | `tests/test_service.py::test_request_list_limits`, `tests/test_service.py::test_the_request_list_rejects_limits_that_are_not_valid`, `tests/test_service.py::test_the_memory_of_the_request_list_has_a_limit_with_a_reserve_for_priority`, `tests/test_service.py::test_an_upload_over_the_free_memory_of_its_class_is_not_accepted`, `tests/test_service.py::test_a_decode_that_ends_after_another_decode_checks_the_limit_again` |
| DESIGN 6.2.6: Chunk scheduler | `tests/test_service.py::test_a_request_runs_each_chunk_on_its_worker_in_the_order_of_the_audio`, `tests/test_service.py::test_a_combined_chunk_runs_on_both_slots_and_starts_only_when_both_are_free`, `tests/test_service.py::test_priority_request_excludes_other_requests_also_during_its_decode`, `tests/test_service.py::test_priority_requests_run_in_arrival_order_one_chunk_at_a_time_and_lock_each_slot`, `tests/test_service.py::test_a_running_chunk_of_a_priority_request_locks_each_slot_also_after_its_end`, `tests/test_service.py::test_grace_starts_at_the_end_of_the_last_chunk_and_blocks_only_the_gpu`, `tests/test_service.py::test_a_priority_request_with_no_chunk_that_ran_starts_no_grace`, `tests/test_service.py::test_a_priority_request_that_ends_after_a_chunk_ran_starts_the_grace`, `tests/test_service.py::test_normal_requests_run_by_readiness_and_keep_the_gpu`, `tests/test_service.py::test_a_normal_request_keeps_the_npu_and_runs_beside_a_normal_request_on_the_gpu`, `tests/test_service.py::test_the_grace_keeps_a_combined_normal_request_from_both_slots` |
| DESIGN 6.2.6: Chunks | `tests/test_service.py::test_a_failed_chunk_fails_the_request_and_other_requests_continue`, `tests/test_service.py::test_load_failed_fails_the_waiting_requests_of_that_worker`, `tests/test_service.py::test_a_prompt_without_the_capability_gives_a_warning`, `tests/test_service.py::test_a_prompt_with_a_guard_without_the_capability_gives_no_warning`, `tests/test_service.py::test_a_combined_request_merges_the_primary_and_the_guard_of_each_chunk`, `tests/test_service.py::test_the_repetition_check_runs_only_for_a_model_without_no_hallucination`, `tests/test_service.py::test_a_failed_guard_chunk_fails_the_combined_request_when_both_chunks_end` |
| DESIGN 8.2 | `tests/test_config.py`, `tests/test_download.py::test_cli_uses_the_config_file_of_the_config_folder`, `tests/test_whisper.py::test_the_default_configuration_has_the_whisper_provider`, `tests/test_parakeet.py::test_the_default_configuration_has_the_parakeet_provider` |
| DESIGN 9.1 | `tests/test_worker_process.py::test_prepare_caches_keeps_a_set_neo_cache_dir`, `tests/test_worker_process.py::test_prepare_caches_with_the_openvino_cache_off_sets_only_neo_cache_dir` |
| DESIGN 9.1: Temporary audio folder | `tests/test_decoder.py::test_audio_dir_comes_from_the_environment` |
| DESIGN 9.1: Models folder | `tests/test_download.py::test_download_writes_into_model_folder_and_marks_the_revision`, `tests/test_download.py::test_download_skips_a_present_model`, `tests/test_download.py::test_download_repeats_after_a_revision_change`, `tests/test_download.py::test_failed_download_raises_and_leaves_no_marker`, `tests/test_download.py::test_models_dir_comes_from_the_environment` |

## 2. Target tests

- **Framework:** pytest
- **Command:** `run.sh test -m target`
- **Marks:** `target`. Each target test has this mark. A test with only this mark needs the Intel GPU and the NPU of the target host and the downloaded models in the models folder. A test that has also `target_ffmpeg` needs only ffmpeg on the `PATH`. A test that has also `target_vad_model` needs only the downloaded model `silero-vad` in the models folder. `pytest.ini` defines the marks. An unknown mark is an error.
- **Needs:** the target host. A target test fails if its model is not in the models folder.

| Item | Tests |
| --- | --- |
| DESIGN 6.2.2 | `tests/test_whisper_target.py`, `tests/test_parakeet_target.py`, `tests/test_openvino_cache_target.py` |
| DESIGN 6.2.5: Decoder | `tests/test_decoder_ffmpeg_target.py` |
| DESIGN 6.2.5: Splitter | `tests/test_vad_target.py::test_the_splitter_cuts_quiet_audio_at_the_middle_of_the_window` |
| DESIGN 6.2.5: Voice activity detector | `tests/test_vad_target.py` |
| DESIGN 9.1 | `tests/test_openvino_cache_target.py` |

## 3. Manual tests

- **Framework:** manual
- **Needs:** the target host and its deployment project

### M-01 — Deployment and smoke test on the target host

Preconditions:

- The deployment project of the target host has the folder `gustav_audio_service`, with `IMAGE_VERSION` of a release in `config/service.env`. The service user exists.
- The target host has a GPU and an NPU of Intel, the group `render` and Docker. The steps send each request from the test folder of the host with a `curl` container in the network `gustav`: `docker run --rm --network gustav -v "$PWD":/data -w /data curlimages/curl http://gustav_audio_service:38445/...`.
- The test folder holds `jfk.flac`, the 11 s sample of the Whisper repository (`tests/jfk.flac` of `openai/whisper`).

1. Run `deploy.sh` of the folder `gustav_audio_service` of the deployment project. Expected: the deploy bundle of the release passes the check of `SHA256SUMS`, Docker pulls the image, and the container `gustav_audio_service` starts.
2. Wait until `127.0.0.1:38445` in the container accepts connections. Read `docker logs gustav_audio_service`. Expected: each model is `present` or downloaded, then the line `listening on 0.0.0.0:38445`. No error.
3. In the test folder, run the ffmpeg of the image: `docker run --rm -v "$PWD":/data -w /data --entrypoint ffmpeg <image> ...`. Make `jfk16.wav` (16 kHz, mono, 16-bit) and `long.mp3` (the sample five times, each with 1.5 s of silence). Expected: both files exist.
4. `GET /v1/models`. Expected: `200`, with the entries of the four worker configurations, then `whisper-turbo-parakeet-combo`, then the aliases `whisper`, `parakeet` and `default`. Each worker has `engine`, `model_name`, `backend`, `traits`, `max_chunk_s` and `capabilities`. `whisper-turbo-parakeet-combo` has the primary `whisper-turbo-gpu`, the guard `parakeet-npu` and `max_chunk_s` 30. Each alias has `alias_of`.
5. `POST /v1/audio/transcriptions` with `jfk16.wav`, `model=default`, `response_format=verbose_json`. Expected: `200`, `language` `en`, `model` `["whisper-turbo-gpu"]`, the text of the sample, in less than 3 s.
6. `POST /v1/audio/transcriptions` with `jfk.flac`, `model=whisper`, `language=en`, `prompt=Americans`. Expected: `200`, a body with only `text`, the text of the sample.
7. `POST /v1/audio/jobs` with `long.mp3`, `model=parakeet-npu`, `priority=false`, `response_format=verbose_json`. Read `GET /v1/audio/jobs/{id}` each second. Expected: `202` with `status` `queued` and `chunks_total` `null`. Then `done` with 3 chunks, `model` `["parakeet-npu"]`, `duration` about 62.5, no warning, and the text five times.
8. `DELETE /v1/audio/jobs/{id}`, then `GET /v1/audio/jobs/{id}`. Expected: `200`, then `404`.
9. `POST /v1/audio/transcriptions` with `jfk16.wav`, `model=whisper-turbo-parakeet-combo`, `response_format=verbose_json`. Expected: `200`, `model` `["whisper-turbo-gpu", "parakeet-npu"]`, the text of the sample.
10. Send these requests with `jfk16.wav`: `model=nope`; `model=auto`; `model=whisper-turbo-gpu` with `priority=yes`; `model=whisper-turbo-gpu` with `audio_preprocessing=no`; `model=whisper-turbo-gpu` with `language=xx`; `model=parakeet` with `language=ja`. Send a text file as `file` with `model=default`. `GET` an unknown job ID. Expected: `404` two times; `400` `invalid_value` with the param `priority`; `400` `invalid_value` with the param `audio_preprocessing`; `400` `invalid_value` with the param `language` two times; `400` `decode_failed`; `404`.
11. After PRIORITY_GRACE (60 s) with no priority request, `POST /v1/audio/transcriptions` with `long.mp3` and `model=whisper-large-v3-gpu`. Expected: `200`, the text five times, in much less time than the audio length.

| Item | Tests |
| --- | --- |
| DESIGN 6.1.1 | M-01 |
| DESIGN 6.1.6 | M-01 |
| DESIGN 9.1 | M-01 |

## Open issues

- **STP-OI-01** — No test: the speakers of DESIGN 6.1.5 and DESIGN 6.2.1 ([#37](https://github.com/npstash/gustav_audio_service/issues/37)).
- **STP-OI-02** — No test: a cancellation of the event loop during a split closes the decoded audio of that request, DESIGN 6.2.6 ([#6](https://github.com/npstash/gustav_audio_service/issues/6)).
