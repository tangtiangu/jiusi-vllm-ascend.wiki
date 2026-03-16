root@ttg_afd_13_p2p:/home/ttg_p2p/scripts/run_afd# ASCEND_RT_VISIBLE_DEVICES=4,5 vllm serve /home/ttg/DeepSeek-V2-Lite \
        --data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
        --port 8008 \
    --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
    --max-model-len 4096 \
        --additional-config '{"enable_force_load_balance": "True"}' \
    --afd-config '{"afd_connector":"camp2pconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29555"}'
INFO 03-16 16:21:15 [__init__.py:43] Available plugins for group vllm.platform_plugins:
INFO 03-16 16:21:15 [__init__.py:45] - ascend -> vllm_ascend:register
INFO 03-16 16:21:15 [__init__.py:48] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 03-16 16:21:15 [__init__.py:217] Platform plugin ascend is activated
INFO 03-16 16:21:15 [importing.py:44] Triton is installed but 0 active driver(s) found (expected 1). Disabling Triton to prevent runtime errors.
INFO 03-16 16:21:15 [importing.py:68] Triton not installed or not compatible; certain GPU-related functions will not be available.
INFO 03-16 16:21:19 [__init__.py:108] Registered model loader `<class 'vllm_ascend.model_loader.netloader.netloader.ModelNetLoaderElastic'>` with load format `netloader`
(APIServer pid=257451) INFO 03-16 16:21:19 [api_server.py:1351] vLLM API server version v0.13.0
(APIServer pid=257451) INFO 03-16 16:21:19 [utils.py:253] non-default args: {'model_tag': '/home/ttg/DeepSeek-V2-Lite', 'port': 8008, 'model': '/home/ttg/DeepSeek-V2-Lite', 'max_model_len': 4096, 'data_parallel_size': 2, 'enable_expert_parallel': True, 'max_num_batched_tokens': 20, 'max_num_seqs': 20, 'compilation_config': {'level': None, 'mode': None, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'vllm_ascend.compilation.compiler_interface.AscendCompiler', 'custom_ops': [], 'splitting_ops': None, 'compile_mm_encoder': False, 'compile_sizes': None, 'compile_ranges_split_points': None, 'inductor_compile_config': {'enable_auto_functionalized_v2': False}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.FULL_DECODE_ONLY: (2, 0)>, 'cudagraph_num_of_warmups': 0, 'cudagraph_capture_sizes': [20], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': None, 'pass_config': {}, 'max_cudagraph_capture_size': None, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False}, 'local_cache_dir': None}, 'additional_config': {'enable_force_load_balance': 'True'}, 'afd_config': AFDConfig(afd_connector='camp2pconnector', afd_role='attention', afd_port=29555, afd_host='127.0.0.1', num_afd_stages=1, num_attention_servers=1, num_ffn_servers=1, afd_server_rank=0, afd_extra_config={'afd_size': '2A2F'}, compute_gate_on_attention=True, multistream_info={'enable': 'False', 'core_num': '8'}, quant_mode=0)}
(APIServer pid=257451) `rope_scaling`'s factor field must be a float >= 1, got 40
(APIServer pid=257451) `rope_scaling`'s beta_fast field must be a float, got 32
(APIServer pid=257451) `rope_scaling`'s beta_slow field must be a float, got 1
(APIServer pid=257451) INFO 03-16 16:21:19 [model.py:514] Resolved architecture: DeepseekV2ForCausalLM
(APIServer pid=257451) INFO 03-16 16:21:19 [model.py:1661] Using max model len 4096
(APIServer pid=257451) INFO 03-16 16:21:19 [scheduler.py:230] Chunked prefill is enabled with max_num_batched_tokens=20.
(APIServer pid=257451) INFO 03-16 16:21:19 [ascend_config.py:55] Linear layer sharding enabled with config: None. Note: This feature works optimally with FLASHCOMM2 and DSA-CP enabled; using it without these features may result in significant performance degradation.
(APIServer pid=257451) INFO 03-16 16:21:19 [platform.py:279] FULL_DECODE_ONLY compilation enabled on NPU. use_inductor not supported - using only ACL Graph mode
(APIServer pid=257451) WARNING 03-16 16:21:19 [platform.py:296] 
(APIServer pid=257451) WARNING 03-16 16:21:19 [platform.py:296]             **********************************************************************************
(APIServer pid=257451) WARNING 03-16 16:21:19 [platform.py:296]             * WARNING: You have enabled the *full graph* feature.
(APIServer pid=257451) WARNING 03-16 16:21:19 [platform.py:296]             * This is an early experimental stage and may involve various unknown issues.
(APIServer pid=257451) WARNING 03-16 16:21:19 [platform.py:296]             * A known problem is that capturing too many batch sizes can lead to OOM
(APIServer pid=257451) WARNING 03-16 16:21:19 [platform.py:296]             * (Out of Memory) errors or inference hangs. If you encounter such issues,
(APIServer pid=257451) WARNING 03-16 16:21:19 [platform.py:296]             * consider reducing `gpu_memory_utilization` or manually specifying a smaller
(APIServer pid=257451) WARNING 03-16 16:21:19 [platform.py:296]             * batch size for graph capture.
(APIServer pid=257451) WARNING 03-16 16:21:19 [platform.py:296]             * For more details, please refer to:
(APIServer pid=257451) WARNING 03-16 16:21:19 [platform.py:296]             * https://docs.vllm.ai/en/stable/configuration/conserving_memory.html#reduce-cuda-graphs
(APIServer pid=257451) WARNING 03-16 16:21:19 [platform.py:296]             **********************************************************************************
(APIServer pid=257451) WARNING 03-16 16:21:19 [platform.py:296]             
(APIServer pid=257451) INFO 03-16 16:21:19 [utils.py:821] Started DP Coordinator process (PID: 257590)
INFO 03-16 16:21:22 [__init__.py:43] Available plugins for group vllm.platform_plugins:
INFO 03-16 16:21:22 [__init__.py:45] - ascend -> vllm_ascend:register
INFO 03-16 16:21:22 [__init__.py:48] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 03-16 16:21:22 [__init__.py:217] Platform plugin ascend is activated
INFO 03-16 16:21:22 [importing.py:44] Triton is installed but 0 active driver(s) found (expected 1). Disabling Triton to prevent runtime errors.
INFO 03-16 16:21:22 [importing.py:68] Triton not installed or not compatible; certain GPU-related functions will not be available.
INFO 03-16 16:21:22 [__init__.py:43] Available plugins for group vllm.platform_plugins:
INFO 03-16 16:21:22 [__init__.py:45] - ascend -> vllm_ascend:register
INFO 03-16 16:21:22 [__init__.py:48] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 03-16 16:21:22 [__init__.py:217] Platform plugin ascend is activated
INFO 03-16 16:21:22 [importing.py:44] Triton is installed but 0 active driver(s) found (expected 1). Disabling Triton to prevent runtime errors.
INFO 03-16 16:21:22 [importing.py:68] Triton not installed or not compatible; certain GPU-related functions will not be available.
INFO 03-16 16:21:22 [__init__.py:43] Available plugins for group vllm.platform_plugins:
INFO 03-16 16:21:22 [__init__.py:45] - ascend -> vllm_ascend:register
INFO 03-16 16:21:22 [__init__.py:48] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 03-16 16:21:22 [__init__.py:217] Platform plugin ascend is activated
INFO 03-16 16:21:22 [importing.py:44] Triton is installed but 0 active driver(s) found (expected 1). Disabling Triton to prevent runtime errors.
INFO 03-16 16:21:22 [importing.py:68] Triton not installed or not compatible; certain GPU-related functions will not be available.
[W316 16:21:25.834083403 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W316 16:21:25.834462546 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W316 16:21:25.880571485 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W316 16:21:25.880759061 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W316 16:21:25.881229042 ProcessGroupGloo.cpp:514] Warning: Unable to resolve hostname to a (local) address. Using the loopback address as fallback. Manually set the network interface to bind to with GLOO_SOCKET_IFNAME. (function operator())
[W316 16:21:25.885306454 ProcessGroupGloo.cpp:514] Warning: Unable to resolve hostname to a (local) address. Using the loopback address as fallback. Manually set the network interface to bind to with GLOO_SOCKET_IFNAME. (function operator())
(EngineCore_DP0 pid=257593) INFO 03-16 16:21:25 [__init__.py:108] Registered model loader `<class 'vllm_ascend.model_loader.netloader.netloader.ModelNetLoaderElastic'>` with load format `netloader`
(EngineCore_DP0 pid=257593) INFO 03-16 16:21:25 [core.py:93] Initializing a V1 LLM engine (vv0.13.0) with config: model='/home/ttg/DeepSeek-V2-Lite', speculative_config=None, tokenizer='/home/ttg/DeepSeek-V2-Lite', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.bfloat16, max_seq_len=4096, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=2, disable_custom_all_reduce=True, quantization=None, enforce_eager=False, kv_cache_dtype=auto, device_config=npu, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_fallback=False, disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False), seed=0, served_model_name=/home/ttg/DeepSeek-V2-Lite, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'level': None, 'mode': <CompilationMode.VLLM_COMPILE: 3>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'vllm_ascend.compilation.compiler_interface.AscendCompiler', 'custom_ops': ['all'], 'splitting_ops': [], 'compile_mm_encoder': False, 'compile_sizes': [], 'compile_ranges_split_points': [20], 'inductor_compile_config': {'enable_auto_functionalized_v2': False}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.FULL_DECODE_ONLY: (2, 0)>, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [20], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': True, 'fuse_act_quant': True, 'fuse_attn_quant': False, 'eliminate_noops': True, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False}, 'max_cudagraph_capture_size': 20, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False}, 'local_cache_dir': None}
(EngineCore_DP1 pid=257594) INFO 03-16 16:21:25 [__init__.py:108] Registered model loader `<class 'vllm_ascend.model_loader.netloader.netloader.ModelNetLoaderElastic'>` with load format `netloader`
(EngineCore_DP0 pid=257593) INFO 03-16 16:21:26 [ascend_config.py:55] Linear layer sharding enabled with config: None. Note: This feature works optimally with FLASHCOMM2 and DSA-CP enabled; using it without these features may result in significant performance degradation.
(EngineCore_DP1 pid=257594) INFO 03-16 16:21:26 [ascend_config.py:55] Linear layer sharding enabled with config: None. Note: This feature works optimally with FLASHCOMM2 and DSA-CP enabled; using it without these features may result in significant performance degradation.
(EngineCore_DP1 pid=257594) INFO 03-16 16:21:26 [parallel_state.py:1269] world_size=2 rank=1 local_rank=0 distributed_init_method=tcp://127.0.0.1:46643 backend=hccl
[W316 16:21:26.900343265 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
(EngineCore_DP0 pid=257593) INFO 03-16 16:21:27 [parallel_state.py:1269] world_size=2 rank=0 local_rank=0 distributed_init_method=tcp://127.0.0.1:46643 backend=hccl
[W316 16:21:27.050649371 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W316 16:21:27.050979925 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W316 16:21:27.350717003 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W316 16:21:27.351052007 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 1 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 0 is connected to 0 peer ranks. Expected number of connected peer ranks is : 0
[Gloo] Rank 1 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 1 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
(EngineCore_DP1 pid=257594) INFO 03-16 16:21:27 [parallel_state.py:1477] rank 1 in world size 2 is assigned as DP rank 1, PP rank 0, PCP rank 0, TP rank 0, EP rank 1
(EngineCore_DP0 pid=257593) INFO 03-16 16:21:27 [parallel_state.py:1477] rank 0 in world size 2 is assigned as DP rank 0, PP rank 0, PCP rank 0, TP rank 0, EP rank 0
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 1 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
(EngineCore_DP1 pid=257594) INFO 03-16 16:21:27 [factory.py:98] Loaded AFD connector plugin: ascend_afd_connector
(EngineCore_DP1 pid=257594) self.use_aclgraph in CAMP2PAFDConnector is True
(EngineCore_DP1 pid=257594) world_size = 4, world_rank = 3
[rank1]:[W316 16:21:27.541897917 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
(EngineCore_DP0 pid=257593) INFO 03-16 16:21:27 [factory.py:98] Loaded AFD connector plugin: ascend_afd_connector
(EngineCore_DP0 pid=257593) self.use_aclgraph in CAMP2PAFDConnector is True
(EngineCore_DP0 pid=257593) world_size = 4, world_rank = 2
[rank0]:[W316 16:21:27.557140356 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W316 16:21:28.137607637 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
(EngineCore_DP0 pid=257593) [2026-03-16 16:21:28] INFO CAMP2PAFDConnector.py:168: m2n connector initialized
[rank1]:[W316 16:21:28.138419511 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
(EngineCore_DP0 pid=257593) INFO 03-16 16:21:28 [gpu_model_runner.py:565] init afd_connector successfully
(EngineCore_DP1 pid=257594) [2026-03-16 16:21:28] INFO CAMP2PAFDConnector.py:168: m2n connector initialized
(EngineCore_DP1 pid=257594) INFO 03-16 16:21:28 [gpu_model_runner.py:565] init afd_connector successfully
(EngineCore_DP1 pid=257594) INFO 03-16 16:21:28 [model_runner_v1.py:2678] Starting to load model /home/ttg/DeepSeek-V2-Lite...
(EngineCore_DP0 pid=257593) INFO 03-16 16:21:28 [model_runner_v1.py:2678] Starting to load model /home/ttg/DeepSeek-V2-Lite...
(EngineCore_DP0 pid=257593) INFO 03-16 16:21:28 [compilation.py:862] Using OOT custom backend for compilation.
(EngineCore_DP1 pid=257594) INFO 03-16 16:21:28 [compilation.py:862] Using OOT custom backend for compilation.
Loading safetensors checkpoint shards:   0% Completed | 0/4 [00:00<?, ?it/s]
Loading safetensors checkpoint shards:  50% Completed | 2/4 [00:00<00:00, 15.88it/s]
Loading safetensors checkpoint shards: 100% Completed | 4/4 [00:00<00:00, 18.41it/s]
(EngineCore_DP0 pid=257593) 
(EngineCore_DP0 pid=257593) INFO 03-16 16:21:28 [default_loader.py:308] Loading weights took 0.22 seconds
(EngineCore_DP1 pid=257594) INFO 03-16 16:21:28 [default_loader.py:308] Loading weights took 0.23 seconds
(EngineCore_DP0 pid=257593) INFO 03-16 16:21:29 [model_runner_v1.py:2695] Loading model weights took 1.7700 GB
(EngineCore_DP1 pid=257594) INFO 03-16 16:21:29 [model_runner_v1.py:2695] Loading model weights took 1.7700 GB
(EngineCore_DP1 pid=257594) INFO 03-16 16:21:30 [model_runner_v1.py:2565] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=257593) INFO 03-16 16:21:30 [model_runner_v1.py:2565] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=257594) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP0 pid=257593) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP0 pid=257593) INFO 03-16 16:21:32 [model_runner_v1.py:2595] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP1 pid=257594) INFO 03-16 16:21:32 [model_runner_v1.py:2595] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 340, in determine_available_memory
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2665, in profile_run
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     super().profile_run()
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4577, in profile_run
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2597, in _dummy_run
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2239, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/compilation/acl_graph.py", line 114, in __call__
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     return self.runnable(*args, **kwargs)
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1882, in forward
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 526, in __call__
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     output = TorchCompileWithNoGuardsWrapper.__call__(self, *args, **kwargs)
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 218, in __call__
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     return self._call_with_optional_nvtx_range(
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 109, in _call_with_optional_nvtx_range
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     return callable_fn(*args, **kwargs)
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 745, in compile_wrapper
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     raise e.with_traceback(None) from e.__cause__  # User compiler error
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68] torch._dynamo.exc.Unsupported: Failed to trace builtin operator
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   Explanation: Dynamo does not know how to trace builtin operator `print` with argument types ['str'] (has_kwargs False)
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   Hint: Avoid calling builtin `print` with argument types ['str']. Consider using an equivalent alternative function/method to `print`.
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   Hint: If you are attempting to call a logging function (e.g. `print`), you can try adding it to `torch._dynamo.config.reorderable_logging_functions`.
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   Hint: Please report an issue to PyTorch.
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68] 
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   Developer debug context: builtin print [<class 'torch._dynamo.variables.constant.ConstantVariable'>] False
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68] 
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68] 
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68] from user code:
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]    File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1623, in forward_m2n
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     layer.compute_attn_output(positions, hidden_states, residual)
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1424, in compute_attn_output
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     topk_weights, topk_ids = afd_connector.select_experts(
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 218, in select_experts
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     return select_experts(
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/experts_selector.py", line 75, in select_experts
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68]     print(f"ttg is_support_npu_moe_gating_top_k: {is_support_npu_moe_gating_top_k}, use_grouped_topk: {use_grouped_topk}")
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68] 
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68] Set TORCHDYNAMO_VERBOSE=1 for the internal stack trace (please do this especially if you're reporting a bug to PyTorch). For even more developer context, set TORCH_LOGS="+dynamo"
(EngineCore_DP0 pid=257593) ERROR 03-16 16:21:32 [patch_core.py:68] 
(EngineCore_DP0 pid=257593) Process EngineCore_DP0:
(EngineCore_DP0 pid=257593) Traceback (most recent call last):
(EngineCore_DP0 pid=257593)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=257593)     self.run()
(EngineCore_DP0 pid=257593)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=257593)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP0 pid=257593)     raise e
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=257593)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=257593)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=257593)     super().__init__(
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=257593)     super().__init__(
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=257593)     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=257593)                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=257593)     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=257593)                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=257593)     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=257593)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=257593)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=257593)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=257593)     return func(*args, **kwargs)
(EngineCore_DP0 pid=257593)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=257593)     return func(*args, **kwargs)
(EngineCore_DP0 pid=257593)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 340, in determine_available_memory
(EngineCore_DP0 pid=257593)     self.model_runner.profile_run()
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2665, in profile_run
(EngineCore_DP0 pid=257593)     super().profile_run()
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4577, in profile_run
(EngineCore_DP0 pid=257593)     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=257593)                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=257593)     return func(*args, **kwargs)
(EngineCore_DP0 pid=257593)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2597, in _dummy_run
(EngineCore_DP0 pid=257593)     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=257593)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2239, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=257593)     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=257593)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/compilation/acl_graph.py", line 114, in __call__
(EngineCore_DP0 pid=257593)     return self.runnable(*args, **kwargs)
(EngineCore_DP0 pid=257593)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=257593)     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=257593)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=257593)     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=257593)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1882, in forward
(EngineCore_DP0 pid=257593)     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP0 pid=257593)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 526, in __call__
(EngineCore_DP0 pid=257593)     output = TorchCompileWithNoGuardsWrapper.__call__(self, *args, **kwargs)
(EngineCore_DP0 pid=257593)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 218, in __call__
(EngineCore_DP0 pid=257593)     return self._call_with_optional_nvtx_range(
(EngineCore_DP0 pid=257593)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 109, in _call_with_optional_nvtx_range
(EngineCore_DP0 pid=257593)     return callable_fn(*args, **kwargs)
(EngineCore_DP0 pid=257593)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 745, in compile_wrapper
(EngineCore_DP0 pid=257593)     raise e.with_traceback(None) from e.__cause__  # User compiler error
(EngineCore_DP0 pid=257593)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=257593) torch._dynamo.exc.Unsupported: Failed to trace builtin operator
(EngineCore_DP0 pid=257593)   Explanation: Dynamo does not know how to trace builtin operator `print` with argument types ['str'] (has_kwargs False)
(EngineCore_DP0 pid=257593)   Hint: Avoid calling builtin `print` with argument types ['str']. Consider using an equivalent alternative function/method to `print`.
(EngineCore_DP0 pid=257593)   Hint: If you are attempting to call a logging function (e.g. `print`), you can try adding it to `torch._dynamo.config.reorderable_logging_functions`.
(EngineCore_DP0 pid=257593)   Hint: Please report an issue to PyTorch.
(EngineCore_DP0 pid=257593) 
(EngineCore_DP0 pid=257593)   Developer debug context: builtin print [<class 'torch._dynamo.variables.constant.ConstantVariable'>] False
(EngineCore_DP0 pid=257593) 
(EngineCore_DP0 pid=257593) 
(EngineCore_DP0 pid=257593) from user code:
(EngineCore_DP0 pid=257593)    File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP0 pid=257593)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1623, in forward_m2n
(EngineCore_DP0 pid=257593)     layer.compute_attn_output(positions, hidden_states, residual)
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1424, in compute_attn_output
(EngineCore_DP0 pid=257593)     topk_weights, topk_ids = afd_connector.select_experts(
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 218, in select_experts
(EngineCore_DP0 pid=257593)     return select_experts(
(EngineCore_DP0 pid=257593)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/experts_selector.py", line 75, in select_experts
(EngineCore_DP0 pid=257593)     print(f"ttg is_support_npu_moe_gating_top_k: {is_support_npu_moe_gating_top_k}, use_grouped_topk: {use_grouped_topk}")
(EngineCore_DP0 pid=257593) 
(EngineCore_DP0 pid=257593) Set TORCHDYNAMO_VERBOSE=1 for the internal stack trace (please do this especially if you're reporting a bug to PyTorch). For even more developer context, set TORCH_LOGS="+dynamo"
(EngineCore_DP0 pid=257593) 
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 340, in determine_available_memory
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2665, in profile_run
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     super().profile_run()
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4577, in profile_run
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2597, in _dummy_run
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2239, in _generate_dummy_run_hidden_states
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/compilation/acl_graph.py", line 114, in __call__
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     return self.runnable(*args, **kwargs)
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     return self._call_impl(*args, **kwargs)
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     return forward_call(*args, **kwargs)
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1882, in forward
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 526, in __call__
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     output = TorchCompileWithNoGuardsWrapper.__call__(self, *args, **kwargs)
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 218, in __call__
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     return self._call_with_optional_nvtx_range(
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 109, in _call_with_optional_nvtx_range
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     return callable_fn(*args, **kwargs)
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 745, in compile_wrapper
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     raise e.with_traceback(None) from e.__cause__  # User compiler error
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68] torch._dynamo.exc.Unsupported: Failed to trace builtin operator
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   Explanation: Dynamo does not know how to trace builtin operator `print` with argument types ['str'] (has_kwargs False)
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   Hint: Avoid calling builtin `print` with argument types ['str']. Consider using an equivalent alternative function/method to `print`.
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   Hint: If you are attempting to call a logging function (e.g. `print`), you can try adding it to `torch._dynamo.config.reorderable_logging_functions`.
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   Hint: Please report an issue to PyTorch.
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68] 
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   Developer debug context: builtin print [<class 'torch._dynamo.variables.constant.ConstantVariable'>] False
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68] 
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68] 
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68] from user code:
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]    File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1623, in forward_m2n
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     layer.compute_attn_output(positions, hidden_states, residual)
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1424, in compute_attn_output
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     topk_weights, topk_ids = afd_connector.select_experts(
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 218, in select_experts
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     return select_experts(
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/experts_selector.py", line 75, in select_experts
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68]     print(f"ttg is_support_npu_moe_gating_top_k: {is_support_npu_moe_gating_top_k}, use_grouped_topk: {use_grouped_topk}")
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68] 
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68] Set TORCHDYNAMO_VERBOSE=1 for the internal stack trace (please do this especially if you're reporting a bug to PyTorch). For even more developer context, set TORCH_LOGS="+dynamo"
(EngineCore_DP1 pid=257594) ERROR 03-16 16:21:32 [patch_core.py:68] 
(EngineCore_DP1 pid=257594) Process EngineCore_DP1:
(EngineCore_DP1 pid=257594) Traceback (most recent call last):
(EngineCore_DP1 pid=257594)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP1 pid=257594)     self.run()
(EngineCore_DP1 pid=257594)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP1 pid=257594)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP1 pid=257594)     raise e
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=257594)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=257594)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=257594)     super().__init__(
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=257594)     super().__init__(
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP1 pid=257594)     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP1 pid=257594)                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP1 pid=257594)     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP1 pid=257594)                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP1 pid=257594)     return self.collective_rpc("determine_available_memory")
(EngineCore_DP1 pid=257594)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP1 pid=257594)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP1 pid=257594)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP1 pid=257594)     return func(*args, **kwargs)
(EngineCore_DP1 pid=257594)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=257594)     return func(*args, **kwargs)
(EngineCore_DP1 pid=257594)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 340, in determine_available_memory
(EngineCore_DP1 pid=257594)     self.model_runner.profile_run()
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2665, in profile_run
(EngineCore_DP1 pid=257594)     super().profile_run()
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4577, in profile_run
(EngineCore_DP1 pid=257594)     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP1 pid=257594)                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=257594)     return func(*args, **kwargs)
(EngineCore_DP1 pid=257594)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2597, in _dummy_run
(EngineCore_DP1 pid=257594)     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP1 pid=257594)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2239, in _generate_dummy_run_hidden_states
(EngineCore_DP1 pid=257594)     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP1 pid=257594)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/compilation/acl_graph.py", line 114, in __call__
(EngineCore_DP1 pid=257594)     return self.runnable(*args, **kwargs)
(EngineCore_DP1 pid=257594)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP1 pid=257594)     return self._call_impl(*args, **kwargs)
(EngineCore_DP1 pid=257594)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP1 pid=257594)     return forward_call(*args, **kwargs)
(EngineCore_DP1 pid=257594)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1882, in forward
(EngineCore_DP1 pid=257594)     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP1 pid=257594)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 526, in __call__
(EngineCore_DP1 pid=257594)     output = TorchCompileWithNoGuardsWrapper.__call__(self, *args, **kwargs)
(EngineCore_DP1 pid=257594)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 218, in __call__
(EngineCore_DP1 pid=257594)     return self._call_with_optional_nvtx_range(
(EngineCore_DP1 pid=257594)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 109, in _call_with_optional_nvtx_range
(EngineCore_DP1 pid=257594)     return callable_fn(*args, **kwargs)
(EngineCore_DP1 pid=257594)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 745, in compile_wrapper
(EngineCore_DP1 pid=257594)     raise e.with_traceback(None) from e.__cause__  # User compiler error
(EngineCore_DP1 pid=257594)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=257594) torch._dynamo.exc.Unsupported: Failed to trace builtin operator
(EngineCore_DP1 pid=257594)   Explanation: Dynamo does not know how to trace builtin operator `print` with argument types ['str'] (has_kwargs False)
(EngineCore_DP1 pid=257594)   Hint: Avoid calling builtin `print` with argument types ['str']. Consider using an equivalent alternative function/method to `print`.
(EngineCore_DP1 pid=257594)   Hint: If you are attempting to call a logging function (e.g. `print`), you can try adding it to `torch._dynamo.config.reorderable_logging_functions`.
(EngineCore_DP1 pid=257594)   Hint: Please report an issue to PyTorch.
(EngineCore_DP1 pid=257594) 
(EngineCore_DP1 pid=257594)   Developer debug context: builtin print [<class 'torch._dynamo.variables.constant.ConstantVariable'>] False
(EngineCore_DP1 pid=257594) 
(EngineCore_DP1 pid=257594) 
(EngineCore_DP1 pid=257594) from user code:
(EngineCore_DP1 pid=257594)    File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP1 pid=257594)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1623, in forward_m2n
(EngineCore_DP1 pid=257594)     layer.compute_attn_output(positions, hidden_states, residual)
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1424, in compute_attn_output
(EngineCore_DP1 pid=257594)     topk_weights, topk_ids = afd_connector.select_experts(
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 218, in select_experts
(EngineCore_DP1 pid=257594)     return select_experts(
(EngineCore_DP1 pid=257594)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/experts_selector.py", line 75, in select_experts
(EngineCore_DP1 pid=257594)     print(f"ttg is_support_npu_moe_gating_top_k: {is_support_npu_moe_gating_top_k}, use_grouped_topk: {use_grouped_topk}")
(EngineCore_DP1 pid=257594) 
(EngineCore_DP1 pid=257594) Set TORCHDYNAMO_VERBOSE=1 for the internal stack trace (please do this especially if you're reporting a bug to PyTorch). For even more developer context, set TORCH_LOGS="+dynamo"
(EngineCore_DP1 pid=257594) 
(APIServer pid=257451) Traceback (most recent call last):
(APIServer pid=257451)   File "/usr/local/python3.11.13/bin/vllm", line 7, in <module>
(APIServer pid=257451)     sys.exit(main())
(APIServer pid=257451)              ^^^^^^
(APIServer pid=257451)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/cli/main.py", line 75, in main
(APIServer pid=257451)     args.dispatch_function(args)
(APIServer pid=257451)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/cli/serve.py", line 60, in cmd
(APIServer pid=257451)     uvloop.run(run_server(args))
(APIServer pid=257451)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/uvloop/__init__.py", line 92, in run
(APIServer pid=257451)     return runner.run(wrapper())
(APIServer pid=257451)            ^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=257451)   File "/usr/local/python3.11.13/lib/python3.11/asyncio/runners.py", line 118, in run
(APIServer pid=257451)     return self._loop.run_until_complete(task)
(APIServer pid=257451)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=257451)   File "uvloop/loop.pyx", line 1518, in uvloop.loop.Loop.run_until_complete
(APIServer pid=257451)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/uvloop/__init__.py", line 48, in wrapper
(APIServer pid=257451)     return await main
(APIServer pid=257451)            ^^^^^^^^^^
(APIServer pid=257451)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/api_server.py", line 1398, in run_server
(APIServer pid=257451)     await run_server_worker(listen_address, sock, args, **uvicorn_kwargs)
(APIServer pid=257451)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/api_server.py", line 1416, in run_server_worker
(APIServer pid=257451)     async with build_async_engine_client(
(APIServer pid=257451)   File "/usr/local/python3.11.13/lib/python3.11/contextlib.py", line 210, in __aenter__
(APIServer pid=257451)     return await anext(self.gen)
(APIServer pid=257451)            ^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=257451)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/api_server.py", line 172, in build_async_engine_client
(APIServer pid=257451)     async with build_async_engine_client_from_engine_args(
(APIServer pid=257451)   File "/usr/local/python3.11.13/lib/python3.11/contextlib.py", line 210, in __aenter__
(APIServer pid=257451)     return await anext(self.gen)
(APIServer pid=257451)            ^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=257451)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/api_server.py", line 213, in build_async_engine_client_from_engine_args
(APIServer pid=257451)     async_llm = AsyncLLM.from_vllm_config(
(APIServer pid=257451)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=257451)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 215, in from_vllm_config
(APIServer pid=257451)     return cls(
(APIServer pid=257451)            ^^^^
(APIServer pid=257451)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 134, in __init__
(APIServer pid=257451)     self.engine_core = EngineCoreClient.make_async_mp_client(
(APIServer pid=257451)                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=257451)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 120, in make_async_mp_client
(APIServer pid=257451)     return DPLBAsyncMPClient(*client_args)
(APIServer pid=257451)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=257451)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 1192, in __init__
(APIServer pid=257451)     super().__init__(
(APIServer pid=257451)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 1033, in __init__
(APIServer pid=257451)     super().__init__(
(APIServer pid=257451)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 820, in __init__
(APIServer pid=257451)     super().__init__(
(APIServer pid=257451)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 477, in __init__
(APIServer pid=257451)     with launch_core_engines(vllm_config, executor_class, log_stats) as (
(APIServer pid=257451)   File "/usr/local/python3.11.13/lib/python3.11/contextlib.py", line 144, in __exit__
(APIServer pid=257451)     next(self.gen)
(APIServer pid=257451)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/utils.py", line 903, in launch_core_engines
(APIServer pid=257451)     wait_for_engine_startup(
(APIServer pid=257451)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/utils.py", line 962, in wait_for_engine_startup
(APIServer pid=257451)     raise RuntimeError(
(APIServer pid=257451) RuntimeError: Engine core initialization failed. See root cause above. Failed core proc(s): {}
(APIServer pid=257451) [ERROR] 2026-03-16-16:21:38 (PID:257451, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception
(APIServer pid=257451) sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute