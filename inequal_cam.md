APIServer pid=182246) INFO 12-30 11:40:58 [launcher.py:42] Route: /pooling, Methods: POST
(APIServer pid=182246) INFO 12-30 11:40:58 [launcher.py:42] Route: /classify, Methods: POST
(APIServer pid=182246) INFO 12-30 11:40:58 [launcher.py:42] Route: /score, Methods: POST
(APIServer pid=182246) INFO 12-30 11:40:58 [launcher.py:42] Route: /v1/score, Methods: POST
(APIServer pid=182246) INFO 12-30 11:40:58 [launcher.py:42] Route: /v1/audio/transcriptions, Methods: POST
(APIServer pid=182246) INFO 12-30 11:40:58 [launcher.py:42] Route: /v1/audio/translations, Methods: POST
(APIServer pid=182246) INFO 12-30 11:40:58 [launcher.py:42] Route: /rerank, Methods: POST
(APIServer pid=182246) INFO 12-30 11:40:58 [launcher.py:42] Route: /v1/rerank, Methods: POST
(APIServer pid=182246) INFO 12-30 11:40:58 [launcher.py:42] Route: /v2/rerank, Methods: POST
(APIServer pid=182246) INFO 12-30 11:40:58 [launcher.py:42] Route: /scale_elastic_ep, Methods: POST
(APIServer pid=182246) INFO 12-30 11:40:58 [launcher.py:42] Route: /is_scaling_elastic_ep, Methods: POST
(APIServer pid=182246) INFO 12-30 11:40:58 [launcher.py:42] Route: /invocations, Methods: POST
(APIServer pid=182246) INFO 12-30 11:40:58 [launcher.py:42] Route: /metrics, Methods: GET
(APIServer pid=182246) INFO:     Started server process [182246]
(APIServer pid=182246) INFO:     Waiting for application startup.
(APIServer pid=182246) INFO:     Application startup complete.
(APIServer pid=182246) `rope_scaling`'s factor field must be a float >= 1, got 40
(APIServer pid=182246) `rope_scaling`'s beta_fast field must be a float, got 32
(APIServer pid=182246) `rope_scaling`'s beta_slow field must be a float, got 1
(APIServer pid=182246) INFO 12-30 11:41:01 [chat_utils.py:560] Detected the chat template content format to be 'string'. You can set `--chat-template-content-format` to override this.
(EngineCore_DP0 pid=182385) INFO 12-30 11:41:01 [model_runner_v1.py:1270] enable_dbo= False
(EngineCore_DP1 pid=182386) INFO 12-30 11:41:01 [dp_utils.py:78] jcz _post_process_dp_padding tensor:tensor([[6, 6],
(EngineCore_DP1 pid=182386) INFO 12-30 11:41:01 [dp_utils.py:78]         [6, 6],
(EngineCore_DP1 pid=182386) INFO 12-30 11:41:01 [dp_utils.py:78]         [1, 1],
(EngineCore_DP1 pid=182386) INFO 12-30 11:41:01 [dp_utils.py:78]         [1, 1]], device='npu:0', dtype=torch.int32) should_dp_pad:True
(EngineCore_DP0 pid=182385) INFO 12-30 11:41:01 [dp_utils.py:78] jcz _post_process_dp_padding tensor:tensor([[6, 6],
(EngineCore_DP0 pid=182385) INFO 12-30 11:41:01 [dp_utils.py:78]         [6, 6],
(EngineCore_DP0 pid=182385) INFO 12-30 11:41:01 [dp_utils.py:78]         [1, 1],
(EngineCore_DP0 pid=182385) INFO 12-30 11:41:01 [dp_utils.py:78]         [1, 1]], device='npu:0', dtype=torch.int32) should_dp_pad:True
(EngineCore_DP1 pid=182386) INFO 12-30 11:41:01 [dp_utils.py:150] jcz _synchronize_dp_ranks should_ubatch:True num_tokens_after_padding:tensor([6, 6], dtype=torch.int32)
(EngineCore_DP0 pid=182385) INFO 12-30 11:41:01 [dp_utils.py:150] jcz _synchronize_dp_ranks should_ubatch:True num_tokens_after_padding:tensor([6, 6], dtype=torch.int32)
(EngineCore_DP1 pid=182386) INFO 12-30 11:41:01 [model_runner_v1.py:2525] dummy_run, ubatch_slices: [UBatchSlice(request_slice=slice(0, 3, None), token_slice=slice(0, 3, None)), UBatchSlice(request_slice=slice(3, 6, None), token_slice=slice(3, 6, None))]
(EngineCore_DP1 pid=182386) INFO 12-30 11:41:01 [model_runner_v1.py:2425] afd_tokens_start_loc: [0, 3] afd_reqs_start_loc: [0, 3] ubatch_slices: [UBatchSlice(request_slice=slice(0, 3, None), token_slice=slice(0, 3, None)), UBatchSlice(request_slice=slice(3, 6, None), token_slice=slice(3, 6, None))]
(EngineCore_DP1 pid=182386) INFO 12-30 11:41:01 [deepseek_v2.py:985] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0, 3], afd_reqs_start_loc=[0, 3], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMAFDConnector.CAMAFDConnector object at 0xfffcd0f81f10>, afd_tokens_lens=[3, 3], num_of_stages=2) hidden_states:torch.Size([3, 2048])
(EngineCore_DP1 pid=182386) INFO 12-30 11:41:01 [deepseek_v2.py:986] jcz deepseekv2 layer_idx:1 start_loc:[0, 3] start_idx:0 end_idx:3 stage_idx:0
(EngineCore_DP0 pid=182385) ubatch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 3, None)), UBatchSlice(request_slice=slice(3, 6, None), token_slice=slice(3, 6, None))]
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [dump_input.py:69] Dumping input data for V1 LLM engine (v0.11.0rc3) with config: model='/home/t00791201/DeepSeek-V2-Lite', speculative_config=None, tokenizer='/home/t00791201/DeepSeek-V2-Lite', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.bfloat16, max_seq_len=4096, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=2, disable_custom_all_reduce=True, quantization=None, enforce_eager=True, kv_cache_dtype=auto, device_config=npu, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_fallback=False, disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser=''), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None), seed=0, served_model_name=/home/t00791201/DeepSeek-V2-Lite, enable_prefix_caching=True, chunked_prefill_enabled=True, pooler_config=None, compilation_config={"level":0,"debug_dump_path":"","cache_dir":"","backend":"","custom_ops":["all"],"splitting_ops":null,"use_inductor":true,"compile_sizes":[],"inductor_compile_config":{"enable_auto_functionalized_v2":false},"inductor_passes":{},"cudagraph_mode":0,"use_cudagraph":true,"cudagraph_num_of_warmups":1,"cudagraph_capture_sizes":[],"cudagraph_copy_inputs":false,"full_cuda_graph":false,"use_inductor_graph_partition":false,"pass_config":{},"max_capture_size":0,"local_cache_dir":null}, 
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [dump_input.py:76] Dumping scheduler output for model execution: SchedulerOutput(scheduled_new_reqs=[NewRequestData(req_id=chatcmpl-d47dbd8008ce4eedbb6da42ae2c49dd2,prompt_token_ids_len=12,mm_features=[],sampling_params=SamplingParams(n=1, presence_penalty=0.0, frequency_penalty=0.0, repetition_penalty=1.0, temperature=0.0, top_p=1.0, top_k=0, min_p=0.0, seed=None, stop=[], stop_token_ids=[], bad_words=[], include_stop_str_in_output=False, ignore_eos=False, max_tokens=30, min_tokens=0, logprobs=None, prompt_logprobs=None, skip_special_tokens=True, spaces_between_special_tokens=True, truncate_prompt_tokens=None, structured_outputs=None, extra_args=None),block_ids=([1],),num_computed_tokens=0,lora_request=None,prompt_embeds_shape=None)], scheduled_cached_reqs=CachedRequestData(req_ids=[], resumed_from_preemption=[], new_token_ids=[], new_block_ids=[], num_computed_tokens=[]), num_scheduled_tokens={chatcmpl-d47dbd8008ce4eedbb6da42ae2c49dd2: 6}, total_num_scheduled_tokens=6, scheduled_spec_decode_tokens={}, scheduled_encoder_inputs={}, num_common_prefix_blocks=[1], finished_req_ids=[], free_encoder_mm_hashes=[], structured_output_request_ids={}, grammar_bitmask=null, kv_connector_metadata=null)
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [dump_input.py:79] Dumping scheduler stats: SchedulerStats(num_running_reqs=1, num_waiting_reqs=0, step_counter=0, current_wave=0, kv_cache_usage=7.609770945893324e-05, prefix_cache_stats=PrefixCacheStats(reset=False, requests=1, queries=12, hits=0), spec_decoding_stats=None, kv_connector_stats=None, num_corrupted_reqs=0)
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716] EngineCore encountered a fatal error.
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716] Traceback (most recent call last):
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 707, in run_engine_core
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]     engine_core.run_busy_loop()
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 1085, in run_busy_loop
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]     executed = self._process_engine_step()
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 777, in _process_engine_step
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]     outputs, model_executed = self.step_fn()
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]                               ^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 289, in step
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]     model_output = self.execute_model_with_error_logging(
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 275, in execute_model_with_error_logging
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]     raise err
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 266, in execute_model_with_error_logging
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]     return model_fn(scheduler_output)
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]            ^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/abstract.py", line 103, in execute_model
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]     output = self.collective_rpc("execute_model",
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]   File "/home/z30071871/t00791201/sources/vllm/vllm/executor/uniproc_executor.py", line 83, in collective_rpc
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]     return [run_method(self.driver_worker, method, args, kwargs)]
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]   File "/home/z30071871/t00791201/sources/vllm/vllm/utils/__init__.py", line 3121, in run_method
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]     return func(*args, **kwargs)
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 339, in execute_model
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]     output = self.model_runner.execute_model(scheduler_output,
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]     return func(*args, **kwargs)
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1994, in execute_model
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]     ) = self._prepare_inputs(scheduler_output)
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1558, in _prepare_inputs
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]     common_attn_metadata_list = split_attn_metadata(
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]                                 ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/attention/utils.py", line 298, in split_attn_metadata
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]     _make_metadata_with_slice(ubatch_slice, common_attn_metadata))
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/attention/utils.py", line 177, in _make_metadata_with_slice
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]     assert start_locs[first_req] <= first_tok < start_locs[first_req + 1], \
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716]            ~~~~~~~~~~^^^^^^^^^^^
(EngineCore_DP0 pid=182385) ERROR 12-30 11:41:01 [core.py:716] IndexError: index 3 is out of bounds for dimension 0 with size 2
(EngineCore_DP0 pid=182385) Process EngineCore_DP0:
(EngineCore_DP1 pid=182386) attn_src_rank: 3 send_attn_output metadata success
(EngineCore_DP1 pid=182386) INFO 12-30 11:41:01 [deepseek_v2.py:985] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0, 3], afd_reqs_start_loc=[0, 3], afd_stage_idx=1, afd_connector=<vllm_ascend.distributed.CAMAFDConnector.CAMAFDConnector object at 0xfffcd0f81f10>, afd_tokens_lens=[3, 3], num_of_stages=2) hidden_states:torch.Size([3, 2048])
(EngineCore_DP1 pid=182386) INFO 12-30 11:41:01 [deepseek_v2.py:986] jcz deepseekv2 layer_idx:1 start_loc:[0, 3] start_idx:3 end_idx:6 stage_idx:1
(EngineCore_DP0 pid=182385) Traceback (most recent call last):
(EngineCore_DP0 pid=182385)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=182385)     self.run()
(EngineCore_DP0 pid=182385)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=182385)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=182385)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 718, in run_engine_core
(EngineCore_DP0 pid=182385)     raise e
(EngineCore_DP0 pid=182385)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 707, in run_engine_core
(EngineCore_DP0 pid=182385)     engine_core.run_busy_loop()
(EngineCore_DP0 pid=182385)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 1085, in run_busy_loop
(EngineCore_DP0 pid=182385)     executed = self._process_engine_step()
(EngineCore_DP0 pid=182385)                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 777, in _process_engine_step
(EngineCore_DP0 pid=182385)     outputs, model_executed = self.step_fn()
(EngineCore_DP0 pid=182385)                               ^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 289, in step
(EngineCore_DP0 pid=182385)     model_output = self.execute_model_with_error_logging(
(EngineCore_DP0 pid=182385)                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 275, in execute_model_with_error_logging
(EngineCore_DP0 pid=182385)     raise err
(EngineCore_DP0 pid=182385)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 266, in execute_model_with_error_logging
(EngineCore_DP0 pid=182385)     return model_fn(scheduler_output)
(EngineCore_DP0 pid=182385)            ^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/abstract.py", line 103, in execute_model
(EngineCore_DP0 pid=182385)     output = self.collective_rpc("execute_model",
(EngineCore_DP0 pid=182385)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385)   File "/home/z30071871/t00791201/sources/vllm/vllm/executor/uniproc_executor.py", line 83, in collective_rpc
(EngineCore_DP0 pid=182385)     return [run_method(self.driver_worker, method, args, kwargs)]
(EngineCore_DP0 pid=182385)             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385)   File "/home/z30071871/t00791201/sources/vllm/vllm/utils/__init__.py", line 3121, in run_method
(EngineCore_DP0 pid=182385)     return func(*args, **kwargs)
(EngineCore_DP0 pid=182385)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 339, in execute_model
(EngineCore_DP0 pid=182385)     output = self.model_runner.execute_model(scheduler_output,
(EngineCore_DP0 pid=182385)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(EngineCore_DP0 pid=182385)     return func(*args, **kwargs)
(EngineCore_DP0 pid=182385)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1994, in execute_model
(EngineCore_DP0 pid=182385)     ) = self._prepare_inputs(scheduler_output)
(EngineCore_DP0 pid=182385)         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1558, in _prepare_inputs
(EngineCore_DP0 pid=182385)     common_attn_metadata_list = split_attn_metadata(
(EngineCore_DP0 pid=182385)                                 ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/attention/utils.py", line 298, in split_attn_metadata
(EngineCore_DP0 pid=182385)     _make_metadata_with_slice(ubatch_slice, common_attn_metadata))
(EngineCore_DP0 pid=182385)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=182385)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/attention/utils.py", line 177, in _make_metadata_with_slice
(EngineCore_DP0 pid=182385)     assert start_locs[first_req] <= first_tok < start_locs[first_req + 1], \
(EngineCore_DP0 pid=182385)            ~~~~~~~~~~^^^^^^^^^^^
(EngineCore_DP0 pid=182385) IndexError: index 3 is out of bounds for dimension 0 with size 2
[ERROR] CAM A2E1 opkernel rank = 2 dynamicQuant 0 magic 0 batchSize 3 topk 8 expertRankSize 2 attentionRankSize 2 sharedExpertNum 0 totalExpertNum 64             loadBalancingRankNum 1 loadBalancingThreshold 0 aivAlgNum 48 ubSize 196352
[ERROR] CAM E2A1 opkernel rank = 2 magic 0 batchSize 3 topk 8 expertRankSize 2 attentionRankSize 2 sharedExpertNum 0 totalExpertNum 64             loadBalancingRankNum 1 loadBalancingThreshold 0 aivAlgNum 48
(APIServer pid=182246) ERROR 12-30 11:41:01 [async_llm.py:480] AsyncLLM output_handler failed.
(APIServer pid=182246) ERROR 12-30 11:41:01 [async_llm.py:480] Traceback (most recent call last):
(APIServer pid=182246) ERROR 12-30 11:41:01 [async_llm.py:480]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/async_llm.py", line 439, in output_handler
(APIServer pid=182246) ERROR 12-30 11:41:01 [async_llm.py:480]     outputs = await engine_core.get_output_async()
(APIServer pid=182246) ERROR 12-30 11:41:01 [async_llm.py:480]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=182246) ERROR 12-30 11:41:01 [async_llm.py:480]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core_client.py", line 846, in get_output_async
(APIServer pid=182246) ERROR 12-30 11:41:01 [async_llm.py:480]     raise self._format_exception(outputs) from None
(APIServer pid=182246) ERROR 12-30 11:41:01 [async_llm.py:480] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.
(APIServer pid=182246) INFO:     127.0.0.1:44274 - "POST /v1/chat/completions HTTP/1.1" 500 Internal Server Error
(APIServer pid=182246) INFO:     Shutting down
(APIServer pid=182246) INFO:     Waiting for application shutdown.
(APIServer pid=182246) INFO:     Application shutdown complete.
(APIServer pid=182246) INFO:     Finished server process [182246]
(EngineCore_DP0 pid=182385) Exception ignored in atexit callback: <function _npu_shutdown at 0xfffdba6cf060>
(EngineCore_DP0 pid=182385) Traceback (most recent call last):
(EngineCore_DP0 pid=182385)   File "/usr/local/lib/python3.11/site-packages/torch_npu/__init__.py", line 281, in _npu_shutdown
(EngineCore_DP0 pid=182385)     torch_npu._C._npu_shutdown(success)
(EngineCore_DP0 pid=182385)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 685, in signal_handler
(EngineCore_DP0 pid=182385)     raise SystemExit()
(EngineCore_DP0 pid=182385) SystemExit: 