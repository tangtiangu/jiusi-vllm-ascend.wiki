A侧服务日志：
(EngineCore_DP1 pid=120193) INFO 03-12 10:12:08 [model_runner_v1.py:774] Running batch with cudagraph_mode: NONE, batch_descriptor: BatchDescriptor(num_tokens=2, num_reqs=None, uniform=False, has_lora=False), should_ubatch: True, num_tokens_across_dp: tensor([2, 2], dtype=torch.int32)
(EngineCore_DP0 pid=120192) INFO 03-12 10:12:08 [model_runner_v1.py:774] Running batch with cudagraph_mode: NONE, batch_descriptor: BatchDescriptor(num_tokens=2, num_reqs=None, uniform=False, has_lora=False), should_ubatch: True, num_tokens_across_dp: tensor([2, 2], dtype=torch.int32)
(EngineCore_DP1 pid=120193) INFO 03-12 10:12:08 [model_runner_v1.py:803] afd_connector.rank in prepare input is 3, should_ubatch: True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 0, None), token_slice=slice(0, 0, None)), UBatchSlice(request_slice=slice(0, 0, None), token_slice=slice(0, 0, None)), UBatchSlice(request_slice=slice(0, 2, None), token_slice=slice(0, 2, None))]
(EngineCore_DP0 pid=120192) INFO 03-12 10:12:08 [model_runner_v1.py:803] afd_connector.rank in prepare input is 2, should_ubatch: True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 0, None), token_slice=slice(0, 0, None)), UBatchSlice(request_slice=slice(0, 0, None), token_slice=slice(0, 0, None)), UBatchSlice(request_slice=slice(0, 2, None), token_slice=slice(0, 2, None))]
(EngineCore_DP1 pid=120193) ubatch_slices: [UBatchSlice(request_slice=slice(0, 0, None), token_slice=slice(0, 0, None)), UBatchSlice(request_slice=slice(0, 0, None), token_slice=slice(0, 0, None)), UBatchSlice(request_slice=slice(0, 2, None), token_slice=slice(0, 2, None))]
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [dump_input.py:72] Dumping input data for V1 LLM engine (vv0.13.0) with config: model='/home/ttg/DeepSeek-V2-Lite', speculative_config=None, tokenizer='/home/ttg/DeepSeek-V2-Lite', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.bfloat16, max_seq_len=4096, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=2, disable_custom_all_reduce=True, quantization=None, enforce_eager=True, kv_cache_dtype=auto, device_config=npu, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_fallback=False, disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False), seed=0, served_model_name=/home/ttg/DeepSeek-V2-Lite, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'level': None, 'mode': <CompilationMode.NONE: 0>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'vllm_ascend.compilation.compiler_interface.AscendCompiler', 'custom_ops': ['all'], 'splitting_ops': [], 'compile_mm_encoder': False, 'compile_sizes': [], 'compile_ranges_split_points': [20], 'inductor_compile_config': {'enable_auto_functionalized_v2': False}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.NONE: 0>, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': False, 'fuse_act_quant': False, 'fuse_attn_quant': False, 'eliminate_noops': False, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False}, 'max_cudagraph_capture_size': 0, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False}, 'local_cache_dir': None}, 
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [dump_input.py:79] Dumping scheduler output for model execution: SchedulerOutput(scheduled_new_reqs=[], scheduled_cached_reqs=CachedRequestData(req_ids=['cmpl-bench-146bdc4d-97-0', 'cmpl-bench-146bdc4d-99-0'], resumed_req_ids=[], new_token_ids=[], all_token_ids={}, new_block_ids=[null, null], num_computed_tokens=[38, 37], num_output_tokens=[19, 18]), num_scheduled_tokens={cmpl-bench-146bdc4d-97-0: 1, cmpl-bench-146bdc4d-99-0: 1}, total_num_scheduled_tokens=2, scheduled_spec_decode_tokens={}, scheduled_encoder_inputs={}, num_common_prefix_blocks=[0], finished_req_ids=['cmpl-bench-146bdc4d-95-0'], free_encoder_mm_hashes=[], preempted_req_ids=[], pending_structured_output_tokens=false, kv_connector_metadata=null, ec_connector_metadata=null)
(EngineCore_DP0 pid=120192) ubatch_slices: [UBatchSlice(request_slice=slice(0, 0, None), token_slice=slice(0, 0, None)), UBatchSlice(request_slice=slice(0, 0, None), token_slice=slice(0, 0, None)), UBatchSlice(request_slice=slice(0, 2, None), token_slice=slice(0, 2, None))]
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [dump_input.py:72] Dumping input data for V1 LLM engine (vv0.13.0) with config: model='/home/ttg/DeepSeek-V2-Lite', speculative_config=None, tokenizer='/home/ttg/DeepSeek-V2-Lite', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.bfloat16, max_seq_len=4096, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=2, disable_custom_all_reduce=True, quantization=None, enforce_eager=True, kv_cache_dtype=auto, device_config=npu, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_fallback=False, disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False), seed=0, served_model_name=/home/ttg/DeepSeek-V2-Lite, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'level': None, 'mode': <CompilationMode.NONE: 0>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'vllm_ascend.compilation.compiler_interface.AscendCompiler', 'custom_ops': ['all'], 'splitting_ops': [], 'compile_mm_encoder': False, 'compile_sizes': [], 'compile_ranges_split_points': [20], 'inductor_compile_config': {'enable_auto_functionalized_v2': False}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.NONE: 0>, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': False, 'fuse_act_quant': False, 'fuse_attn_quant': False, 'eliminate_noops': False, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False}, 'max_cudagraph_capture_size': 0, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False}, 'local_cache_dir': None}, 
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [dump_input.py:79] Dumping scheduler output for model execution: SchedulerOutput(scheduled_new_reqs=[], scheduled_cached_reqs=CachedRequestData(req_ids=['cmpl-bench-146bdc4d-96-0', 'cmpl-bench-146bdc4d-98-0'], resumed_req_ids=[], new_token_ids=[], all_token_ids={}, new_block_ids=[null, null], num_computed_tokens=[38, 37], num_output_tokens=[19, 18]), num_scheduled_tokens={cmpl-bench-146bdc4d-98-0: 1, cmpl-bench-146bdc4d-96-0: 1}, total_num_scheduled_tokens=2, scheduled_spec_decode_tokens={}, scheduled_encoder_inputs={}, num_common_prefix_blocks=[0], finished_req_ids=['cmpl-bench-146bdc4d-94-0'], free_encoder_mm_hashes=[], preempted_req_ids=[], pending_structured_output_tokens=false, kv_connector_metadata=null, ec_connector_metadata=null)
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [dump_input.py:81] Dumping scheduler stats: SchedulerStats(num_running_reqs=2, num_waiting_reqs=0, step_counter=0, current_wave=0, kv_cache_usage=0.00018219914366401913, prefix_cache_stats=PrefixCacheStats(reset=False, requests=0, queries=0, hits=0, preempted_requests=0, preempted_queries=0, preempted_hits=0), connector_prefix_cache_stats=None, kv_cache_eviction_events=[], spec_decoding_stats=None, kv_connector_stats=None, waiting_lora_adapters={}, running_lora_adapters={}, cudagraph_stats=None)
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [dump_input.py:81] Dumping scheduler stats: SchedulerStats(num_running_reqs=2, num_waiting_reqs=0, step_counter=0, current_wave=0, kv_cache_usage=0.00018336847895850106, prefix_cache_stats=PrefixCacheStats(reset=False, requests=0, queries=0, hits=0, preempted_requests=0, preempted_queries=0, preempted_hits=0), connector_prefix_cache_stats=None, kv_cache_eviction_events=[], spec_decoding_stats=None, kv_connector_stats=None, waiting_lora_adapters={}, running_lora_adapters={}, cudagraph_stats=None)
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70] EngineCore encountered a fatal error.
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70] Traceback (most recent call last):
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 61, in run_engine_core
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]     engine_core.run_busy_loop()
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1286, in run_busy_loop
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]     executed = self._process_engine_step()
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 940, in _process_engine_step
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]     outputs, model_executed = self.step_fn()
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]                               ^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 355, in step
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]     model_output = future.result()
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]                    ^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 449, in result
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]     return self.__get_result()
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 401, in __get_result
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]     raise self._exception
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 79, in collective_rpc
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]     return func(*args, **kwargs)
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/worker_base.py", line 369, in execute_model
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]     return self.worker.execute_model(scheduler_output, *args, **kwargs)
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 410, in execute_model
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]     output = self.model_runner.execute_model(scheduler_output,
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]     return func(*args, **kwargs)
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1624, in execute_model
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]     ubatch_slices) = (self._prepare_inputs(scheduler_output,
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1183, in _prepare_inputs
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]     common_attn_metadata_list = split_attn_metadata(
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]                                 ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 417, in split_attn_metadata
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]     _make_metadata_with_slice(ubatch_slice, common_attn_metadata, max_num_tokens))
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 298, in _make_metadata_with_slice
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]     assert not ubatch_slice.is_empty(), (
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193) ERROR 03-12 10:12:08 [patch_core.py:70] AssertionError: Ubatch slice UBatchSlice(request_slice=slice(0, 0, None), token_slice=slice(0, 0, None)) is empty
(EngineCore_DP1 pid=120193) Process EngineCore_DP1:
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70] EngineCore encountered a fatal error.
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70] Traceback (most recent call last):
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 61, in run_engine_core
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]     engine_core.run_busy_loop()
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1286, in run_busy_loop
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]     executed = self._process_engine_step()
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 940, in _process_engine_step
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]     outputs, model_executed = self.step_fn()
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]                               ^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 355, in step
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]     model_output = future.result()
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]                    ^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 449, in result
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]     return self.__get_result()
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 401, in __get_result
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]     raise self._exception
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 79, in collective_rpc
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]     return func(*args, **kwargs)
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/worker_base.py", line 369, in execute_model
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]     return self.worker.execute_model(scheduler_output, *args, **kwargs)
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 410, in execute_model
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]     output = self.model_runner.execute_model(scheduler_output,
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]     return func(*args, **kwargs)
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1624, in execute_model
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]     ubatch_slices) = (self._prepare_inputs(scheduler_output,
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1183, in _prepare_inputs
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]     common_attn_metadata_list = split_attn_metadata(
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]                                 ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 417, in split_attn_metadata
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]     _make_metadata_with_slice(ubatch_slice, common_attn_metadata, max_num_tokens))
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 298, in _make_metadata_with_slice
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]     assert not ubatch_slice.is_empty(), (
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192) ERROR 03-12 10:12:08 [patch_core.py:70] AssertionError: Ubatch slice UBatchSlice(request_slice=slice(0, 0, None), token_slice=slice(0, 0, None)) is empty
(APIServer pid=119919) ERROR 03-12 10:12:08 [async_llm.py:538] AsyncLLM output_handler failed.
(APIServer pid=119919) ERROR 03-12 10:12:08 [async_llm.py:538] Traceback (most recent call last):
(APIServer pid=119919) ERROR 03-12 10:12:08 [async_llm.py:538]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 490, in output_handler
(APIServer pid=119919) ERROR 03-12 10:12:08 [async_llm.py:538]     outputs = await engine_core.get_output_async()
(APIServer pid=119919) ERROR 03-12 10:12:08 [async_llm.py:538]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=119919) ERROR 03-12 10:12:08 [async_llm.py:538]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 895, in get_output_async
(APIServer pid=119919) ERROR 03-12 10:12:08 [async_llm.py:538]     raise self._format_exception(outputs) from None
(APIServer pid=119919) ERROR 03-12 10:12:08 [async_llm.py:538] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.
(EngineCore_DP1 pid=120193) Traceback (most recent call last):
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513] Error in completion stream generator.
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513] Traceback (most recent call last):
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for item in iterators[0]:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 436, in generate
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]                             ^^^^^^^^^^^^^
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/output_processor.py", line 70, in get
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     raise output
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 490, in output_handler
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     outputs = await engine_core.get_output_async()
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 895, in get_output_async
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     raise self._format_exception(outputs) from None
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.
(EngineCore_DP0 pid=120192) Process EngineCore_DP0:
(EngineCore_DP1 pid=120193)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP1 pid=120193)     self.run()
(EngineCore_DP1 pid=120193)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP1 pid=120193)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=120193)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP1 pid=120193)     raise e
(EngineCore_DP1 pid=120193)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 61, in run_engine_core
(EngineCore_DP1 pid=120193)     engine_core.run_busy_loop()
(EngineCore_DP1 pid=120193)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1286, in run_busy_loop
(EngineCore_DP1 pid=120193)     executed = self._process_engine_step()
(EngineCore_DP1 pid=120193)                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 940, in _process_engine_step
(EngineCore_DP1 pid=120193)     outputs, model_executed = self.step_fn()
(EngineCore_DP1 pid=120193)                               ^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 355, in step
(EngineCore_DP1 pid=120193)     model_output = future.result()
(EngineCore_DP1 pid=120193)                    ^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193)   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 449, in result
(EngineCore_DP1 pid=120193)     return self.__get_result()
(EngineCore_DP1 pid=120193)            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193)   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 401, in __get_result
(EngineCore_DP1 pid=120193)     raise self._exception
(EngineCore_DP1 pid=120193)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 79, in collective_rpc
(EngineCore_DP1 pid=120193)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP1 pid=120193)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP1 pid=120193)     return func(*args, **kwargs)
(EngineCore_DP1 pid=120193)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/worker_base.py", line 369, in execute_model
(EngineCore_DP1 pid=120193)     return self.worker.execute_model(scheduler_output, *args, **kwargs)
(EngineCore_DP1 pid=120193)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 410, in execute_model
(EngineCore_DP1 pid=120193)     output = self.model_runner.execute_model(scheduler_output,
(EngineCore_DP1 pid=120193)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=120193)     return func(*args, **kwargs)
(EngineCore_DP1 pid=120193)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1624, in execute_model
(EngineCore_DP1 pid=120193)     ubatch_slices) = (self._prepare_inputs(scheduler_output,
(EngineCore_DP1 pid=120193)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1183, in _prepare_inputs
(EngineCore_DP1 pid=120193)     common_attn_metadata_list = split_attn_metadata(
(EngineCore_DP1 pid=120193)                                 ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 417, in split_attn_metadata
(EngineCore_DP1 pid=120193)     _make_metadata_with_slice(ubatch_slice, common_attn_metadata, max_num_tokens))
(EngineCore_DP1 pid=120193)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 298, in _make_metadata_with_slice
(EngineCore_DP1 pid=120193)     assert not ubatch_slice.is_empty(), (
(EngineCore_DP1 pid=120193)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=120193) AssertionError: Ubatch slice UBatchSlice(request_slice=slice(0, 0, None), token_slice=slice(0, 0, None)) is empty
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513] Error in completion stream generator.
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513] Traceback (most recent call last):
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for item in iterators[0]:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 436, in generate
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]                             ^^^^^^^^^^^^^
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/output_processor.py", line 70, in get
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     raise output
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for item in iterators[0]:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 436, in generate
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]                             ^^^^^^^^^^^^^
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/output_processor.py", line 70, in get
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     raise output
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 490, in output_handler
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     outputs = await engine_core.get_output_async()
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 895, in get_output_async
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     raise self._format_exception(outputs) from None
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.
(EngineCore_DP0 pid=120192) Traceback (most recent call last):
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513] Error in completion stream generator.
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513] Traceback (most recent call last):
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for item in iterators[0]:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 436, in generate
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]                             ^^^^^^^^^^^^^
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/output_processor.py", line 70, in get
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     raise output
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for item in iterators[0]:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 436, in generate
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]                             ^^^^^^^^^^^^^
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/output_processor.py", line 70, in get
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     raise output
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for item in iterators[0]:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 436, in generate
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]                             ^^^^^^^^^^^^^
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/output_processor.py", line 70, in get
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     raise output
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 490, in output_handler
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     outputs = await engine_core.get_output_async()
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 895, in get_output_async
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     raise self._format_exception(outputs) from None
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.
(EngineCore_DP0 pid=120192)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=120192)     self.run()
(EngineCore_DP0 pid=120192)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=120192)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=120192)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP0 pid=120192)     raise e
(EngineCore_DP0 pid=120192)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 61, in run_engine_core
(EngineCore_DP0 pid=120192)     engine_core.run_busy_loop()
(EngineCore_DP0 pid=120192)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1286, in run_busy_loop
(EngineCore_DP0 pid=120192)     executed = self._process_engine_step()
(EngineCore_DP0 pid=120192)                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 940, in _process_engine_step
(EngineCore_DP0 pid=120192)     outputs, model_executed = self.step_fn()
(EngineCore_DP0 pid=120192)                               ^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 355, in step
(EngineCore_DP0 pid=120192)     model_output = future.result()
(EngineCore_DP0 pid=120192)                    ^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192)   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 449, in result
(EngineCore_DP0 pid=120192)     return self.__get_result()
(EngineCore_DP0 pid=120192)            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192)   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 401, in __get_result
(EngineCore_DP0 pid=120192)     raise self._exception
(EngineCore_DP0 pid=120192)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 79, in collective_rpc
(EngineCore_DP0 pid=120192)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=120192)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=120192)     return func(*args, **kwargs)
(EngineCore_DP0 pid=120192)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/worker_base.py", line 369, in execute_model
(EngineCore_DP0 pid=120192)     return self.worker.execute_model(scheduler_output, *args, **kwargs)
(EngineCore_DP0 pid=120192)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 410, in execute_model
(EngineCore_DP0 pid=120192)     output = self.model_runner.execute_model(scheduler_output,
(EngineCore_DP0 pid=120192)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=120192)     return func(*args, **kwargs)
(EngineCore_DP0 pid=120192)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1624, in execute_model
(EngineCore_DP0 pid=120192)     ubatch_slices) = (self._prepare_inputs(scheduler_output,
(EngineCore_DP0 pid=120192)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1183, in _prepare_inputs
(EngineCore_DP0 pid=120192)     common_attn_metadata_list = split_attn_metadata(
(EngineCore_DP0 pid=120192)                                 ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 417, in split_attn_metadata
(EngineCore_DP0 pid=120192)     _make_metadata_with_slice(ubatch_slice, common_attn_metadata, max_num_tokens))
(EngineCore_DP0 pid=120192)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 298, in _make_metadata_with_slice
(EngineCore_DP0 pid=120192)     assert not ubatch_slice.is_empty(), (
(EngineCore_DP0 pid=120192)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=120192) AssertionError: Ubatch slice UBatchSlice(request_slice=slice(0, 0, None), token_slice=slice(0, 0, None)) is empty
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513] Error in completion stream generator.
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513] Traceback (most recent call last):
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for item in iterators[0]:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 436, in generate
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]                             ^^^^^^^^^^^^^
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/output_processor.py", line 70, in get
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     raise output
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for item in iterators[0]:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 436, in generate
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]                             ^^^^^^^^^^^^^
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/output_processor.py", line 70, in get
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     raise output
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for item in iterators[0]:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 436, in generate
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]                             ^^^^^^^^^^^^^
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/output_processor.py", line 70, in get
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     raise output
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     async for item in iterators[0]:
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 436, in generate
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]                             ^^^^^^^^^^^^^
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/output_processor.py", line 70, in get
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     raise output
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 490, in output_handler
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     outputs = await engine_core.get_output_async()
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 895, in get_output_async
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513]     raise self._format_exception(outputs) from None
(APIServer pid=119919) ERROR 03-12 10:12:08 [serving_completion.py:513] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.
(APIServer pid=119919) INFO:     Shutting down
(APIServer pid=119919) INFO:     Waiting for application shutdown.
(APIServer pid=119919) INFO:     Application shutdown complete.
(APIServer pid=119919) INFO:     Finished server process [119919]
(APIServer pid=119919) sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute


拉起脚本：
ASCEND_RT_VISIBLE_DEVICES=4,5 vllm serve /home/ttg/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
	--ubatch-size 3 \
	--dbo-prefill-token-threshold 12 \
	--dbo-decode-token-threshold 2 \
    --enforce-eager \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"camp2pconnector", "afd_role": "attention", "num_afd_stages":"3","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=6,7 python -m vllm.entrypoints.afd_ffn_server /home/ttg/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--ubatch-size 3 \
    --max-model-len 4096 \
    --enforce-eager \
    --afd-config '{"afd_connector":"camp2pconnector", "num_afd_stages":"3", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_ffn_eager_cam.log