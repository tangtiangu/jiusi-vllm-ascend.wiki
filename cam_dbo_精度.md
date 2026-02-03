A侧日志：
(APIServer pid=71582) INFO 02-03 16:12:28 [chat_utils.py:590] Detected the chat template content format to be 'string'. You can set `--chat-template-content-format` to override this.
(APIServer pid=71582) WARNING 02-03 16:12:28 [warnings.py:110] /home/ttg/sources/jiusi-vllm/vllm/entrypoints/openai/serving_engine.py:1013: DeprecationWarning: max_tokens is deprecated in favor of the max_completion_tokens field
(APIServer pid=71582) WARNING 02-03 16:12:28 [warnings.py:110] /home/ttg/sources/jiusi-vllm/vllm/entrypoints/utils.py:212: DeprecationWarning: max_tokens is deprecated in favor of the max_completion_tokens field
(EngineCore_DP1 pid=71791) ttg maybe_create_ubatch_slices: all_points: [10, 20], cu_num_tokens: [ 0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20]
(EngineCore_DP1 pid=71791) ttg maybe_create_ubatch_slices ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))], ubatch_slices_padded: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=71790) INFO 02-03 16:12:28 [model_runner_v1.py:730] Running batch with cudagraph_mode: NONE, batch_descriptor: BatchDescriptor(num_tokens=20, num_reqs=None, uniform=False, has_lora=False), should_ubatch: True, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=71791) INFO 02-03 16:12:28 [model_runner_v1.py:2446] dummy_run: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=71790) INFO 02-03 16:12:28 [model_runner_v1.py:743] ttg prepare_input num_reqs: 1, num_reqs_padded: 1
(EngineCore_DP1 pid=71791) INFO 02-03 16:12:28 [model_runner_v1.py:2449] afd_connector.rank in dummy_run is 3
(EngineCore_DP0 pid=71790) ttg maybe_create_ubatch_slices: all_points: [10, 20], cu_num_tokens: [ 0 12]
(EngineCore_DP1 pid=71791) INFO 02-03 16:12:28 [model_runner_v1.py:2451] afd_connector.rank in dummy_run is 3, should_ubatch in dummy_run  is True
(EngineCore_DP0 pid=71790) ttg maybe_create_ubatch_slices ubatch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 2, None), token_slice=slice(10, 20, None))], ubatch_slices_padded: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=71790) INFO 02-03 16:12:28 [model_runner_v1.py:764] ttg prepare_inpute: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 2, None), token_slice=slice(10, 20, None))], pad_attn: False, ubatch_slices_attn: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 2, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=71790) INFO 02-03 16:12:28 [model_runner_v1.py:769] afd_connector.rank in prepare input is 2, should_ubatch: True
(EngineCore_DP1 pid=71791) INFO 02-03 16:12:28 [model_runner_v1.py:2572] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=71791) INFO 02-03 16:12:28 [model_runner_v1.py:2277] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=71790) ubatch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 2, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [dump_input.py:72] Dumping input data for V1 LLM engine (v0.1.dev12326+gee5d005e0) with config: model='/home/t00791201/DeepSeek-V2-Lite', speculative_config=None, tokenizer='/home/t00791201/DeepSeek-V2-Lite', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.bfloat16, max_seq_len=4096, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=2, disable_custom_all_reduce=True, quantization=None, enforce_eager=False, kv_cache_dtype=auto, device_config=npu, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_fallback=False, disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False), seed=0, served_model_name=/home/t00791201/DeepSeek-V2-Lite, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'level': None, 'mode': <CompilationMode.VLLM_COMPILE: 3>, 'debug_dump_path': None, 'cache_dir': '/root/.cache/vllm/torch_compile_cache/43326954e1', 'compile_cache_save_format': 'binary', 'backend': 'vllm_ascend.compilation.compiler_interface.AscendCompiler', 'custom_ops': ['all'], 'splitting_ops': [], 'compile_mm_encoder': False, 'compile_sizes': [], 'compile_ranges_split_points': [20], 'inductor_compile_config': {'enable_auto_functionalized_v2': False}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.FULL_DECODE_ONLY: (2, 0)>, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [20], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': True, 'fuse_act_quant': True, 'fuse_attn_quant': False, 'eliminate_noops': True, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False}, 'max_cudagraph_capture_size': 20, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False}, 'local_cache_dir': '/root/.cache/vllm/torch_compile_cache/43326954e1/rank_0_0/backbone'}, 
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [dump_input.py:79] Dumping scheduler output for model execution: SchedulerOutput(scheduled_new_reqs=[NewRequestData(req_id=chatcmpl-a7745638cc1c6c6b,prompt_token_ids_len=12,mm_features=[],sampling_params=SamplingParams(n=1, presence_penalty=0.0, frequency_penalty=0.0, repetition_penalty=1.0, temperature=0.0, top_p=1.0, top_k=0, min_p=0.0, seed=None, stop=[], stop_token_ids=[], bad_words=[], include_stop_str_in_output=False, ignore_eos=False, max_tokens=20, min_tokens=0, logprobs=None, prompt_logprobs=None, skip_special_tokens=True, spaces_between_special_tokens=True, truncate_prompt_tokens=None, structured_outputs=None, extra_args=None),block_ids=([1],),num_computed_tokens=0,lora_request=None,prompt_embeds_shape=None)], scheduled_cached_reqs=CachedRequestData(req_ids=[], resumed_req_ids=[], new_token_ids=[], all_token_ids={}, new_block_ids=[], num_computed_tokens=[], num_output_tokens=[]), num_scheduled_tokens={chatcmpl-a7745638cc1c6c6b: 12}, total_num_scheduled_tokens=12, scheduled_spec_decode_tokens={}, scheduled_encoder_inputs={}, num_common_prefix_blocks=[1], finished_req_ids=[], free_encoder_mm_hashes=[], preempted_req_ids=[], pending_structured_output_tokens=false, kv_connector_metadata=null, ec_connector_metadata=null)
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [dump_input.py:81] Dumping scheduler stats: SchedulerStats(num_running_reqs=1, num_waiting_reqs=0, step_counter=0, current_wave=0, kv_cache_usage=8.325701440348166e-05, prefix_cache_stats=PrefixCacheStats(reset=False, requests=1, queries=12, hits=0, preempted_requests=0, preempted_queries=0, preempted_hits=0), connector_prefix_cache_stats=None, kv_cache_eviction_events=[], spec_decoding_stats=None, kv_connector_stats=None, waiting_lora_adapters={}, running_lora_adapters={}, cudagraph_stats=None)
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70] EngineCore encountered a fatal error.
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70] Traceback (most recent call last):
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 61, in run_engine_core
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]     engine_core.run_busy_loop()
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1286, in run_busy_loop
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]     executed = self._process_engine_step()
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 940, in _process_engine_step
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]     outputs, model_executed = self.step_fn()
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]                               ^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 355, in step
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]     model_output = future.result()
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]                    ^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 449, in result
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]     return self.__get_result()
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 401, in __get_result
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]     raise self._exception
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 79, in collective_rpc
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]     return func(*args, **kwargs)
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/worker/worker_base.py", line 369, in execute_model
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]     return self.worker.execute_model(scheduler_output, *args, **kwargs)
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 410, in execute_model
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]     output = self.model_runner.execute_model(scheduler_output,
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]     return func(*args, **kwargs)
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1589, in execute_model
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]     ubatch_slices) = (self._prepare_inputs(scheduler_output,
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1150, in _prepare_inputs
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]     common_attn_metadata_list = split_attn_metadata(
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]                                 ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 419, in split_attn_metadata
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]     _make_metadata_with_slice(ubatch_slice, common_attn_metadata, max_num_tokens))
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 314, in _make_metadata_with_slice
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]     assert start_locs[last_req] <= last_tok < start_locs[last_req+1], \
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70]                                               ~~~~~~~~~~^^^^^^^^^^^^
(EngineCore_DP0 pid=71790) ERROR 02-03 16:12:28 [patch_core.py:70] IndexError: index 2 is out of bounds for dimension 0 with size 2
(EngineCore_DP0 pid=71790) Process EngineCore_DP0:
(EngineCore_DP0 pid=71790) Traceback (most recent call last):
(APIServer pid=71582) ERROR 02-03 16:12:28 [async_llm.py:538] AsyncLLM output_handler failed.
(APIServer pid=71582) ERROR 02-03 16:12:28 [async_llm.py:538] Traceback (most recent call last):
(APIServer pid=71582) ERROR 02-03 16:12:28 [async_llm.py:538]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 490, in output_handler
(APIServer pid=71582) ERROR 02-03 16:12:28 [async_llm.py:538]     outputs = await engine_core.get_output_async()
(APIServer pid=71582) ERROR 02-03 16:12:28 [async_llm.py:538]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=71582) ERROR 02-03 16:12:28 [async_llm.py:538]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 895, in get_output_async
(APIServer pid=71582) ERROR 02-03 16:12:28 [async_llm.py:538]     raise self._format_exception(outputs) from None
(APIServer pid=71582) ERROR 02-03 16:12:28 [async_llm.py:538] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.
(EngineCore_DP0 pid=71790)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=71790)     self.run()
(EngineCore_DP0 pid=71790)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=71790)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=71790)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP0 pid=71790)     raise e
(EngineCore_DP0 pid=71790)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 61, in run_engine_core
(EngineCore_DP0 pid=71790)     engine_core.run_busy_loop()
(EngineCore_DP0 pid=71790)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1286, in run_busy_loop
(EngineCore_DP0 pid=71790)     executed = self._process_engine_step()
(EngineCore_DP0 pid=71790)                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 940, in _process_engine_step
(EngineCore_DP0 pid=71790)     outputs, model_executed = self.step_fn()
(EngineCore_DP0 pid=71790)                               ^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 355, in step
(EngineCore_DP0 pid=71790)     model_output = future.result()
(EngineCore_DP0 pid=71790)                    ^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790)   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 449, in result
(EngineCore_DP0 pid=71790)     return self.__get_result()
(EngineCore_DP0 pid=71790)            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790)   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 401, in __get_result
(EngineCore_DP0 pid=71790)     raise self._exception
(EngineCore_DP0 pid=71790)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 79, in collective_rpc
(EngineCore_DP0 pid=71790)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=71790)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=71790)     return func(*args, **kwargs)
(EngineCore_DP0 pid=71790)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/worker/worker_base.py", line 369, in execute_model
(EngineCore_DP0 pid=71790)     return self.worker.execute_model(scheduler_output, *args, **kwargs)
(EngineCore_DP0 pid=71790)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 410, in execute_model
(EngineCore_DP0 pid=71790)     output = self.model_runner.execute_model(scheduler_output,
(EngineCore_DP0 pid=71790)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=71790)     return func(*args, **kwargs)
(EngineCore_DP0 pid=71790)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1589, in execute_model
(EngineCore_DP0 pid=71790)     ubatch_slices) = (self._prepare_inputs(scheduler_output,
(EngineCore_DP0 pid=71790)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1150, in _prepare_inputs
(EngineCore_DP0 pid=71790)     common_attn_metadata_list = split_attn_metadata(
(EngineCore_DP0 pid=71790)                                 ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 419, in split_attn_metadata
(EngineCore_DP0 pid=71790)     _make_metadata_with_slice(ubatch_slice, common_attn_metadata, max_num_tokens))
(EngineCore_DP0 pid=71790)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=71790)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 314, in _make_metadata_with_slice
(EngineCore_DP0 pid=71790)     assert start_locs[last_req] <= last_tok < start_locs[last_req+1], \
(EngineCore_DP0 pid=71790)                                               ~~~~~~~~~~^^^^^^^^^^^^
(EngineCore_DP0 pid=71790) IndexError: index 2 is out of bounds for dimension 0 with size 2
(APIServer pid=71582) INFO:     127.0.0.1:42218 - "POST /v1/chat/completions HTTP/1.1" 500 Internal Server Error
(APIServer pid=71582) INFO:     Shutting down
(APIServer pid=71582) INFO:     Waiting for application shutdown.
(APIServer pid=71582) INFO:     Application shutdown complete.
(APIServer pid=71582) INFO:     Finished server process [71582]
(EngineCore_DP0 pid=71790) Exception ignored in atexit callback: <function _npu_shutdown at 0x7fb9d8f1dda0>
(EngineCore_DP0 pid=71790) Traceback (most recent call last):
(EngineCore_DP0 pid=71790)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch_npu/__init__.py", line 278, in _npu_shutdown
(EngineCore_DP0 pid=71790)     torch_npu._C._npu_shutdown(success)
(EngineCore_DP0 pid=71790)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 34, in signal_handler
(EngineCore_DP0 pid=71790)     raise SystemExit()
(EngineCore_DP0 pid=71790) SystemExit: 
(APIServer pid=71582) sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute
拉起脚本：
ASCEND_RT_VISIBLE_DEVICES=0,1 vllm serve /home/t00791201/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
	--enable-dbo \
	--ubatch-size 2\
	--dbo-prefill-token-threshold 2 \
	--dbo-decode-token-threshold 2 \
    --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"camm2nconnector", "afd_role": "attention", "num_afd_stages":"2","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_attn_graph_cam_dbo.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=2,3 python -m vllm.entrypoints.afd_ffn_server /home/t00791201/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
	--ubatch-size 2\
    --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
    --afd-config '{"afd_connector":"camm2nconnector", "num_afd_stages":"2", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_ffn_graph_cam_dbo.log
