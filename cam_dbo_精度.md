A侧日志：
APIServer pid=37419) INFO 02-02 20:51:40 [launcher.py:46] Route: /v1/rerank, Methods: POST
(APIServer pid=37419) INFO 02-02 20:51:40 [launcher.py:46] Route: /v2/rerank, Methods: POST
(APIServer pid=37419) INFO 02-02 20:51:40 [launcher.py:46] Route: /pooling, Methods: POST
(APIServer pid=37419) WARNING 02-02 20:51:40 [warnings.py:110] /usr/local/python3.11.13/lib/python3.11/site-packages/websockets/legacy/__init__.py:6: DeprecationWarning: websockets.legacy is deprecated; see https://websockets.readthedocs.io/en/stable/howto/upgrade.html for upgrade instructions
(APIServer pid=37419) WARNING 02-02 20:51:40 [warnings.py:110] /usr/local/python3.11.13/lib/python3.11/site-packages/uvicorn/protocols/websockets/websockets_impl.py:17: DeprecationWarning: websockets.server.WebSocketServerProtocol is deprecated
(APIServer pid=37419) INFO:     Started server process [37419]
(APIServer pid=37419) INFO:     Waiting for application startup.
(APIServer pid=37419) INFO:     Application startup complete.
(APIServer pid=37419) `rope_scaling`'s factor field must be a float >= 1, got 40
(APIServer pid=37419) `rope_scaling`'s beta_fast field must be a float, got 32
(APIServer pid=37419) `rope_scaling`'s beta_slow field must be a float, got 1
(APIServer pid=37419) INFO 02-02 20:51:49 [chat_utils.py:590] Detected the chat template content format to be 'string'. You can set `--chat-template-content-format` to override this.
(APIServer pid=37419) WARNING 02-02 20:51:49 [warnings.py:110] /home/ttg/sources/jiusi-vllm/vllm/entrypoints/openai/serving_engine.py:1013: DeprecationWarning: max_tokens is deprecated in favor of the max_completion_tokens field
(APIServer pid=37419) WARNING 02-02 20:51:49 [warnings.py:110] /home/ttg/sources/jiusi-vllm/vllm/entrypoints/utils.py:212: DeprecationWarning: max_tokens is deprecated in favor of the max_completion_tokens field
(EngineCore_DP0 pid=37559) INFO 02-02 20:51:49 [model_runner_v1.py:2243] ttg _sync_batch_across_dp num_tokens_after_padding: tensor([20, 20], dtype=torch.int32), min_num_tokens: 20, max_num_tokens: 20
(EngineCore_DP0 pid=37559) INFO 02-02 20:51:49 [model_runner_v1.py:3529] ttg check_enable_ubatch should_attempt_ubatching: True, moe_comm_type: MoECommType.MC2
(EngineCore_DP0 pid=37559) INFO 02-02 20:51:49 [model_runner_v1.py:2328] ttg determine_batch_execution_and_padding num_tokens_padded: 20, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=37559) INFO 02-02 20:51:49 [model_runner_v1.py:730] Running batch with cudagraph_mode: NONE, batch_descriptor: BatchDescriptor(num_tokens=20, num_reqs=None, uniform=False, has_lora=False), should_ubatch: True, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=37559) INFO 02-02 20:51:49 [model_runner_v1.py:755] prepare_inpute: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(10, 12, None))]
(EngineCore_DP1 pid=37560) INFO 02-02 20:51:49 [model_runner_v1.py:2243] ttg _sync_batch_across_dp num_tokens_after_padding: tensor([20, 20], dtype=torch.int32), min_num_tokens: 20, max_num_tokens: 20
(EngineCore_DP0 pid=37559) INFO 02-02 20:51:49 [model_runner_v1.py:759] afd_connector.rank in prepare input is 2, should_ubatch: True
(EngineCore_DP1 pid=37560) INFO 02-02 20:51:49 [model_runner_v1.py:3529] ttg check_enable_ubatch should_attempt_ubatching: True, moe_comm_type: MoECommType.MC2
(EngineCore_DP1 pid=37560) INFO 02-02 20:51:49 [model_runner_v1.py:2328] ttg determine_batch_execution_and_padding num_tokens_padded: 20, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=37560) INFO 02-02 20:51:49 [model_runner_v1.py:2547] dummy_run: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=37560) INFO 02-02 20:51:49 [model_runner_v1.py:2550] afd_connector.rank in dummy_run is 3
(EngineCore_DP1 pid=37560) INFO 02-02 20:51:49 [model_runner_v1.py:2552] afd_connector.rank in dummy_run is 3, should_ubatch in dummy_run  is True
(EngineCore_DP1 pid=37560) INFO 02-02 20:51:49 [model_runner_v1.py:2673] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=37560) INFO 02-02 20:51:49 [model_runner_v1.py:2378] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=37559) ubatch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(10, 12, None))]
(EngineCore_DP0 pid=37559) INFO 02-02 20:51:49 [model_runner_v1.py:2378] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 0] ubatch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=37559) INFO 02-02 20:51:49 [model_runner_v1.py:1586] execute_model ubatch_slices is [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=37559) /home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/attention/mla_v1.py:967: UserWarning: To copy construct from a tensor, it is recommended to use sourceTensor.detach().clone() or sourceTensor.detach().clone().requires_grad_(True), rather than torch.tensor(sourceTensor).
(EngineCore_DP0 pid=37559)   current_seq_len = torch.tensor(prefill_metadata.query_lens,
(EngineCore_DP0 pid=37559) INFO 02-02 20:51:49 [model_runner_v1.py:2243] ttg _sync_batch_across_dp num_tokens_after_padding: tensor([20, 20], dtype=torch.int32), min_num_tokens: 20, max_num_tokens: 20
(EngineCore_DP0 pid=37559) INFO 02-02 20:51:49 [model_runner_v1.py:3529] ttg check_enable_ubatch should_attempt_ubatching: True, moe_comm_type: MoECommType.MC2
(EngineCore_DP1 pid=37560) attn_dummy_run_call_cnt is 3
(EngineCore_DP1 pid=37560) INFO 02-02 20:51:49 [model_runner_v1.py:2243] ttg _sync_batch_across_dp num_tokens_after_padding: tensor([20, 20], dtype=torch.int32), min_num_tokens: 20, max_num_tokens: 20
(EngineCore_DP0 pid=37559) INFO 02-02 20:51:49 [model_runner_v1.py:2328] ttg determine_batch_execution_and_padding num_tokens_padded: 20, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=37560) INFO 02-02 20:51:49 [model_runner_v1.py:3529] ttg check_enable_ubatch should_attempt_ubatching: True, moe_comm_type: MoECommType.MC2
(EngineCore_DP0 pid=37559) INFO 02-02 20:51:49 [model_runner_v1.py:730] Running batch with cudagraph_mode: FULL, batch_descriptor: BatchDescriptor(num_tokens=20, num_reqs=20, uniform=True, has_lora=False), should_ubatch: True, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=37560) INFO 02-02 20:51:49 [model_runner_v1.py:2328] ttg determine_batch_execution_and_padding num_tokens_padded: 20, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=37559) INFO 02-02 20:51:49 [model_runner_v1.py:755] prepare_inpute: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 2, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(1, 1, None), token_slice=slice(10, 1, None))]
(EngineCore_DP1 pid=37560) INFO 02-02 20:51:49 [model_runner_v1.py:2547] dummy_run: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=37560) INFO 02-02 20:51:49 [model_runner_v1.py:2550] afd_connector.rank in dummy_run is 3
(EngineCore_DP0 pid=37559) INFO 02-02 20:51:49 [model_runner_v1.py:759] afd_connector.rank in prepare input is 2, should_ubatch: True
(EngineCore_DP1 pid=37560) INFO 02-02 20:51:49 [model_runner_v1.py:2552] afd_connector.rank in dummy_run is 3, should_ubatch in dummy_run  is True
(EngineCore_DP0 pid=37559) ubatch_slices: [UBatchSlice(request_slice=slice(0, 2, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(1, 1, None), token_slice=slice(10, 1, None))]
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [dump_input.py:72] Dumping input data for V1 LLM engine (v0.1.dev12326+gee5d005e0) with config: model='/home/t00791201/DeepSeek-V2-Lite', speculative_config=None, tokenizer='/home/t00791201/DeepSeek-V2-Lite', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.bfloat16, max_seq_len=4096, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=2, disable_custom_all_reduce=True, quantization=None, enforce_eager=False, kv_cache_dtype=auto, device_config=npu, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_fallback=False, disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False), seed=0, served_model_name=/home/t00791201/DeepSeek-V2-Lite, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'level': None, 'mode': <CompilationMode.VLLM_COMPILE: 3>, 'debug_dump_path': None, 'cache_dir': '/root/.cache/vllm/torch_compile_cache/43326954e1', 'compile_cache_save_format': 'binary', 'backend': 'vllm_ascend.compilation.compiler_interface.AscendCompiler', 'custom_ops': ['all'], 'splitting_ops': [], 'compile_mm_encoder': False, 'compile_sizes': [], 'compile_ranges_split_points': [20], 'inductor_compile_config': {'enable_auto_functionalized_v2': False}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.FULL_DECODE_ONLY: (2, 0)>, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [20], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': True, 'fuse_act_quant': True, 'fuse_attn_quant': False, 'eliminate_noops': True, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False}, 'max_cudagraph_capture_size': 20, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False}, 'local_cache_dir': '/root/.cache/vllm/torch_compile_cache/43326954e1/rank_0_0/backbone'}, 
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [dump_input.py:79] Dumping scheduler output for model execution: SchedulerOutput(scheduled_new_reqs=[], scheduled_cached_reqs=CachedRequestData(req_ids=['chatcmpl-9d05837fe5830e3a'], resumed_req_ids=[], new_token_ids=[], all_token_ids={}, new_block_ids=[null], num_computed_tokens=[12], num_output_tokens=[1]), num_scheduled_tokens={chatcmpl-9d05837fe5830e3a: 1}, total_num_scheduled_tokens=1, scheduled_spec_decode_tokens={}, scheduled_encoder_inputs={}, num_common_prefix_blocks=[1], finished_req_ids=[], free_encoder_mm_hashes=[], preempted_req_ids=[], pending_structured_output_tokens=false, kv_connector_metadata=null, ec_connector_metadata=null)
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [dump_input.py:81] Dumping scheduler stats: SchedulerStats(num_running_reqs=1, num_waiting_reqs=0, step_counter=0, current_wave=0, kv_cache_usage=8.300821781359602e-05, prefix_cache_stats=PrefixCacheStats(reset=False, requests=0, queries=0, hits=0, preempted_requests=0, preempted_queries=0, preempted_hits=0), connector_prefix_cache_stats=None, kv_cache_eviction_events=[], spec_decoding_stats=None, kv_connector_stats=None, waiting_lora_adapters={}, running_lora_adapters={}, cudagraph_stats=None)
(EngineCore_DP1 pid=37560) INFO 02-02 20:51:49 [model_runner_v1.py:2673] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=37560) INFO 02-02 20:51:49 [model_runner_v1.py:2378] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70] EngineCore encountered a fatal error.
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70] Traceback (most recent call last):
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 61, in run_engine_core
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]     engine_core.run_busy_loop()
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1286, in run_busy_loop
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]     executed = self._process_engine_step()
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 940, in _process_engine_step
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]     outputs, model_executed = self.step_fn()
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]                               ^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 355, in step
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]     model_output = future.result()
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]                    ^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 449, in result
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]     return self.__get_result()
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 401, in __get_result
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]     raise self._exception
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 79, in collective_rpc
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]     return func(*args, **kwargs)
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/worker/worker_base.py", line 369, in execute_model
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]     return self.worker.execute_model(scheduler_output, *args, **kwargs)
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 410, in execute_model
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]     output = self.model_runner.execute_model(scheduler_output,
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]     return func(*args, **kwargs)
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1577, in execute_model
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]     ubatch_slices) = (self._prepare_inputs(scheduler_output,
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1138, in _prepare_inputs
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]     common_attn_metadata_list = split_attn_metadata(
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]                                 ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 419, in split_attn_metadata
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]     _make_metadata_with_slice(ubatch_slice, common_attn_metadata, max_num_tokens))
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 314, in _make_metadata_with_slice
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]     assert start_locs[last_req] <= last_tok < start_locs[last_req+1], \
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559) ERROR 02-02 20:51:49 [patch_core.py:70] AssertionError: Token slice end outside of last request
(EngineCore_DP0 pid=37559) Process EngineCore_DP0:
(APIServer pid=37419) ERROR 02-02 20:51:49 [async_llm.py:538] AsyncLLM output_handler failed.
(APIServer pid=37419) ERROR 02-02 20:51:49 [async_llm.py:538] Traceback (most recent call last):
(APIServer pid=37419) ERROR 02-02 20:51:49 [async_llm.py:538]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 490, in output_handler
(APIServer pid=37419) ERROR 02-02 20:51:49 [async_llm.py:538]     outputs = await engine_core.get_output_async()
(APIServer pid=37419) ERROR 02-02 20:51:49 [async_llm.py:538]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=37419) ERROR 02-02 20:51:49 [async_llm.py:538]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 895, in get_output_async
(APIServer pid=37419) ERROR 02-02 20:51:49 [async_llm.py:538]     raise self._format_exception(outputs) from None
(APIServer pid=37419) ERROR 02-02 20:51:49 [async_llm.py:538] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.
(APIServer pid=37419) INFO:     127.0.0.1:42690 - "POST /v1/chat/completions HTTP/1.1" 500 Internal Server Error
(EngineCore_DP0 pid=37559) Traceback (most recent call last):
(EngineCore_DP0 pid=37559)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=37559)     self.run()
(EngineCore_DP0 pid=37559)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=37559)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=37559)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP0 pid=37559)     raise e
(EngineCore_DP0 pid=37559)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 61, in run_engine_core
(EngineCore_DP0 pid=37559)     engine_core.run_busy_loop()
(EngineCore_DP0 pid=37559)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1286, in run_busy_loop
(EngineCore_DP0 pid=37559)     executed = self._process_engine_step()
(EngineCore_DP0 pid=37559)                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 940, in _process_engine_step
(EngineCore_DP0 pid=37559)     outputs, model_executed = self.step_fn()
(EngineCore_DP0 pid=37559)                               ^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 355, in step
(EngineCore_DP0 pid=37559)     model_output = future.result()
(EngineCore_DP0 pid=37559)                    ^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559)   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 449, in result
(EngineCore_DP0 pid=37559)     return self.__get_result()
(EngineCore_DP0 pid=37559)            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559)   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 401, in __get_result
(EngineCore_DP0 pid=37559)     raise self._exception
(EngineCore_DP0 pid=37559)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 79, in collective_rpc
(EngineCore_DP0 pid=37559)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=37559)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=37559)     return func(*args, **kwargs)
(EngineCore_DP0 pid=37559)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/worker/worker_base.py", line 369, in execute_model
(EngineCore_DP0 pid=37559)     return self.worker.execute_model(scheduler_output, *args, **kwargs)
(EngineCore_DP0 pid=37559)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 410, in execute_model
(EngineCore_DP0 pid=37559)     output = self.model_runner.execute_model(scheduler_output,
(EngineCore_DP0 pid=37559)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=37559)     return func(*args, **kwargs)
(EngineCore_DP0 pid=37559)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1577, in execute_model
(EngineCore_DP0 pid=37559)     ubatch_slices) = (self._prepare_inputs(scheduler_output,
(EngineCore_DP0 pid=37559)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1138, in _prepare_inputs
(EngineCore_DP0 pid=37559)     common_attn_metadata_list = split_attn_metadata(
(EngineCore_DP0 pid=37559)                                 ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 419, in split_attn_metadata
(EngineCore_DP0 pid=37559)     _make_metadata_with_slice(ubatch_slice, common_attn_metadata, max_num_tokens))
(EngineCore_DP0 pid=37559)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 314, in _make_metadata_with_slice
(EngineCore_DP0 pid=37559)     assert start_locs[last_req] <= last_tok < start_locs[last_req+1], \
(EngineCore_DP0 pid=37559)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=37559) AssertionError: Token slice end outside of last request
(APIServer pid=37419) INFO:     Shutting down
(APIServer pid=37419) INFO:     Waiting for application shutdown.
(APIServer pid=37419) INFO:     Application shutdown complete.
(APIServer pid=37419) INFO:     Finished server process [37419]
(EngineCore_DP0 pid=37559) Exception ignored in atexit callback: <function _npu_shutdown at 0x7fa9b9ca9da0>
(EngineCore_DP0 pid=37559) Traceback (most recent call last):
(EngineCore_DP0 pid=37559)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch_npu/__init__.py", line 278, in _npu_shutdown
(EngineCore_DP0 pid=37559)     torch_npu._C._npu_shutdown(success)
(EngineCore_DP0 pid=37559)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 34, in signal_handler
(EngineCore_DP0 pid=37559)     raise SystemExit()
(EngineCore_DP0 pid=37559) SystemExit: 
(EngineCore_DP1 pid=37560) UBatchWrapper replay
(EngineCore_DP1 pid=37560) attn_dummy_run_call_cnt is 4
(APIServer pid=37419) sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute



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