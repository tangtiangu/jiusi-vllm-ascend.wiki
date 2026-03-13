(scripts) root@ttg:/home/t00791201/scripts# CUDA_VISIBLE_DEVICES=7 vllm serve /home/models/Qwen/Qwen2.5-Omni-7B --omni --port 8090 
/home/t00791201/scripts/.venv/lib/python3.12/site-packages/pydub/utils.py:170: RuntimeWarning: Couldn't find ffmpeg or avconv - defaulting to ffmpeg, but may not work
  warn("Couldn't find ffmpeg or avconv - defaulting to ffmpeg, but may not work", RuntimeWarning)
(APIServer pid=31227) INFO 03-13 00:58:08 [utils.py:325] 
(APIServer pid=31227) INFO 03-13 00:58:08 [utils.py:325]        █     █     █▄   ▄█
(APIServer pid=31227) INFO 03-13 00:58:08 [utils.py:325]  ▄▄ ▄█ █     █     █ ▀▄▀ █  version 0.15.0
(APIServer pid=31227) INFO 03-13 00:58:08 [utils.py:325]   █▄█▀ █     █     █     █  model   /home/models/Qwen/Qwen2.5-Omni-7B
(APIServer pid=31227) INFO 03-13 00:58:08 [utils.py:325]    ▀▀  ▀▀▀▀▀ ▀▀▀▀▀ ▀     ▀
(APIServer pid=31227) INFO 03-13 00:58:08 [utils.py:325] 
(APIServer pid=31227) INFO 03-13 00:58:08 [utils.py:261] non-default args: {'model_tag': '/home/models/Qwen/Qwen2.5-Omni-7B', 'port': 8090, 'model': '/home/models/Qwen/Qwen2.5-Omni-7B'}
(APIServer pid=31227) INFO 03-13 00:58:08 [omni.py:119] Initializing stages for model: /home/models/Qwen/Qwen2.5-Omni-7B
(APIServer pid=31227) The argument `trust_remote_code` is to be used with Auto classes. It has no effect here and is ignored.
(APIServer pid=31227) Unrecognized keys in `rope_scaling` for 'rope_type'='default': {'mrope_section'}
(APIServer pid=31227) The argument `trust_remote_code` is to be used with Auto classes. It has no effect here and is ignored.
(APIServer pid=31227) Unrecognized keys in `rope_scaling` for 'rope_type'='default': {'mrope_section'}
(APIServer pid=31227) INFO 03-13 00:58:08 [initialization.py:197] Auto-configuring SharedMemoryConnector for edge ('0', '1')
(APIServer pid=31227) INFO 03-13 00:58:08 [initialization.py:197] Auto-configuring SharedMemoryConnector for edge ('1', '2')
(APIServer pid=31227) INFO 03-13 00:58:08 [initialization.py:234] Loaded OmniTransferConfig with 2 connector configurations
(APIServer pid=31227) INFO 03-13 00:58:08 [factory.py:46] Created connector: SharedMemoryConnector
(APIServer pid=31227) INFO 03-13 00:58:08 [initialization.py:60] Created connector for 0 -> 1: SharedMemoryConnector
(APIServer pid=31227) INFO 03-13 00:58:08 [factory.py:46] Created connector: SharedMemoryConnector
(APIServer pid=31227) INFO 03-13 00:58:08 [initialization.py:60] Created connector for 1 -> 2: SharedMemoryConnector
(APIServer pid=31227) INFO 03-13 00:58:08 [omni_stage.py:100] [OmniStage] stage_config: {'stage_id': 0, 'stage_type': 'llm', 'runtime': {'process': True, 'devices': '0', 'max_batch_size': 1}, 'engine_args': {'model_stage': 'thinker', 'model_arch': 'Qwen2_5OmniForConditionalGeneration', 'worker_type': 'ar', 'scheduler_cls': 'vllm_omni.core.sched.omni_ar_scheduler.OmniARScheduler', 'gpu_memory_utilization': 0.8, 'enforce_eager': True, 'trust_remote_code': True, 'engine_output_type': 'latent', 'enable_prefix_caching': False, 'max_num_batched_tokens': 32768, 'max_num_seqs': 1, 'async_chunk': False}, 'is_comprehension': True, 'final_output': True, 'final_output_type': 'text', 'default_sampling_params': {'temperature': 0.0, 'top_p': 1.0, 'top_k': -1, 'max_tokens': 2048, 'seed': 42, 'detokenize': True, 'repetition_penalty': 1.1}}
(APIServer pid=31227) INFO 03-13 00:58:08 [omni_stage.py:100] [OmniStage] stage_config: {'stage_id': 1, 'stage_type': 'llm', 'runtime': {'process': True, 'devices': '1', 'max_batch_size': 1}, 'engine_args': {'model_stage': 'talker', 'model_arch': 'Qwen2_5OmniForConditionalGeneration', 'worker_type': 'ar', 'scheduler_cls': 'vllm_omni.core.sched.omni_ar_scheduler.OmniARScheduler', 'gpu_memory_utilization': 0.8, 'enforce_eager': True, 'trust_remote_code': True, 'enable_prefix_caching': False, 'max_num_batched_tokens': 32768, 'engine_output_type': 'latent', 'max_num_seqs': 1, 'async_chunk': False}, 'engine_input_source': [0], 'custom_process_input_func': 'vllm_omni.model_executor.stage_input_processors.qwen2_5_omni.thinker2talker', 'default_sampling_params': {'temperature': 0.9, 'top_p': 0.8, 'top_k': 40, 'max_tokens': 2048, 'seed': 42, 'detokenize': True, 'repetition_penalty': 1.05, 'stop_token_ids': [8294]}}
(APIServer pid=31227) INFO 03-13 00:58:08 [omni_stage.py:100] [OmniStage] stage_config: {'stage_id': 2, 'stage_type': 'llm', 'runtime': {'process': True, 'devices': '0', 'max_batch_size': 1}, 'engine_args': {'model_stage': 'code2wav', 'model_arch': 'Qwen2_5OmniForConditionalGeneration', 'worker_type': 'generation', 'scheduler_cls': 'vllm_omni.core.sched.omni_generation_scheduler.OmniGenerationScheduler', 'gpu_memory_utilization': 0.15, 'enforce_eager': True, 'trust_remote_code': True, 'enable_prefix_caching': False, 'max_num_batched_tokens': 32768, 'async_scheduling': False, 'engine_output_type': 'audio', 'max_num_seqs': 1, 'async_chunk': False}, 'engine_input_source': [1], 'final_output': True, 'final_output_type': 'audio', 'default_sampling_params': {'temperature': 0.0, 'top_p': 1.0, 'top_k': -1, 'max_tokens': 2048, 'seed': 42, 'detokenize': True, 'repetition_penalty': 1.1}}
(APIServer pid=31227) INFO 03-13 00:58:08 [omni.py:338] [AsyncOrchestrator] Waiting for 3 stages to initialize (timeout: 600s)
/home/t00791201/scripts/.venv/lib/python3.12/site-packages/pydub/utils.py:170: RuntimeWarning: Couldn't find ffmpeg or avconv - defaulting to ffmpeg, but may not work
  warn("Couldn't find ffmpeg or avconv - defaulting to ffmpeg, but may not work", RuntimeWarning)
/home/t00791201/scripts/.venv/lib/python3.12/site-packages/pydub/utils.py:170: RuntimeWarning: Couldn't find ffmpeg or avconv - defaulting to ffmpeg, but may not work
  warn("Couldn't find ffmpeg or avconv - defaulting to ffmpeg, but may not work", RuntimeWarning)
/home/t00791201/scripts/.venv/lib/python3.12/site-packages/pydub/utils.py:170: RuntimeWarning: Couldn't find ffmpeg or avconv - defaulting to ffmpeg, but may not work
  warn("Couldn't find ffmpeg or avconv - defaulting to ffmpeg, but may not work", RuntimeWarning)
[Stage-0] INFO 03-13 00:58:33 [initialization.py:288] [Stage-0] Initializing OmniConnectors with config keys: ['to_stage_1']
The argument `trust_remote_code` is to be used with Auto classes. It has no effect here and is ignored.
The argument `trust_remote_code` is to be used with Auto classes. It has no effect here and is ignored.
Unrecognized keys in `rope_scaling` for 'rope_type'='default': {'mrope_section'}
[Stage-1] INFO 03-13 00:58:33 [initialization.py:288] [Stage-1] Initializing OmniConnectors with config keys: ['from_stage_0']
[Stage-1] INFO 03-13 00:58:33 [factory.py:46] Created connector: SharedMemoryConnector
[Stage-1] INFO 03-13 00:58:33 [initialization.py:60] Created connector for 0 -> 1: SharedMemoryConnector
[Stage-0] INFO 03-13 00:58:33 [model.py:541] Resolved architecture: Qwen2_5OmniModel
[Stage-0] INFO 03-13 00:58:33 [model.py:1561] Using max model len 32768
The argument `trust_remote_code` is to be used with Auto classes. It has no effect here and is ignored.
Unrecognized keys in `rope_scaling` for 'rope_type'='default': {'mrope_section'}
The argument `trust_remote_code` is to be used with Auto classes. It has no effect here and is ignored.
The argument `trust_remote_code` is to be used with Auto classes. It has no effect here and is ignored.
Unrecognized keys in `rope_scaling` for 'rope_type'='default': {'mrope_section'}
[Stage-1] INFO 03-13 00:58:33 [model.py:541] Resolved architecture: Qwen2_5OmniModel
[Stage-1] INFO 03-13 00:58:33 [model.py:1561] Using max model len 32768
The argument `trust_remote_code` is to be used with Auto classes. It has no effect here and is ignored.
Unrecognized keys in `rope_scaling` for 'rope_type'='default': {'mrope_section'}
[Stage-2] INFO 03-13 00:58:33 [initialization.py:288] [Stage-2] Initializing OmniConnectors with config keys: ['from_stage_1']
[Stage-2] INFO 03-13 00:58:33 [factory.py:46] Created connector: SharedMemoryConnector
[Stage-2] INFO 03-13 00:58:33 [initialization.py:60] Created connector for 1 -> 2: SharedMemoryConnector
[Stage-0] INFO 03-13 00:59:01 [model.py:222] Resolved architecture: Qwen2_5OmniForConditionalGeneration
[Stage-0] INFO 03-13 00:59:01 [model.py:1561] Using max model len 32768
[Stage-0] INFO 03-13 00:59:01 [scheduler.py:226] Chunked prefill is enabled with max_num_batched_tokens=32768.
[Stage-0] INFO 03-13 00:59:01 [vllm.py:624] Asynchronous scheduling is enabled.
[Stage-0] WARNING 03-13 00:59:01 [vllm.py:662] Enforce eager set, overriding optimization level to -O0
[Stage-0] INFO 03-13 00:59:01 [vllm.py:762] Cudagraph is disabled under eager mode
[Stage-1] INFO 03-13 00:59:03 [model.py:222] Resolved architecture: Qwen2_5OmniForConditionalGeneration
[Stage-1] INFO 03-13 00:59:03 [model.py:1561] Using max model len 32768
[Stage-1] INFO 03-13 00:59:03 [scheduler.py:226] Chunked prefill is enabled with max_num_batched_tokens=32768.
[Stage-1] INFO 03-13 00:59:03 [vllm.py:624] Asynchronous scheduling is enabled.
[Stage-1] WARNING 03-13 00:59:03 [vllm.py:662] Enforce eager set, overriding optimization level to -O0
[Stage-1] INFO 03-13 00:59:03 [vllm.py:762] Cudagraph is disabled under eager mode
/home/t00791201/scripts/.venv/lib/python3.12/site-packages/pydub/utils.py:170: RuntimeWarning: Couldn't find ffmpeg or avconv - defaulting to ffmpeg, but may not work
  warn("Couldn't find ffmpeg or avconv - defaulting to ffmpeg, but may not work", RuntimeWarning)
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 00:59:29 [core.py:96] Initializing a V1 LLM engine (v0.15.0) with config: model='/home/models/Qwen/Qwen2.5-Omni-7B', speculative_config=None, tokenizer='/home/models/Qwen/Qwen2.5-Omni-7B', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=True, dtype=torch.bfloat16, max_seq_len=32768, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=1, disable_custom_all_reduce=False, quantization=None, enforce_eager=True, enable_return_routed_experts=False, kv_cache_dtype=auto, device_config=cuda, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_fallback=False, disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False, enable_mfu_metrics=False, enable_mm_processor_stats=False, enable_logging_iteration_details=False), seed=0, served_model_name=/home/models/Qwen/Qwen2.5-Omni-7B, enable_prefix_caching=False, enable_chunked_prefill=True, pooler_config=None, compilation_config={'level': None, 'mode': <CompilationMode.NONE: 0>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'inductor', 'custom_ops': ['all'], 'splitting_ops': [], 'compile_mm_encoder': False, 'compile_sizes': [], 'compile_ranges_split_points': [32768], 'inductor_compile_config': {'enable_auto_functionalized_v2': False, 'combo_kernels': True, 'benchmark_combo_kernel': True}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.NONE: 0>, 'cudagraph_num_of_warmups': 0, 'cudagraph_capture_sizes': [], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': False, 'fuse_act_quant': False, 'fuse_attn_quant': False, 'eliminate_noops': False, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False}, 'max_cudagraph_capture_size': 0, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False, 'assume_32_bit_indexing': True}, 'local_cache_dir': None}
/home/t00791201/scripts/.venv/lib/python3.12/site-packages/pydub/utils.py:170: RuntimeWarning: Couldn't find ffmpeg or avconv - defaulting to ffmpeg, but may not work
  warn("Couldn't find ffmpeg or avconv - defaulting to ffmpeg, but may not work", RuntimeWarning)
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 00:59:34 [core.py:96] Initializing a V1 LLM engine (v0.15.0) with config: model='/home/models/Qwen/Qwen2.5-Omni-7B', speculative_config=None, tokenizer='/home/models/Qwen/Qwen2.5-Omni-7B', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=True, dtype=torch.bfloat16, max_seq_len=32768, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=1, disable_custom_all_reduce=False, quantization=None, enforce_eager=True, enable_return_routed_experts=False, kv_cache_dtype=auto, device_config=cuda, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_fallback=False, disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False, enable_mfu_metrics=False, enable_mm_processor_stats=False, enable_logging_iteration_details=False), seed=0, served_model_name=/home/models/Qwen/Qwen2.5-Omni-7B, enable_prefix_caching=False, enable_chunked_prefill=True, pooler_config=None, compilation_config={'level': None, 'mode': <CompilationMode.NONE: 0>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'inductor', 'custom_ops': ['all'], 'splitting_ops': [], 'compile_mm_encoder': False, 'compile_sizes': [], 'compile_ranges_split_points': [32768], 'inductor_compile_config': {'enable_auto_functionalized_v2': False, 'combo_kernels': True, 'benchmark_combo_kernel': True}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.NONE: 0>, 'cudagraph_num_of_warmups': 0, 'cudagraph_capture_sizes': [], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': False, 'fuse_act_quant': False, 'fuse_attn_quant': False, 'eliminate_noops': False, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False}, 'max_cudagraph_capture_size': 0, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False, 'assume_32_bit_indexing': True}, 'local_cache_dir': None}
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 00:59:37 [parallel_state.py:1212] world_size=1 rank=0 local_rank=0 distributed_init_method=tcp://10.90.67.80:37391 backend=nccl
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 00:59:39 [parallel_state.py:1212] world_size=1 rank=0 local_rank=0 distributed_init_method=tcp://10.90.67.80:32837 backend=nccl
[rank0]:[W313 00:59:47.140968904 ProcessGroupGloo.cpp:516] Warning: Unable to resolve hostname to a (local) address. Using the loopback address as fallback. Manually set the network interface to bind to with GLOO_SOCKET_IFNAME. (function operator())
[rank0]:[W313 00:59:49.307443681 ProcessGroupGloo.cpp:516] Warning: Unable to resolve hostname to a (local) address. Using the loopback address as fallback. Manually set the network interface to bind to with GLOO_SOCKET_IFNAME. (function operator())
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 01:00:37 [parallel_state.py:1423] rank 0 in world size 1 is assigned as DP rank 0, PP rank 0, PCP rank 0, TP rank 0, EP rank N/A
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 01:00:39 [parallel_state.py:1423] rank 0 in world size 1 is assigned as DP rank 0, PP rank 0, PCP rank 0, TP rank 0, EP rank N/A
(EngineCore_DP0 pid=32882) The image processor of type `Qwen2VLImageProcessor` is now loaded as a fast processor by default, even if the model checkpoint was saved with a slow processor. This is a breaking change and may produce slightly different outputs. To continue using the slow processor, instantiate this class with `use_fast=False`. Note that this behavior will be extended to all models in a future release.
(EngineCore_DP0 pid=32948) The image processor of type `Qwen2VLImageProcessor` is now loaded as a fast processor by default, even if the model checkpoint was saved with a slow processor. This is a breaking change and may produce slightly different outputs. To continue using the slow processor, instantiate this class with `use_fast=False`. Note that this behavior will be extended to all models in a future release.
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 01:00:44 [gpu_model_runner.py:4021] Starting to load model /home/models/Qwen/Qwen2.5-Omni-7B...
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 01:00:45 [vllm.py:624] Asynchronous scheduling is enabled.
(EngineCore_DP0 pid=32882) [Stage-0] WARNING 03-13 01:00:45 [vllm.py:669] Inductor compilation was disabled by user settings, optimizations settings that are only active during inductor compilation will be ignored.
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 01:00:45 [vllm.py:762] Cudagraph is disabled under eager mode
(EngineCore_DP0 pid=32882) [Stage-0] WARNING 03-13 01:00:45 [qwen2_5_omni_thinker.py:272] flash_attn is not available, the model may not yield the exactly same result as the transformers implementation in the audio tower part.
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 01:00:45 [gpu_model_runner.py:4021] Starting to load model /home/models/Qwen/Qwen2.5-Omni-7B...
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 01:00:46 [vllm.py:624] Asynchronous scheduling is enabled.
(EngineCore_DP0 pid=32948) [Stage-1] WARNING 03-13 01:00:46 [vllm.py:669] Inductor compilation was disabled by user settings, optimizations settings that are only active during inductor compilation will be ignored.
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 01:00:46 [vllm.py:762] Cudagraph is disabled under eager mode
(EngineCore_DP0 pid=32948) [Stage-1] WARNING 03-13 01:00:46 [vllm.py:669] Inductor compilation was disabled by user settings, optimizations settings that are only active during inductor compilation will be ignored.
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 01:00:46 [vllm.py:762] Cudagraph is disabled under eager mode
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 01:00:49 [cuda.py:364] Using FLASH_ATTN attention backend out of potential backends: ('FLASH_ATTN', 'FLASHINFER', 'TRITON_ATTN', 'FLEX_ATTENTION')
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 01:00:50 [mm_encoder_attention.py:77] Using AttentionBackendEnum.FLASH_ATTN for MMEncoderAttention.
(EngineCore_DP0 pid=32882) [Stage-0] WARNING 03-13 01:00:54 [vllm.py:669] Inductor compilation was disabled by user settings, optimizations settings that are only active during inductor compilation will be ignored.
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 01:00:54 [vllm.py:762] Cudagraph is disabled under eager mode
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 01:00:54 [cuda.py:364] Using FLASH_ATTN attention backend out of potential backends: ('FLASH_ATTN', 'FLASHINFER', 'TRITON_ATTN', 'FLEX_ATTENTION')
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 01:00:54 [mm_encoder_attention.py:77] Using AttentionBackendEnum.FLASH_ATTN for MMEncoderAttention.
Loading safetensors checkpoint shards:   0% Completed | 0/5 [00:00<?, ?it/s]
Loading safetensors checkpoint shards: 100% Completed | 5/5 [00:00<00:00, 85.50it/s]
(EngineCore_DP0 pid=32882) 
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 01:00:58 [default_loader.py:291] Loading weights took 2.12 seconds
Loading safetensors checkpoint shards:   0% Completed | 0/5 [00:00<?, ?it/s]
Loading safetensors checkpoint shards: 100% Completed | 5/5 [00:00<00:00, 90.67it/s]
(EngineCore_DP0 pid=32948) 
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 01:00:59 [gpu_model_runner.py:4118] Model loading took 16.74 GiB memory and 13.802825 seconds
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 01:01:00 [gpu_model_runner.py:4946] Encoder cache will be initialized with a budget of 32768 tokens, and profiled with 1 video items of the maximum feature size.
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 01:01:11 [gpu_worker.py:356] Available KV cache memory: 42.42 GiB
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 01:01:11 [kv_cache_utils.py:1307] GPU KV cache size: 794,304 tokens
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 01:01:11 [kv_cache_utils.py:1312] Maximum concurrency for 32,768 tokens per request: 24.24x
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 01:01:13 [core.py:272] init engine (profile, create kv cache, warmup model) took 13.44 seconds
(EngineCore_DP0 pid=32882) [Stage-0] WARNING 03-13 01:01:13 [scheduler.py:168] Using custom scheduler class vllm_omni.core.sched.omni_ar_scheduler.OmniARScheduler. This scheduler interface is not public and compatibility may not be maintained.
(EngineCore_DP0 pid=32882) [Stage-0] WARNING 03-13 01:01:13 [vllm.py:669] Inductor compilation was disabled by user settings, optimizations settings that are only active during inductor compilation will be ignored.
(EngineCore_DP0 pid=32882) [Stage-0] INFO 03-13 01:01:13 [vllm.py:762] Cudagraph is disabled under eager mode
The argument `trust_remote_code` is to be used with Auto classes. It has no effect here and is ignored.
The argument `trust_remote_code` is to be used with Auto classes. It has no effect here and is ignored.
Unrecognized keys in `rope_scaling` for 'rope_type'='default': {'mrope_section'}
[Stage-2] INFO 03-13 01:01:13 [model.py:541] Resolved architecture: Qwen2_5OmniModel
[Stage-2] INFO 03-13 01:01:13 [model.py:1561] Using max model len 32768
The argument `trust_remote_code` is to be used with Auto classes. It has no effect here and is ignored.
Unrecognized keys in `rope_scaling` for 'rope_type'='default': {'mrope_section'}
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 01:01:13 [qwen2_5_omni_talker.py:196] [Model Loaded] name=Qwen2_5OmniTalkerForConditionalGeneration, success=True, size=5087.96 MB, device=cuda:0
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 01:01:13 [default_loader.py:291] Loading weights took 14.46 seconds
(APIServer pid=31227) INFO 03-13 01:01:14 [omni.py:331] [AsyncOrchestrator] Stage-0 reported ready
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 01:01:14 [gpu_model_runner.py:4118] Model loading took 6.03 GiB memory and 27.591746 seconds
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 01:01:14 [gpu_model_runner.py:4946] Encoder cache will be initialized with a budget of 32768 tokens, and profiled with 1 video items of the maximum feature size.
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 01:01:24 [gpu_worker.py:356] Available KV cache memory: 53.56 GiB
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 01:01:24 [kv_cache_utils.py:1307] GPU KV cache size: 1,170,096 tokens
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 01:01:24 [kv_cache_utils.py:1312] Maximum concurrency for 32,768 tokens per request: 35.71x
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 01:01:24 [core.py:272] init engine (profile, create kv cache, warmup model) took 9.79 seconds
(EngineCore_DP0 pid=32948) [Stage-1] WARNING 03-13 01:01:24 [scheduler.py:168] Using custom scheduler class vllm_omni.core.sched.omni_ar_scheduler.OmniARScheduler. This scheduler interface is not public and compatibility may not be maintained.
(EngineCore_DP0 pid=32948) [Stage-1] WARNING 03-13 01:01:24 [vllm.py:669] Inductor compilation was disabled by user settings, optimizations settings that are only active during inductor compilation will be ignored.
(EngineCore_DP0 pid=32948) [Stage-1] INFO 03-13 01:01:24 [vllm.py:762] Cudagraph is disabled under eager mode
(APIServer pid=31227) INFO 03-13 01:01:25 [omni.py:331] [AsyncOrchestrator] Stage-1 reported ready
[Stage-2] INFO 03-13 01:01:37 [model.py:222] Resolved architecture: Qwen2_5OmniForConditionalGeneration
[Stage-2] INFO 03-13 01:01:37 [model.py:1561] Using max model len 32768
[Stage-2] INFO 03-13 01:01:37 [scheduler.py:226] Chunked prefill is enabled with max_num_batched_tokens=32768.
[Stage-2] INFO 03-13 01:01:37 [vllm.py:624] Asynchronous scheduling is disabled.
[Stage-2] WARNING 03-13 01:01:37 [vllm.py:662] Enforce eager set, overriding optimization level to -O0
[Stage-2] INFO 03-13 01:01:37 [vllm.py:762] Cudagraph is disabled under eager mode
/home/t00791201/scripts/.venv/lib/python3.12/site-packages/pydub/utils.py:170: RuntimeWarning: Couldn't find ffmpeg or avconv - defaulting to ffmpeg, but may not work
  warn("Couldn't find ffmpeg or avconv - defaulting to ffmpeg, but may not work", RuntimeWarning)
(EngineCore_DP0 pid=34441) [Stage-2] INFO 03-13 01:02:00 [core.py:96] Initializing a V1 LLM engine (v0.15.0) with config: model='/home/models/Qwen/Qwen2.5-Omni-7B', speculative_config=None, tokenizer='/home/models/Qwen/Qwen2.5-Omni-7B', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=True, dtype=torch.bfloat16, max_seq_len=32768, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=1, disable_custom_all_reduce=False, quantization=None, enforce_eager=True, enable_return_routed_experts=False, kv_cache_dtype=auto, device_config=cuda, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_fallback=False, disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False, enable_mfu_metrics=False, enable_mm_processor_stats=False, enable_logging_iteration_details=False), seed=0, served_model_name=/home/models/Qwen/Qwen2.5-Omni-7B, enable_prefix_caching=False, enable_chunked_prefill=True, pooler_config=None, compilation_config={'level': None, 'mode': <CompilationMode.NONE: 0>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'inductor', 'custom_ops': ['all'], 'splitting_ops': [], 'compile_mm_encoder': False, 'compile_sizes': [], 'compile_ranges_split_points': [32768], 'inductor_compile_config': {'enable_auto_functionalized_v2': False, 'combo_kernels': True, 'benchmark_combo_kernel': True}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.NONE: 0>, 'cudagraph_num_of_warmups': 0, 'cudagraph_capture_sizes': [], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': False, 'fuse_act_quant': False, 'fuse_attn_quant': False, 'eliminate_noops': False, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False}, 'max_cudagraph_capture_size': 0, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False, 'assume_32_bit_indexing': True}, 'local_cache_dir': None}
(EngineCore_DP0 pid=34441) [Stage-2] INFO 03-13 01:02:06 [parallel_state.py:1212] world_size=1 rank=0 local_rank=0 distributed_init_method=tcp://10.90.67.80:58599 backend=nccl
[rank0]:[W313 01:02:16.174149434 ProcessGroupGloo.cpp:516] Warning: Unable to resolve hostname to a (local) address. Using the loopback address as fallback. Manually set the network interface to bind to with GLOO_SOCKET_IFNAME. (function operator())
(EngineCore_DP0 pid=34441) [Stage-2] INFO 03-13 01:03:06 [parallel_state.py:1423] rank 0 in world size 1 is assigned as DP rank 0, PP rank 0, PCP rank 0, TP rank 0, EP rank N/A
(EngineCore_DP0 pid=34441) The image processor of type `Qwen2VLImageProcessor` is now loaded as a fast processor by default, even if the model checkpoint was saved with a slow processor. This is a breaking change and may produce slightly different outputs. To continue using the slow processor, instantiate this class with `use_fast=False`. Note that this behavior will be extended to all models in a future release.
(EngineCore_DP0 pid=34441) [Stage-2] INFO 03-13 01:03:12 [gpu_model_runner.py:4021] Starting to load model /home/models/Qwen/Qwen2.5-Omni-7B...
(EngineCore_DP0 pid=34441) [Stage-2] INFO 03-13 01:03:12 [vllm.py:624] Asynchronous scheduling is disabled.
(EngineCore_DP0 pid=34441) [Stage-2] WARNING 03-13 01:03:12 [vllm.py:669] Inductor compilation was disabled by user settings, optimizations settings that are only active during inductor compilation will be ignored.
(EngineCore_DP0 pid=34441) [Stage-2] INFO 03-13 01:03:12 [vllm.py:762] Cudagraph is disabled under eager mode
(EngineCore_DP0 pid=34441) [Stage-2] WARNING 03-13 01:03:12 [vllm.py:669] Inductor compilation was disabled by user settings, optimizations settings that are only active during inductor compilation will be ignored.
(EngineCore_DP0 pid=34441) [Stage-2] INFO 03-13 01:03:12 [vllm.py:762] Cudagraph is disabled under eager mode
(EngineCore_DP0 pid=34441) [Stage-2] WARNING 03-13 01:03:12 [utils.py:59] Trying to guess the arguments for old-style model class <class 'vllm_omni.model_executor.models.qwen2_5_omni.qwen2_5_omni_token2wav.Qwen2_5OmniToken2WavModel'>
Loading safetensors checkpoint shards:   0% Completed | 0/5 [00:00<?, ?it/s]
Loading safetensors checkpoint shards: 100% Completed | 5/5 [00:00<00:00, 95.32it/s]
(EngineCore_DP0 pid=34441) 
(EngineCore_DP0 pid=34441) [Stage-2] INFO 03-13 01:03:21 [qwen2_5_omni_token2wav.py:1759] [Model Loaded] name=Qwen2_5OmniToken2WavForConditionalGenerationVLLM, success=True, size=1492.80 MB, device=cuda:0
(EngineCore_DP0 pid=34441) [Stage-2] INFO 03-13 01:03:21 [default_loader.py:291] Loading weights took 1.17 seconds
(EngineCore_DP0 pid=34441) [Stage-2] INFO 03-13 01:03:21 [gpu_model_runner.py:4118] Model loading took 1.46 GiB memory and 8.213895 seconds
(EngineCore_DP0 pid=34441) [Stage-2] INFO 03-13 01:03:21 [qwen2_5_omni.py:943] Currently, we do not use the chunked process, we only use the token2wav.process_chunk for the whole sequence. The stream mode will be implemented in the future.
(EngineCore_DP0 pid=34441) [Stage-2] WARNING 03-13 01:03:25 [gpu_generation_model_runner.py:416] Dummy sampler run is not implemented for generation model
(EngineCore_DP0 pid=34441) [Stage-2] INFO 03-13 01:03:25 [core.py:272] init engine (profile, create kv cache, warmup model) took 4.03 seconds
(EngineCore_DP0 pid=34441) [Stage-2] WARNING 03-13 01:03:25 [scheduler.py:168] Using custom scheduler class vllm_omni.core.sched.omni_generation_scheduler.OmniGenerationScheduler. This scheduler interface is not public and compatibility may not be maintained.
(EngineCore_DP0 pid=34441) [Stage-2] WARNING 03-13 01:03:25 [core.py:129] Disabling chunked prefill for model without KVCache
(EngineCore_DP0 pid=34441) [Stage-2] WARNING 03-13 01:03:26 [vllm.py:669] Inductor compilation was disabled by user settings, optimizations settings that are only active during inductor compilation will be ignored.
(EngineCore_DP0 pid=34441) [Stage-2] INFO 03-13 01:03:26 [vllm.py:762] Cudagraph is disabled under eager mode
(APIServer pid=31227) INFO 03-13 01:03:26 [omni.py:331] [AsyncOrchestrator] Stage-2 reported ready
(APIServer pid=31227) INFO 03-13 01:03:26 [omni.py:357] [AsyncOrchestrator] All stages initialized successfully
(APIServer pid=31227) INFO 03-13 01:03:27 [async_omni.py:210] [AsyncOrchestrator] Initialized input_processor, io_processor, and model_config from stage-0
(APIServer pid=31227) INFO 03-13 01:03:27 [api_server.py:427] Supported tasks: {'generate'}
(APIServer pid=31227) INFO 03-13 01:03:27 [api_server.py:489] Initialized io_processor for AsyncOmni
(APIServer pid=31227) INFO 03-13 01:03:27 [serving.py:177] Warming up chat template processing...
(APIServer pid=31227) The image processor of type `Qwen2VLImageProcessor` is now loaded as a fast processor by default, even if the model checkpoint was saved with a slow processor. This is a breaking change and may produce slightly different outputs. To continue using the slow processor, instantiate this class with `use_fast=False`. Note that this behavior will be extended to all models in a future release.
(APIServer pid=31227) INFO 03-13 01:03:28 [hf.py:310] Detected the chat template content format to be 'openai'. You can set `--chat-template-content-format` to override this.
(APIServer pid=31227) INFO 03-13 01:03:28 [serving.py:212] Chat template warmup completed in 918.6ms
(APIServer pid=31227) WARNING 03-13 01:03:28 [serving_speech.py:59] No speakers found in talker_config (checked spk_id and speaker_id)
(APIServer pid=31227) INFO 03-13 01:03:28 [serving_speech.py:45] Loaded 0 supported speakers: []
(APIServer pid=31227) INFO 03-13 01:03:28 [api_server.py:227] Starting vLLM API server 0 on http://0.0.0.0:8090
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:38] Available routes are:
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /openapi.json, Methods: HEAD, GET
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /docs, Methods: HEAD, GET
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /docs/oauth2-redirect, Methods: HEAD, GET
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /redoc, Methods: HEAD, GET
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /scale_elastic_ep, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /is_scaling_elastic_ep, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /tokenize, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /detokenize, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /inference/v1/generate, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /pause, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /resume, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /is_paused, Methods: GET
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /metrics, Methods: GET
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /health, Methods: GET
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/chat/completions/render, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/responses, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/responses/{response_id}, Methods: GET
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/responses/{response_id}/cancel, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/audio/transcriptions, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/audio/translations, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/completions, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/completions/render, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/messages, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /load, Methods: GET
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /version, Methods: GET
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /ping, Methods: GET
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /ping, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /invocations, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /classify, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/embeddings, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /score, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/score, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /rerank, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/rerank, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v2/rerank, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /pooling, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/chat/completions, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/audio/speech, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/audio/voices, Methods: GET
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /health, Methods: GET
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/models, Methods: GET
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/images/generations, Methods: POST
(APIServer pid=31227) INFO 03-13 01:03:28 [launcher.py:46] Route: /v1/images/edits, Methods: POST
(APIServer pid=31227) INFO:     Started server process [31227]
(APIServer pid=31227) INFO:     Waiting for application startup.
(APIServer pid=31227) INFO:     Application startup complete.