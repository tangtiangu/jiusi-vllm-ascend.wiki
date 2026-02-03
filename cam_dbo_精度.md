A侧日志：
[0;36m(APIServer pid=63870)[0;0m INFO 02-03 11:55:18 [chat_utils.py:590] Detected the chat template content format to be 'string'. You can set `--chat-template-content-format` to override this.
[0;36m(APIServer pid=63870)[0;0m WARNING 02-03 11:55:18 [warnings.py:110] /home/ttg/sources/jiusi-vllm/vllm/entrypoints/openai/serving_engine.py:1013: DeprecationWarning: max_tokens is deprecated in favor of the max_completion_tokens field
[0;36m(APIServer pid=63870)[0;0m WARNING 02-03 11:55:18 [warnings.py:110] /home/ttg/sources/jiusi-vllm/vllm/entrypoints/utils.py:212: DeprecationWarning: max_tokens is deprecated in favor of the max_completion_tokens field
[0;36m(EngineCore_DP1 pid=64079)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2261] ttg _sync_batch_across_dp num_tokens_after_padding: tensor([20, 20], dtype=torch.int32), min_num_tokens: 20, max_num_tokens: 20
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2261] ttg _sync_batch_across_dp num_tokens_after_padding: tensor([20, 20], dtype=torch.int32), min_num_tokens: 20, max_num_tokens: 20
[0;36m(EngineCore_DP1 pid=64079)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:3547] ttg check_enable_ubatch should_attempt_ubatching: True, moe_comm_type: MoECommType.MC2
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:3547] ttg check_enable_ubatch should_attempt_ubatching: True, moe_comm_type: MoECommType.MC2
[0;36m(EngineCore_DP1 pid=64079)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2346] ttg determine_batch_execution_and_padding num_tokens_padded: 20, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32), should_ubatch: True
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2346] ttg determine_batch_execution_and_padding num_tokens_padded: 20, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32), should_ubatch: True
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:731] Running batch with cudagraph_mode: NONE, batch_descriptor: BatchDescriptor(num_tokens=20, num_reqs=None, uniform=False, has_lora=False), should_ubatch: True, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
[0;36m(EngineCore_DP1 pid=64079)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2565] dummy_run: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:744] ttg prepare_input num_reqs: 1, num_reqs_padded: 1
[0;36m(EngineCore_DP1 pid=64079)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2568] afd_connector.rank in dummy_run is 3
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:765] ttg prepare_inpute: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(10, 12, None))], pad_attn: False, ubatch_slices_attn: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(10, 12, None))]
[0;36m(EngineCore_DP1 pid=64079)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2570] afd_connector.rank in dummy_run is 3, should_ubatch in dummy_run  is True
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:770] afd_connector.rank in prepare input is 2, should_ubatch: True
[0;36m(EngineCore_DP1 pid=64079)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2691] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
[0;36m(EngineCore_DP1 pid=64079)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2396] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
[0;36m(EngineCore_DP0 pid=64078)[0;0m ubatch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(10, 12, None))]
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:1069] ttg common_attn_metadata num_reqs: 20
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:1154] ttg before split_attn_metadata, ubatch_slices_attn: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(10, 12, None))], query_start_loc_cpu: tensor([ 0, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12,
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:1154]         12, 12, 12], dtype=torch.int32)
[0;36m(EngineCore_DP0 pid=64078)[0;0m [2026-02-03 11:55:18] INFO utils.py:315: ttg make_metadata_with_slice:request_slice: slice(0, 1, None), token_slice: slice(0, 10, None), start_locs: tensor([ 0, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12,
[0;36m(EngineCore_DP0 pid=64078)[0;0m         12, 12, 12], dtype=torch.int32), first_req: 0, first_tok: 0, last_req: 0, last_tok: 9
[0;36m(EngineCore_DP0 pid=64078)[0;0m [2026-02-03 11:55:18] INFO utils.py:315: ttg make_metadata_with_slice:request_slice: slice(0, 1, None), token_slice: slice(10, 12, None), start_locs: tensor([ 0, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12, 12,
[0;36m(EngineCore_DP0 pid=64078)[0;0m         12, 12, 12], dtype=torch.int32), first_req: 0, first_tok: 10, last_req: 0, last_tok: 11
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2396] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 0] ubatch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(10, 20, None))]
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:1604] execute_model ubatch_slices is [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(10, 20, None))]
[0;36m(EngineCore_DP0 pid=64078)[0;0m /home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/attention/mla_v1.py:967: UserWarning: To copy construct from a tensor, it is recommended to use sourceTensor.detach().clone() or sourceTensor.detach().clone().requires_grad_(True), rather than torch.tensor(sourceTensor).
[0;36m(EngineCore_DP0 pid=64078)[0;0m   current_seq_len = torch.tensor(prefill_metadata.query_lens,
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2261] ttg _sync_batch_across_dp num_tokens_after_padding: tensor([20, 20], dtype=torch.int32), min_num_tokens: 20, max_num_tokens: 20
[0;36m(EngineCore_DP1 pid=64079)[0;0m attn_dummy_run_call_cnt is 3
[0;36m(EngineCore_DP1 pid=64079)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2261] ttg _sync_batch_across_dp num_tokens_after_padding: tensor([20, 20], dtype=torch.int32), min_num_tokens: 20, max_num_tokens: 20
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:3547] ttg check_enable_ubatch should_attempt_ubatching: True, moe_comm_type: MoECommType.MC2
[0;36m(EngineCore_DP1 pid=64079)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:3547] ttg check_enable_ubatch should_attempt_ubatching: True, moe_comm_type: MoECommType.MC2
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2346] ttg determine_batch_execution_and_padding num_tokens_padded: 20, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32), should_ubatch: True
[0;36m(EngineCore_DP1 pid=64079)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2346] ttg determine_batch_execution_and_padding num_tokens_padded: 20, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32), should_ubatch: True
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:731] Running batch with cudagraph_mode: FULL, batch_descriptor: BatchDescriptor(num_tokens=20, num_reqs=20, uniform=True, has_lora=False), should_ubatch: True, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:744] ttg prepare_input num_reqs: 1, num_reqs_padded: 20
[0;36m(EngineCore_DP1 pid=64079)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2565] dummy_run: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:765] ttg prepare_inpute: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 2, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(1, 1, None), token_slice=slice(10, 1, None))], pad_attn: True, ubatch_slices_attn: [UBatchSlice(request_slice=slice(0, 2, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(1, 20, None), token_slice=slice(10, 20, None))]
[0;36m(EngineCore_DP1 pid=64079)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2568] afd_connector.rank in dummy_run is 3
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:770] afd_connector.rank in prepare input is 2, should_ubatch: True
[0;36m(EngineCore_DP1 pid=64079)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2570] afd_connector.rank in dummy_run is 3, should_ubatch in dummy_run  is True
[0;36m(EngineCore_DP0 pid=64078)[0;0m ubatch_slices: [UBatchSlice(request_slice=slice(0, 2, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(1, 1, None), token_slice=slice(10, 1, None))]
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:1066] ttg prepare_inputs num_reqs: 1, num_reqs_padded: 20
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:1069] ttg common_attn_metadata num_reqs: 20
[0;36m(EngineCore_DP1 pid=64079)[0;0m [2026-02-03 11:55:18] INFO utils.py:315: ttg make_metadata_with_slice:request_slice: slice(0, 10, None), token_slice: slice(0, 10, None), start_locs: tensor([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14, 15, 16, 17,
[0;36m(EngineCore_DP1 pid=64079)[0;0m         18, 19, 20], dtype=torch.int32), first_req: 0, first_tok: 0, last_req: 9, last_tok: 9
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:1154] ttg before split_attn_metadata, ubatch_slices_attn: [UBatchSlice(request_slice=slice(0, 2, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(1, 20, None), token_slice=slice(10, 20, None))], query_start_loc_cpu: tensor([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14, 15, 16, 17,
[0;36m(EngineCore_DP0 pid=64078)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:1154]         18, 19, 20], dtype=torch.int32)
[0;36m(EngineCore_DP0 pid=64078)[0;0m [2026-02-03 11:55:18] INFO utils.py:315: ttg make_metadata_with_slice:request_slice: slice(0, 2, None), token_slice: slice(0, 10, None), start_locs: tensor([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14, 15, 16, 17,
[0;36m(EngineCore_DP0 pid=64078)[0;0m         18, 19, 20], dtype=torch.int32), first_req: 0, first_tok: 0, last_req: 1, last_tok: 9
[0;36m(EngineCore_DP1 pid=64079)[0;0m [2026-02-03 11:55:18] INFO utils.py:315: ttg make_metadata_with_slice:request_slice: slice(10, 20, None), token_slice: slice(10, 20, None), start_locs: tensor([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14, 15, 16, 17,
[0;36m(EngineCore_DP1 pid=64079)[0;0m         18, 19, 20], dtype=torch.int32), first_req: 10, first_tok: 10, last_req: 19, last_tok: 19
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [dump_input.py:72] Dumping input data for V1 LLM engine (v0.1.dev12326+gee5d005e0) with config: model='/home/t00791201/DeepSeek-V2-Lite', speculative_config=None, tokenizer='/home/t00791201/DeepSeek-V2-Lite', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.bfloat16, max_seq_len=4096, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=2, disable_custom_all_reduce=True, quantization=None, enforce_eager=False, kv_cache_dtype=auto, device_config=npu, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_fallback=False, disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False), seed=0, served_model_name=/home/t00791201/DeepSeek-V2-Lite, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'level': None, 'mode': <CompilationMode.VLLM_COMPILE: 3>, 'debug_dump_path': None, 'cache_dir': '/root/.cache/vllm/torch_compile_cache/43326954e1', 'compile_cache_save_format': 'binary', 'backend': 'vllm_ascend.compilation.compiler_interface.AscendCompiler', 'custom_ops': ['all'], 'splitting_ops': [], 'compile_mm_encoder': False, 'compile_sizes': [], 'compile_ranges_split_points': [20], 'inductor_compile_config': {'enable_auto_functionalized_v2': False}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.FULL_DECODE_ONLY: (2, 0)>, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [20], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': True, 'fuse_act_quant': True, 'fuse_attn_quant': False, 'eliminate_noops': True, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False}, 'max_cudagraph_capture_size': 20, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False}, 'local_cache_dir': '/root/.cache/vllm/torch_compile_cache/43326954e1/rank_0_0/backbone'}, 
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [dump_input.py:79] Dumping scheduler output for model execution: SchedulerOutput(scheduled_new_reqs=[], scheduled_cached_reqs=CachedRequestData(req_ids=['chatcmpl-b02562f16ca8b224'], resumed_req_ids=[], new_token_ids=[], all_token_ids={}, new_block_ids=[null], num_computed_tokens=[12], num_output_tokens=[1]), num_scheduled_tokens={chatcmpl-b02562f16ca8b224: 1}, total_num_scheduled_tokens=1, scheduled_spec_decode_tokens={}, scheduled_encoder_inputs={}, num_common_prefix_blocks=[1], finished_req_ids=[], free_encoder_mm_hashes=[], preempted_req_ids=[], pending_structured_output_tokens=false, kv_connector_metadata=null, ec_connector_metadata=null)
[0;36m(EngineCore_DP1 pid=64079)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2691] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
[0;36m(EngineCore_DP1 pid=64079)[0;0m INFO 02-03 11:55:18 [model_runner_v1.py:2396] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [dump_input.py:81] Dumping scheduler stats: SchedulerStats(num_running_reqs=1, num_waiting_reqs=0, step_counter=0, current_wave=0, kv_cache_usage=8.300821781359602e-05, prefix_cache_stats=PrefixCacheStats(reset=False, requests=0, queries=0, hits=0, preempted_requests=0, preempted_queries=0, preempted_hits=0), connector_prefix_cache_stats=None, kv_cache_eviction_events=[], spec_decoding_stats=None, kv_connector_stats=None, waiting_lora_adapters={}, running_lora_adapters={}, cudagraph_stats=None)
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70] EngineCore encountered a fatal error.
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70] Traceback (most recent call last):
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 61, in run_engine_core
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]     engine_core.run_busy_loop()
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1286, in run_busy_loop
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]     executed = self._process_engine_step()
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 940, in _process_engine_step
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]     outputs, model_executed = self.step_fn()
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]                               ^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 355, in step
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]     model_output = future.result()
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]                    ^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 449, in result
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]     return self.__get_result()
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 401, in __get_result
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]     raise self._exception
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 79, in collective_rpc
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]     result = run_method(self.driver_worker, method, args, kwargs)
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]     return func(*args, **kwargs)
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/worker/worker_base.py", line 369, in execute_model
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]     return self.worker.execute_model(scheduler_output, *args, **kwargs)
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 410, in execute_model
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]     output = self.model_runner.execute_model(scheduler_output,
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]     return func(*args, **kwargs)
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1595, in execute_model
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]     ubatch_slices) = (self._prepare_inputs(scheduler_output,
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1156, in _prepare_inputs
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]     common_attn_metadata_list = split_attn_metadata(
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]                                 ^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 427, in split_attn_metadata
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]     _make_metadata_with_slice(ubatch_slice, common_attn_metadata, max_num_tokens))
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 322, in _make_metadata_with_slice
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]     assert start_locs[last_req] <= last_tok < start_locs[last_req+1], \
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m ERROR 02-03 11:55:18 [patch_core.py:70] AssertionError: Token slice end outside of last request
[0;36m(EngineCore_DP0 pid=64078)[0;0m Process EngineCore_DP0:
[0;36m(APIServer pid=63870)[0;0m ERROR 02-03 11:55:18 [async_llm.py:538] AsyncLLM output_handler failed.
[0;36m(APIServer pid=63870)[0;0m ERROR 02-03 11:55:18 [async_llm.py:538] Traceback (most recent call last):
[0;36m(APIServer pid=63870)[0;0m ERROR 02-03 11:55:18 [async_llm.py:538]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 490, in output_handler
[0;36m(APIServer pid=63870)[0;0m ERROR 02-03 11:55:18 [async_llm.py:538]     outputs = await engine_core.get_output_async()
[0;36m(APIServer pid=63870)[0;0m ERROR 02-03 11:55:18 [async_llm.py:538]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(APIServer pid=63870)[0;0m ERROR 02-03 11:55:18 [async_llm.py:538]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 895, in get_output_async
[0;36m(APIServer pid=63870)[0;0m ERROR 02-03 11:55:18 [async_llm.py:538]     raise self._format_exception(outputs) from None
[0;36m(APIServer pid=63870)[0;0m ERROR 02-03 11:55:18 [async_llm.py:538] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.
[0;36m(APIServer pid=63870)[0;0m INFO:     127.0.0.1:34346 - "POST /v1/chat/completions HTTP/1.1" 500 Internal Server Error
[0;36m(EngineCore_DP0 pid=64078)[0;0m Traceback (most recent call last):
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
[0;36m(EngineCore_DP0 pid=64078)[0;0m     self.run()
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 108, in run
[0;36m(EngineCore_DP0 pid=64078)[0;0m     self._target(*self._args, **self._kwargs)
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
[0;36m(EngineCore_DP0 pid=64078)[0;0m     raise e
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 61, in run_engine_core
[0;36m(EngineCore_DP0 pid=64078)[0;0m     engine_core.run_busy_loop()
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1286, in run_busy_loop
[0;36m(EngineCore_DP0 pid=64078)[0;0m     executed = self._process_engine_step()
[0;36m(EngineCore_DP0 pid=64078)[0;0m                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 940, in _process_engine_step
[0;36m(EngineCore_DP0 pid=64078)[0;0m     outputs, model_executed = self.step_fn()
[0;36m(EngineCore_DP0 pid=64078)[0;0m                               ^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 355, in step
[0;36m(EngineCore_DP0 pid=64078)[0;0m     model_output = future.result()
[0;36m(EngineCore_DP0 pid=64078)[0;0m                    ^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 449, in result
[0;36m(EngineCore_DP0 pid=64078)[0;0m     return self.__get_result()
[0;36m(EngineCore_DP0 pid=64078)[0;0m            ^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/usr/local/python3.11.13/lib/python3.11/concurrent/futures/_base.py", line 401, in __get_result
[0;36m(EngineCore_DP0 pid=64078)[0;0m     raise self._exception
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 79, in collective_rpc
[0;36m(EngineCore_DP0 pid=64078)[0;0m     result = run_method(self.driver_worker, method, args, kwargs)
[0;36m(EngineCore_DP0 pid=64078)[0;0m              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/home/ttg/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
[0;36m(EngineCore_DP0 pid=64078)[0;0m     return func(*args, **kwargs)
[0;36m(EngineCore_DP0 pid=64078)[0;0m            ^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/home/ttg/sources/jiusi-vllm/vllm/v1/worker/worker_base.py", line 369, in execute_model
[0;36m(EngineCore_DP0 pid=64078)[0;0m     return self.worker.execute_model(scheduler_output, *args, **kwargs)
[0;36m(EngineCore_DP0 pid=64078)[0;0m            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 410, in execute_model
[0;36m(EngineCore_DP0 pid=64078)[0;0m     output = self.model_runner.execute_model(scheduler_output,
[0;36m(EngineCore_DP0 pid=64078)[0;0m              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
[0;36m(EngineCore_DP0 pid=64078)[0;0m     return func(*args, **kwargs)
[0;36m(EngineCore_DP0 pid=64078)[0;0m            ^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1595, in execute_model
[0;36m(EngineCore_DP0 pid=64078)[0;0m     ubatch_slices) = (self._prepare_inputs(scheduler_output,
[0;36m(EngineCore_DP0 pid=64078)[0;0m                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1156, in _prepare_inputs
[0;36m(EngineCore_DP0 pid=64078)[0;0m     common_attn_metadata_list = split_attn_metadata(
[0;36m(EngineCore_DP0 pid=64078)[0;0m                                 ^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 427, in split_attn_metadata
[0;36m(EngineCore_DP0 pid=64078)[0;0m     _make_metadata_with_slice(ubatch_slice, common_attn_metadata, max_num_tokens))
[0;36m(EngineCore_DP0 pid=64078)[0;0m     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/attention/utils.py", line 322, in _make_metadata_with_slice
[0;36m(EngineCore_DP0 pid=64078)[0;0m     assert start_locs[last_req] <= last_tok < start_locs[last_req+1], \
[0;36m(EngineCore_DP0 pid=64078)[0;0m            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=64078)[0;0m AssertionError: Token slice end outside of last request
[0;36m(EngineCore_DP1 pid=64079)[0;0m UBatchWrapper replay
[0;36m(EngineCore_DP1 pid=64079)[0;0m attn_dummy_run_call_cnt is 4
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70] EngineCore encountered a fatal error.
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70] Traceback (most recent call last):
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 61, in run_engine_core
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]     engine_core.run_busy_loop()
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1297, in run_busy_loop
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]     self.execute_dummy_batch()
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 530, in execute_dummy_batch
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]     self.model_executor.execute_dummy_batch()
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 229, in execute_dummy_batch
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]     self.collective_rpc("execute_dummy_batch")
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]     result = run_method(self.driver_worker, method, args, kwargs)
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]     return func(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 556, in execute_dummy_batch
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]     self.model_runner._dummy_run(
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]     return func(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2461, in _dummy_run
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]     with_prefill) = self._sync_metadata_across_dp(
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 478, in _sync_metadata_across_dp
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]     dist.all_reduce(packed_tensor, group=get_dp_group().cpu_group)
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/distributed/c10d_logger.py", line 81, in wrapper
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]     return func(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/distributed/distributed_c10d.py", line 2931, in all_reduce
[0;36m(EngineCore_DP1 pid=64079)[0;0m ERROR 02-03 11:55:20 [patch_core.py:70]     work.wait()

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
