root@ttg_afd_13_p2p:/home/ttg_p2p/scripts/run_afd# ASCEND_RT_VISIBLE_DEVICES=4,5 vllm serve /home/ttg/DeepSeek-V2-Lite \
        --data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
        --port 8008 \
        --enable-dbo \
        --ubatch-size 2 \
        --dbo-prefill-token-threshold 12 \
        --dbo-decode-token-threshold 2 \
    --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
    --max-model-len 4096 \
        --additional-config '{"enable_force_load_balance": "True"}' \
    --afd-config '{"afd_connector":"camp2pconnector", "afd_role": "attention", "num_afd_stages":"2","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29555"}'
INFO 03-16 19:34:20 [__init__.py:43] Available plugins for group vllm.platform_plugins:
INFO 03-16 19:34:20 [__init__.py:45] - ascend -> vllm_ascend:register
INFO 03-16 19:34:20 [__init__.py:48] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 03-16 19:34:20 [__init__.py:217] Platform plugin ascend is activated
INFO 03-16 19:34:20 [importing.py:44] Triton is installed but 0 active driver(s) found (expected 1). Disabling Triton to prevent runtime errors.
INFO 03-16 19:34:20 [importing.py:68] Triton not installed or not compatible; certain GPU-related functions will not be available.
INFO 03-16 19:34:24 [__init__.py:108] Registered model loader `<class 'vllm_ascend.model_loader.netloader.netloader.ModelNetLoaderElastic'>` with load format `netloader`
(APIServer pid=359147) INFO 03-16 19:34:24 [api_server.py:1351] vLLM API server version v0.13.0
(APIServer pid=359147) INFO 03-16 19:34:24 [utils.py:253] non-default args: {'model_tag': '/home/ttg/DeepSeek-V2-Lite', 'port': 8008, 'model': '/home/ttg/DeepSeek-V2-Lite', 'max_model_len': 4096, 'data_parallel_size': 2, 'enable_expert_parallel': True, 'enable_dbo': True, 'ubatch_size': 2, 'dbo_decode_token_threshold': 2, 'dbo_prefill_token_threshold': 12, 'max_num_batched_tokens': 20, 'max_num_seqs': 20, 'compilation_config': {'level': None, 'mode': None, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'vllm_ascend.compilation.compiler_interface.AscendCompiler', 'custom_ops': [], 'splitting_ops': None, 'compile_mm_encoder': False, 'compile_sizes': None, 'compile_ranges_split_points': None, 'inductor_compile_config': {'enable_auto_functionalized_v2': False}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.FULL_DECODE_ONLY: (2, 0)>, 'cudagraph_num_of_warmups': 0, 'cudagraph_capture_sizes': [20], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': None, 'pass_config': {}, 'max_cudagraph_capture_size': None, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False}, 'local_cache_dir': None}, 'additional_config': {'enable_force_load_balance': 'True'}, 'afd_config': AFDConfig(afd_connector='camp2pconnector', afd_role='attention', afd_port=29555, afd_host='127.0.0.1', num_afd_stages=2, num_attention_servers=1, num_ffn_servers=1, afd_server_rank=0, afd_extra_config={'afd_size': '2A2F'}, compute_gate_on_attention=True, multistream_info={'enable': 'False', 'core_num': '8'}, quant_mode=0)}
(APIServer pid=359147) `rope_scaling`'s factor field must be a float >= 1, got 40
(APIServer pid=359147) `rope_scaling`'s beta_fast field must be a float, got 32
(APIServer pid=359147) `rope_scaling`'s beta_slow field must be a float, got 1
(APIServer pid=359147) INFO 03-16 19:34:30 [model.py:514] Resolved architecture: DeepseekV2ForCausalLM
(APIServer pid=359147) INFO 03-16 19:34:30 [model.py:1661] Using max model len 4096
(APIServer pid=359147) INFO 03-16 19:34:30 [scheduler.py:230] Chunked prefill is enabled with max_num_batched_tokens=20.
(APIServer pid=359147) INFO 03-16 19:34:30 [ascend_config.py:55] Linear layer sharding enabled with config: None. Note: This feature works optimally with FLASHCOMM2 and DSA-CP enabled; using it without these features may result in significant performance degradation.
(APIServer pid=359147) INFO 03-16 19:34:30 [platform.py:279] FULL_DECODE_ONLY compilation enabled on NPU. use_inductor not supported - using only ACL Graph mode
(APIServer pid=359147) WARNING 03-16 19:34:30 [platform.py:296] 
(APIServer pid=359147) WARNING 03-16 19:34:30 [platform.py:296]             **********************************************************************************
(APIServer pid=359147) WARNING 03-16 19:34:30 [platform.py:296]             * WARNING: You have enabled the *full graph* feature.
(APIServer pid=359147) WARNING 03-16 19:34:30 [platform.py:296]             * This is an early experimental stage and may involve various unknown issues.
(APIServer pid=359147) WARNING 03-16 19:34:30 [platform.py:296]             * A known problem is that capturing too many batch sizes can lead to OOM
(APIServer pid=359147) WARNING 03-16 19:34:30 [platform.py:296]             * (Out of Memory) errors or inference hangs. If you encounter such issues,
(APIServer pid=359147) WARNING 03-16 19:34:30 [platform.py:296]             * consider reducing `gpu_memory_utilization` or manually specifying a smaller
(APIServer pid=359147) WARNING 03-16 19:34:30 [platform.py:296]             * batch size for graph capture.
(APIServer pid=359147) WARNING 03-16 19:34:30 [platform.py:296]             * For more details, please refer to:
(APIServer pid=359147) WARNING 03-16 19:34:30 [platform.py:296]             * https://docs.vllm.ai/en/stable/configuration/conserving_memory.html#reduce-cuda-graphs
(APIServer pid=359147) WARNING 03-16 19:34:30 [platform.py:296]             **********************************************************************************
(APIServer pid=359147) WARNING 03-16 19:34:30 [platform.py:296]             
(APIServer pid=359147) WARNING 03-16 19:34:30 [vllm.py:896] Disabling cascade attention when DBO is enabled.
(APIServer pid=359147) INFO 03-16 19:34:30 [utils.py:821] Started DP Coordinator process (PID: 359553)
INFO 03-16 19:34:33 [__init__.py:43] Available plugins for group vllm.platform_plugins:
INFO 03-16 19:34:33 [__init__.py:45] - ascend -> vllm_ascend:register
INFO 03-16 19:34:33 [__init__.py:48] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 03-16 19:34:33 [__init__.py:217] Platform plugin ascend is activated
INFO 03-16 19:34:33 [importing.py:44] Triton is installed but 0 active driver(s) found (expected 1). Disabling Triton to prevent runtime errors.
INFO 03-16 19:34:33 [importing.py:68] Triton not installed or not compatible; certain GPU-related functions will not be available.
INFO 03-16 19:34:33 [__init__.py:43] Available plugins for group vllm.platform_plugins:
INFO 03-16 19:34:33 [__init__.py:45] - ascend -> vllm_ascend:register
INFO 03-16 19:34:33 [__init__.py:48] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 03-16 19:34:33 [__init__.py:43] Available plugins for group vllm.platform_plugins:
INFO 03-16 19:34:33 [__init__.py:45] - ascend -> vllm_ascend:register
INFO 03-16 19:34:33 [__init__.py:48] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 03-16 19:34:33 [__init__.py:217] Platform plugin ascend is activated
INFO 03-16 19:34:33 [__init__.py:217] Platform plugin ascend is activated
INFO 03-16 19:34:33 [importing.py:44] Triton is installed but 0 active driver(s) found (expected 1). Disabling Triton to prevent runtime errors.
INFO 03-16 19:34:33 [importing.py:68] Triton not installed or not compatible; certain GPU-related functions will not be available.
INFO 03-16 19:34:33 [importing.py:44] Triton is installed but 0 active driver(s) found (expected 1). Disabling Triton to prevent runtime errors.
INFO 03-16 19:34:33 [importing.py:68] Triton not installed or not compatible; certain GPU-related functions will not be available.
[W316 19:34:36.960858819 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W316 19:34:36.961177513 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W316 19:34:37.092446443 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W316 19:34:37.092672539 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W316 19:34:37.093168189 ProcessGroupGloo.cpp:514] Warning: Unable to resolve hostname to a (local) address. Using the loopback address as fallback. Manually set the network interface to bind to with GLOO_SOCKET_IFNAME. (function operator())
[W316 19:34:37.103151999 ProcessGroupGloo.cpp:514] Warning: Unable to resolve hostname to a (local) address. Using the loopback address as fallback. Manually set the network interface to bind to with GLOO_SOCKET_IFNAME. (function operator())
(EngineCore_DP1 pid=359557) INFO 03-16 19:34:37 [__init__.py:108] Registered model loader `<class 'vllm_ascend.model_loader.netloader.netloader.ModelNetLoaderElastic'>` with load format `netloader`
(EngineCore_DP0 pid=359556) INFO 03-16 19:34:37 [__init__.py:108] Registered model loader `<class 'vllm_ascend.model_loader.netloader.netloader.ModelNetLoaderElastic'>` with load format `netloader`
(EngineCore_DP0 pid=359556) INFO 03-16 19:34:37 [core.py:93] Initializing a V1 LLM engine (vv0.13.0) with config: model='/home/ttg/DeepSeek-V2-Lite', speculative_config=None, tokenizer='/home/ttg/DeepSeek-V2-Lite', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.bfloat16, max_seq_len=4096, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=2, disable_custom_all_reduce=True, quantization=None, enforce_eager=False, kv_cache_dtype=auto, device_config=npu, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_fallback=False, disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False), seed=0, served_model_name=/home/ttg/DeepSeek-V2-Lite, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'level': None, 'mode': <CompilationMode.VLLM_COMPILE: 3>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'vllm_ascend.compilation.compiler_interface.AscendCompiler', 'custom_ops': ['all'], 'splitting_ops': [], 'compile_mm_encoder': False, 'compile_sizes': [], 'compile_ranges_split_points': [20], 'inductor_compile_config': {'enable_auto_functionalized_v2': False}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.FULL_DECODE_ONLY: (2, 0)>, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [20], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': True, 'fuse_act_quant': True, 'fuse_attn_quant': False, 'eliminate_noops': True, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False}, 'max_cudagraph_capture_size': 20, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False}, 'local_cache_dir': None}
(EngineCore_DP0 pid=359556) INFO 03-16 19:34:37 [ascend_config.py:55] Linear layer sharding enabled with config: None. Note: This feature works optimally with FLASHCOMM2 and DSA-CP enabled; using it without these features may result in significant performance degradation.
(EngineCore_DP1 pid=359557) INFO 03-16 19:34:37 [ascend_config.py:55] Linear layer sharding enabled with config: None. Note: This feature works optimally with FLASHCOMM2 and DSA-CP enabled; using it without these features may result in significant performance degradation.
(EngineCore_DP0 pid=359556) INFO 03-16 19:34:38 [parallel_state.py:1269] world_size=2 rank=0 local_rank=0 distributed_init_method=tcp://127.0.0.1:46893 backend=hccl
(EngineCore_DP1 pid=359557) INFO 03-16 19:34:38 [parallel_state.py:1269] world_size=2 rank=1 local_rank=0 distributed_init_method=tcp://127.0.0.1:46893 backend=hccl
[W316 19:34:38.118619191 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W316 19:34:38.126566719 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W316 19:34:38.126926012 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W316 19:34:38.534925511 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W316 19:34:38.535205175 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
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
[Gloo] Rank 1 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
(EngineCore_DP1 pid=359557) INFO 03-16 19:34:38 [parallel_state.py:1477] rank 1 in world size 2 is assigned as DP rank 1, PP rank 0, PCP rank 0, TP rank 0, EP rank 1
(EngineCore_DP0 pid=359556) INFO 03-16 19:34:38 [parallel_state.py:1477] rank 0 in world size 2 is assigned as DP rank 0, PP rank 0, PCP rank 0, TP rank 0, EP rank 0
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 1 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
(EngineCore_DP1 pid=359557) INFO 03-16 19:34:38 [factory.py:98] Loaded AFD connector plugin: ascend_afd_connector
(EngineCore_DP1 pid=359557) self.use_aclgraph in CAMP2PAFDConnector is True
(EngineCore_DP1 pid=359557) world_size = 4, world_rank = 3
[rank1]:[W316 19:34:38.730830905 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
(EngineCore_DP0 pid=359556) INFO 03-16 19:34:38 [factory.py:98] Loaded AFD connector plugin: ascend_afd_connector
(EngineCore_DP0 pid=359556) self.use_aclgraph in CAMP2PAFDConnector is True
(EngineCore_DP0 pid=359556) world_size = 4, world_rank = 2
[rank0]:[W316 19:34:38.742935073 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank1]:[W316 19:34:39.311176018 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W316 19:34:39.358286127 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W316 19:34:39.937617769 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank1]:[W316 19:34:39.951644281 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W316 19:34:40.163894712 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
(EngineCore_DP0 pid=359556) [2026-03-16 19:34:40] INFO CAMP2PAFDConnector.py:168: m2n connector initialized
(EngineCore_DP0 pid=359556) INFO 03-16 19:34:40 [gpu_model_runner.py:565] init afd_connector successfully
[rank1]:[W316 19:34:40.183667514 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
(EngineCore_DP1 pid=359557) [2026-03-16 19:34:40] INFO CAMP2PAFDConnector.py:168: m2n connector initialized
(EngineCore_DP1 pid=359557) INFO 03-16 19:34:40 [gpu_model_runner.py:565] init afd_connector successfully
(EngineCore_DP0 pid=359556) INFO 03-16 19:34:40 [model_runner_v1.py:2678] Starting to load model /home/ttg/DeepSeek-V2-Lite...
(EngineCore_DP1 pid=359557) INFO 03-16 19:34:40 [model_runner_v1.py:2678] Starting to load model /home/ttg/DeepSeek-V2-Lite...
(EngineCore_DP0 pid=359556) INFO 03-16 19:34:40 [compilation.py:862] Using OOT custom backend for compilation.
(EngineCore_DP1 pid=359557) INFO 03-16 19:34:40 [compilation.py:862] Using OOT custom backend for compilation.
Loading safetensors checkpoint shards:   0% Completed | 0/4 [00:00<?, ?it/s]
Loading safetensors checkpoint shards:  50% Completed | 2/4 [00:00<00:00, 14.90it/s]
Loading safetensors checkpoint shards: 100% Completed | 4/4 [00:00<00:00, 17.21it/s]
(EngineCore_DP0 pid=359556) 
(EngineCore_DP0 pid=359556) INFO 03-16 19:34:41 [default_loader.py:308] Loading weights took 0.24 seconds
(EngineCore_DP1 pid=359557) INFO 03-16 19:34:41 [default_loader.py:308] Loading weights took 0.24 seconds
(EngineCore_DP0 pid=359556) INFO 03-16 19:34:42 [model_runner_v1.py:2695] Loading model weights took 1.7700 GB
(EngineCore_DP1 pid=359557) INFO 03-16 19:34:42 [model_runner_v1.py:2695] Loading model weights took 1.7700 GB
(EngineCore_DP0 pid=359556) INFO 03-16 19:34:42 [model_runner_v1.py:2565] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=359556) INFO 03-16 19:34:42 [model_runner_v1.py:2288] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=359557) INFO 03-16 19:34:42 [model_runner_v1.py:2565] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=359557) INFO 03-16 19:34:42 [model_runner_v1.py:2288] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=359556) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP1 pid=359557) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP0 pid=359556) INFO 03-16 19:34:45 [model_runner_v1.py:2595] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), 1: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP1 pid=359557) INFO 03-16 19:34:45 [model_runner_v1.py:2595] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), 1: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP0 pid=359556) Exception in thread Thread-2 (_ubatch_thread):
(EngineCore_DP0 pid=359556) Traceback (most recent call last):
(EngineCore_DP0 pid=359556)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=359556)     self.run()
(EngineCore_DP0 pid=359556)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=359556)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=359556)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=359556)     return func(*args, **kwargs)
(EngineCore_DP0 pid=359556)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 195, in _ubatch_thread
(EngineCore_DP0 pid=359556)     model_output = model(
(EngineCore_DP0 pid=359556)                    ^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 526, in __call__
(EngineCore_DP0 pid=359556)     output = TorchCompileWithNoGuardsWrapper.__call__(self, *args, **kwargs)
(EngineCore_DP0 pid=359556)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 218, in __call__
(EngineCore_DP0 pid=359556)     return self._call_with_optional_nvtx_range(
(EngineCore_DP0 pid=359556)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 109, in _call_with_optional_nvtx_range
(EngineCore_DP0 pid=359556)     return callable_fn(*args, **kwargs)
(EngineCore_DP0 pid=359556)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 745, in compile_wrapper
(EngineCore_DP0 pid=359556)     raise e.with_traceback(None) from e.__cause__  # User compiler error
(EngineCore_DP0 pid=359556)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) torch._dynamo.exc.Unsupported: Observed exception
(EngineCore_DP0 pid=359556)   Explanation: Dynamo found no exception handler at the top-level compiled function when encountering an exception. Exception will propagate outside the compiled region.
(EngineCore_DP0 pid=359556)   Hint: Dynamo has detected that tracing the code will result in an error when running in eager. Please double check that your code doesn't contain a similar error when actually running eager/uncompiled.
(EngineCore_DP0 pid=359556)   Hint: It may be possible to write Dynamo tracing rules for this code. Please report an issue to PyTorch if you encounter this graph break often and it is causing performance issues.
(EngineCore_DP0 pid=359556) 
(EngineCore_DP0 pid=359556)   Developer debug context: 
(EngineCore_DP0 pid=359556) 
(EngineCore_DP0 pid=359556) 
(EngineCore_DP0 pid=359556) from user code:
(EngineCore_DP0 pid=359556)    File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP0 pid=359556)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP0 pid=359556) 
(EngineCore_DP0 pid=359556) Set TORCHDYNAMO_VERBOSE=1 for the internal stack trace (please do this especially if you're reporting a bug to PyTorch). For even more developer context, set TORCH_LOGS="+dynamo"
(EngineCore_DP0 pid=359556) 
(EngineCore_DP0 pid=359556) Exception in thread Thread-3 (_ubatch_thread):
(EngineCore_DP0 pid=359556) Traceback (most recent call last):
(EngineCore_DP0 pid=359556)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=359556)     self.run()
(EngineCore_DP0 pid=359556)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=359556)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=359556)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=359556)     return func(*args, **kwargs)
(EngineCore_DP0 pid=359556)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 195, in _ubatch_thread
(EngineCore_DP0 pid=359556)     model_output = model(
(EngineCore_DP0 pid=359556)                    ^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 526, in __call__
(EngineCore_DP0 pid=359556)     output = TorchCompileWithNoGuardsWrapper.__call__(self, *args, **kwargs)
(EngineCore_DP0 pid=359556)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 218, in __call__
(EngineCore_DP0 pid=359556)     return self._call_with_optional_nvtx_range(
(EngineCore_DP0 pid=359556)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 109, in _call_with_optional_nvtx_range
(EngineCore_DP0 pid=359556)     return callable_fn(*args, **kwargs)
(EngineCore_DP0 pid=359556)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 745, in compile_wrapper
(EngineCore_DP0 pid=359556)     raise e.with_traceback(None) from e.__cause__  # User compiler error
(EngineCore_DP0 pid=359556)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) torch._dynamo.exc.Unsupported: Observed exception
(EngineCore_DP0 pid=359556)   Explanation: Dynamo found no exception handler at the top-level compiled function when encountering an exception. Exception will propagate outside the compiled region.
(EngineCore_DP0 pid=359556)   Hint: Dynamo has detected that tracing the code will result in an error when running in eager. Please double check that your code doesn't contain a similar error when actually running eager/uncompiled.
(EngineCore_DP0 pid=359556)   Hint: It may be possible to write Dynamo tracing rules for this code. Please report an issue to PyTorch if you encounter this graph break often and it is causing performance issues.
(EngineCore_DP0 pid=359556) 
(EngineCore_DP0 pid=359556)   Developer debug context: 
(EngineCore_DP0 pid=359556) 
(EngineCore_DP0 pid=359556) 
(EngineCore_DP0 pid=359556) from user code:
(EngineCore_DP0 pid=359556)    File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP0 pid=359556)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP0 pid=359556) 
(EngineCore_DP0 pid=359556) Set TORCHDYNAMO_VERBOSE=1 for the internal stack trace (please do this especially if you're reporting a bug to PyTorch). For even more developer context, set TORCH_LOGS="+dynamo"
(EngineCore_DP0 pid=359556) 
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 340, in determine_available_memory
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2665, in profile_run
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     super().profile_run()
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4577, in profile_run
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2597, in _dummy_run
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2239, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     return func(*args, **kwds)
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 446, in __call__
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     return self._run_ubatches(ubatch_metadata, self.model)
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     return func(*args, **kwds)
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 226, in _run_ubatches
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]     result = torch.cat(sorted_results, dim=0)
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) ERROR 03-16 19:34:45 [patch_core.py:68] RuntimeError: torch.cat(): expected a non-empty list of Tensors
(EngineCore_DP0 pid=359556) Process EngineCore_DP0:
(EngineCore_DP0 pid=359556) Traceback (most recent call last):
(EngineCore_DP0 pid=359556)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=359556)     self.run()
(EngineCore_DP0 pid=359556)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=359556)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP0 pid=359556)     raise e
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=359556)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=359556)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=359556)     super().__init__(
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=359556)     super().__init__(
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=359556)     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=359556)                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=359556)     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=359556)                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=359556)     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=359556)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=359556)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=359556)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=359556)     return func(*args, **kwargs)
(EngineCore_DP0 pid=359556)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=359556)     return func(*args, **kwargs)
(EngineCore_DP0 pid=359556)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 340, in determine_available_memory
(EngineCore_DP0 pid=359556)     self.model_runner.profile_run()
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2665, in profile_run
(EngineCore_DP0 pid=359556)     super().profile_run()
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4577, in profile_run
(EngineCore_DP0 pid=359556)     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=359556)                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=359556)     return func(*args, **kwargs)
(EngineCore_DP0 pid=359556)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2597, in _dummy_run
(EngineCore_DP0 pid=359556)     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=359556)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2239, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=359556)     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=359556)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/usr/local/python3.11.13/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore_DP0 pid=359556)     return func(*args, **kwds)
(EngineCore_DP0 pid=359556)            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 446, in __call__
(EngineCore_DP0 pid=359556)     return self._run_ubatches(ubatch_metadata, self.model)
(EngineCore_DP0 pid=359556)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/usr/local/python3.11.13/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore_DP0 pid=359556)     return func(*args, **kwds)
(EngineCore_DP0 pid=359556)            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 226, in _run_ubatches
(EngineCore_DP0 pid=359556)     result = torch.cat(sorted_results, dim=0)
(EngineCore_DP0 pid=359556)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359556) RuntimeError: torch.cat(): expected a non-empty list of Tensors