F侧：
NFO 04-08 10:31:57 [__init__.py:43] Available plugins for group vllm.platform_plugins:
INFO 04-08 10:31:57 [__init__.py:45] - ascend -> vllm_ascend:register
INFO 04-08 10:31:57 [__init__.py:48] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 04-08 10:31:57 [__init__.py:217] Platform plugin ascend is activated
INFO 04-08 10:31:57 [__init__.py:43] Available plugins for group vllm.platform_plugins:
INFO 04-08 10:31:57 [__init__.py:45] - ascend -> vllm_ascend:register
INFO 04-08 10:31:57 [__init__.py:48] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 04-08 10:31:57 [__init__.py:217] Platform plugin ascend is activated
INFO 04-08 10:31:57 [__init__.py:43] Available plugins for group vllm.platform_plugins:
INFO 04-08 10:31:57 [__init__.py:45] - ascend -> vllm_ascend:register
INFO 04-08 10:31:57 [__init__.py:48] All plugins in this group will be loaded. Set `VLLM_PLUGINS` to control which plugins to load.
INFO 04-08 10:31:57 [__init__.py:217] Platform plugin ascend is activated
(EngineCore_DP0 pid=129662) INFO 04-08 10:32:03 [__init__.py:108] Registered model loader `<class 'vllm_ascend.model_loader.netloader.netloader.ModelNetLoaderElastic'>` with load format `netloader`
(EngineCore_DP0 pid=129662) INFO 04-08 10:32:03 [core.py:93] Initializing a V1 LLM engine (vv0.13.0) with config: model='/home/weight/DSV2LiteWeight', speculative_config=None, tokenizer='/home/weight/DSV2LiteWeight', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.bfloat16, max_seq_len=4096, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=2, disable_custom_all_reduce=True, quantization=None, enforce_eager=False, kv_cache_dtype=auto, device_config=npu, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_fallback=False, disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False), seed=0, served_model_name=/home/weight/DSV2LiteWeight, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'level': None, 'mode': <CompilationMode.VLLM_COMPILE: 3>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'vllm_ascend.compilation.compiler_interface.AscendCompiler', 'custom_ops': ['all'], 'splitting_ops': [], 'compile_mm_encoder': False, 'compile_sizes': [], 'compile_ranges_split_points': [20], 'inductor_compile_config': {'enable_auto_functionalized_v2': False}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.FULL_DECODE_ONLY: (2, 0)>, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [20], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': True, 'fuse_act_quant': True, 'fuse_attn_quant': False, 'eliminate_noops': True, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False}, 'max_cudagraph_capture_size': 20, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False}, 'local_cache_dir': None}
(EngineCore_DP1 pid=129663) INFO 04-08 10:32:03 [__init__.py:108] Registered model loader `<class 'vllm_ascend.model_loader.netloader.netloader.ModelNetLoaderElastic'>` with load format `netloader`
(EngineCore_DP1 pid=129663) INFO 04-08 10:32:04 [ascend_config.py:55] Linear layer sharding enabled with config: None. Note: This feature works optimally with FLASHCOMM2 and DSA-CP enabled; using it without these features may result in significant performance degradation.
(EngineCore_DP1 pid=129663) INFO 04-08 10:32:04 [parallel_state.py:1269] world_size=2 rank=1 local_rank=0 distributed_init_method=tcp://127.0.0.1:58605 backend=hccl
(EngineCore_DP0 pid=129662) INFO 04-08 10:32:04 [ascend_config.py:55] Linear layer sharding enabled with config: None. Note: This feature works optimally with FLASHCOMM2 and DSA-CP enabled; using it without these features may result in significant performance degradation.
(EngineCore_DP0 pid=129662) INFO 04-08 10:32:04 [parallel_state.py:1269] world_size=2 rank=0 local_rank=0 distributed_init_method=tcp://127.0.0.1:58605 backend=hccl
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
(EngineCore_DP1 pid=129663) INFO 04-08 10:32:05 [parallel_state.py:1477] rank 1 in world size 2 is assigned as DP rank 1, PP rank 0, PCP rank 0, TP rank 0, EP rank 1
(EngineCore_DP0 pid=129662) INFO 04-08 10:32:05 [parallel_state.py:1477] rank 0 in world size 2 is assigned as DP rank 0, PP rank 0, PCP rank 0, TP rank 0, EP rank 0
[Gloo] Rank 1 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
(EngineCore_DP1 pid=129663) INFO 04-08 10:32:05 [model_runner_v1.py:389] NPUModelRunner profiler enabled. Traces will be saved to: /tmp/profile/attn
(EngineCore_DP0 pid=129662) INFO 04-08 10:32:05 [model_runner_v1.py:389] NPUModelRunner profiler enabled. Traces will be saved to: /tmp/profile/attn
(EngineCore_DP1 pid=129663) INFO 04-08 10:32:05 [factory.py:98] Loaded AFD connector plugin: ascend_afd_connector
(EngineCore_DP0 pid=129662) INFO 04-08 10:32:05 [factory.py:98] Loaded AFD connector plugin: ascend_afd_connector
(EngineCore_DP0 pid=129662) self.use_aclgraph in CAMP2PAFDConnector is True
(EngineCore_DP0 pid=129662) world_size = 4, world_rank = 0
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]     self.model_executor = executor_class(vllm_config)
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]     self._init_executor()
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 47, in _init_executor
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]     self.driver_worker.init_device()
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/worker_base.py", line 326, in init_device
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]     self.worker.init_device()  # type: ignore
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]     ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 264, in init_device
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]     self.model_runner = NPUFFNModelRunner(self.vllm_config,
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 84, in __init__
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]     self.connector.init_afd_connector()
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 120, in init_afd_connector
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]     self.hccl_comm_name_list.append(afd_pg._get_backend(torch.device("npu")).get_hccl_comm_name(self.rank))
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]                                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68] RuntimeError: create_config:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:129 HCCL function error: hcclCommInitRootInfoConfig(numRanks, &rootInfo, rank, config, &(comm->hcclComm_)), error code is 1
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68] [ERROR] 2026-04-08-10:34:11 (PID:129662, Device:0, RankID:-1) ERR02200 DIST call hccl api failed.
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68] [PID: 129662] 2026-04-08-10:34:11.338.295 Ranktable_Detect_Failed(EI0015): Failed to collect cluster information of the communicator based on rootInfo detection. Reason: Within the timeout period, all ranks in the communication domain failed to connect to the server..
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]         Solution: 1. Check whether all ranks in the communicator have delivered the communicator creation interface. 2. Check the connectivity between the host networks of all nodes and the server node. 3. Check whether the HCCL_SOCKET_IFNAME environment variable of all nodes is correctly configured. 4. Increase the timeout by configuring the HCCL_CONNECT_TIMEOUT environment variable.
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]         TraceBack (most recent call last):
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68]         Failed to collect cluster information of the communicator based on rootInfo detection. Reason: rank num[4]is different with rank list size[2] in total topo rank info..
(EngineCore_DP0 pid=129662) ERROR 04-08 10:34:11 [patch_core.py:68] 
(EngineCore_DP0 pid=129662) Process EngineCore_DP0:
(EngineCore_DP0 pid=129662) Traceback (most recent call last):
(EngineCore_DP0 pid=129662)   File "/usr/local/python3.11.14/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=129662)     self.run()
(EngineCore_DP0 pid=129662)   File "/usr/local/python3.11.14/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=129662)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=129662)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP0 pid=129662)     raise e
(EngineCore_DP0 pid=129662)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=129662)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=129662)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=129662)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=129662)     super().__init__(
(EngineCore_DP0 pid=129662)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=129662)     super().__init__(
(EngineCore_DP0 pid=129662)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP0 pid=129662)     self.model_executor = executor_class(vllm_config)
(EngineCore_DP0 pid=129662)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=129662)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP0 pid=129662)     self._init_executor()
(EngineCore_DP0 pid=129662)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 47, in _init_executor
(EngineCore_DP0 pid=129662)     self.driver_worker.init_device()
(EngineCore_DP0 pid=129662)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/worker_base.py", line 326, in init_device
(EngineCore_DP0 pid=129662)     self.worker.init_device()  # type: ignore
(EngineCore_DP0 pid=129662)     ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=129662)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 264, in init_device
(EngineCore_DP0 pid=129662)     self.model_runner = NPUFFNModelRunner(self.vllm_config,
(EngineCore_DP0 pid=129662)                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=129662)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 84, in __init__
(EngineCore_DP0 pid=129662)     self.connector.init_afd_connector()
(EngineCore_DP0 pid=129662)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 120, in init_afd_connector
(EngineCore_DP0 pid=129662)     self.hccl_comm_name_list.append(afd_pg._get_backend(torch.device("npu")).get_hccl_comm_name(self.rank))
(EngineCore_DP0 pid=129662)                                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=129662) RuntimeError: create_config:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:129 HCCL function error: hcclCommInitRootInfoConfig(numRanks, &rootInfo, rank, config, &(comm->hcclComm_)), error code is 1
(EngineCore_DP0 pid=129662) [ERROR] 2026-04-08-10:34:11 (PID:129662, Device:0, RankID:-1) ERR02200 DIST call hccl api failed.
(EngineCore_DP0 pid=129662) [PID: 129662] 2026-04-08-10:34:11.338.295 Ranktable_Detect_Failed(EI0015): Failed to collect cluster information of the communicator based on rootInfo detection. Reason: Within the timeout period, all ranks in the communication domain failed to connect to the server..
(EngineCore_DP0 pid=129662)         Solution: 1. Check whether all ranks in the communicator have delivered the communicator creation interface. 2. Check the connectivity between the host networks of all nodes and the server node. 3. Check whether the HCCL_SOCKET_IFNAME environment variable of all nodes is correctly configured. 4. Increase the timeout by configuring the HCCL_CONNECT_TIMEOUT environment variable.
(EngineCore_DP0 pid=129662)         TraceBack (most recent call last):
(EngineCore_DP0 pid=129662)         Failed to collect cluster information of the communicator based on rootInfo detection. Reason: rank num[4]is different with rank list size[2] in total topo rank info..
(EngineCore_DP0 pid=129662) 
(EngineCore_DP1 pid=129663) self.use_aclgraph in CAMP2PAFDConnector is True
(EngineCore_DP1 pid=129663) world_size = 4, world_rank = 1
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]     self.model_executor = executor_class(vllm_config)
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]     self._init_executor()
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 47, in _init_executor
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]     self.driver_worker.init_device()
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/worker_base.py", line 326, in init_device
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]     self.worker.init_device()  # type: ignore
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]     ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 264, in init_device
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]     self.model_runner = NPUFFNModelRunner(self.vllm_config,
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 84, in __init__
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]     self.connector.init_afd_connector()
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 120, in init_afd_connector
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]     self.hccl_comm_name_list.append(afd_pg._get_backend(torch.device("npu")).get_hccl_comm_name(self.rank))
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]                                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68] RuntimeError: create_config:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:129 HCCL function error: hcclCommInitRootInfoConfig(numRanks, &rootInfo, rank, config, &(comm->hcclComm_)), error code is 1
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68] [ERROR] 2026-04-08-10:34:11 (PID:129663, Device:0, RankID:-1) ERR02200 DIST call hccl api failed.
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68] [PID: 129663] 2026-04-08-10:34:11.338.398 Ranktable_Detect_Failed(EI0015): Failed to collect cluster information of the communicator based on rootInfo detection. Reason: Within the timeout period, all ranks in the communication domain failed to connect to the server..
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]         Solution: 1. Check whether all ranks in the communicator have delivered the communicator creation interface. 2. Check the connectivity between the host networks of all nodes and the server node. 3. Check whether the HCCL_SOCKET_IFNAME environment variable of all nodes is correctly configured. 4. Increase the timeout by configuring the HCCL_CONNECT_TIMEOUT environment variable.
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]         TraceBack (most recent call last):
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68]         Failed to collect cluster information of the communicator based on rootInfo detection. Reason: rank num[4]is different with rank list size[2] in total topo rank info..
(EngineCore_DP1 pid=129663) ERROR 04-08 10:34:11 [patch_core.py:68] 
(EngineCore_DP1 pid=129663) Process EngineCore_DP1:
(EngineCore_DP1 pid=129663) Traceback (most recent call last):
(EngineCore_DP1 pid=129663)   File "/usr/local/python3.11.14/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP1 pid=129663)     self.run()
(EngineCore_DP1 pid=129663)   File "/usr/local/python3.11.14/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP1 pid=129663)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=129663)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP1 pid=129663)     raise e
(EngineCore_DP1 pid=129663)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=129663)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=129663)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=129663)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=129663)     super().__init__(
(EngineCore_DP1 pid=129663)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=129663)     super().__init__(
(EngineCore_DP1 pid=129663)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP1 pid=129663)     self.model_executor = executor_class(vllm_config)
(EngineCore_DP1 pid=129663)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=129663)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP1 pid=129663)     self._init_executor()
(EngineCore_DP1 pid=129663)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 47, in _init_executor
(EngineCore_DP1 pid=129663)     self.driver_worker.init_device()
(EngineCore_DP1 pid=129663)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/worker_base.py", line 326, in init_device
(EngineCore_DP1 pid=129663)     self.worker.init_device()  # type: ignore
(EngineCore_DP1 pid=129663)     ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=129663)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 264, in init_device
(EngineCore_DP1 pid=129663)     self.model_runner = NPUFFNModelRunner(self.vllm_config,
(EngineCore_DP1 pid=129663)                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=129663)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 84, in __init__
(EngineCore_DP1 pid=129663)     self.connector.init_afd_connector()
(EngineCore_DP1 pid=129663)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 120, in init_afd_connector
(EngineCore_DP1 pid=129663)     self.hccl_comm_name_list.append(afd_pg._get_backend(torch.device("npu")).get_hccl_comm_name(self.rank))
(EngineCore_DP1 pid=129663)                                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=129663) RuntimeError: create_config:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:129 HCCL function error: hcclCommInitRootInfoConfig(numRanks, &rootInfo, rank, config, &(comm->hcclComm_)), error code is 1
(EngineCore_DP1 pid=129663) [ERROR] 2026-04-08-10:34:11 (PID:129663, Device:0, RankID:-1) ERR02200 DIST call hccl api failed.
(EngineCore_DP1 pid=129663) [PID: 129663] 2026-04-08-10:34:11.338.398 Ranktable_Detect_Failed(EI0015): Failed to collect cluster information of the communicator based on rootInfo detection. Reason: Within the timeout period, all ranks in the communication domain failed to connect to the server..
(EngineCore_DP1 pid=129663)         Solution: 1. Check whether all ranks in the communicator have delivered the communicator creation interface. 2. Check the connectivity between the host networks of all nodes and the server node. 3. Check whether the HCCL_SOCKET_IFNAME environment variable of all nodes is correctly configured. 4. Increase the timeout by configuring the HCCL_CONNECT_TIMEOUT environment variable.
(EngineCore_DP1 pid=129663)         TraceBack (most recent call last):
(EngineCore_DP1 pid=129663)         Failed to collect cluster information of the communicator based on rootInfo detection. Reason: rank num[4]is different with rank list size[2] in total topo rank info..
(EngineCore_DP1 pid=129663) 
(APIServer pid=129543) Traceback (most recent call last):
(APIServer pid=129543)   File "/usr/local/python3.11.14/bin/vllm", line 7, in <module>
(APIServer pid=129543)     sys.exit(main())
(APIServer pid=129543)              ^^^^^^
(APIServer pid=129543)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/cli/main.py", line 75, in main
(APIServer pid=129543)     args.dispatch_function(args)
(APIServer pid=129543)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/cli/serve.py", line 60, in cmd
(APIServer pid=129543)     uvloop.run(run_server(args))
(APIServer pid=129543)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/uvloop/__init__.py", line 92, in run
(APIServer pid=129543)     return runner.run(wrapper())
(APIServer pid=129543)            ^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=129543)   File "/usr/local/python3.11.14/lib/python3.11/asyncio/runners.py", line 118, in run
(APIServer pid=129543)     return self._loop.run_until_complete(task)
(APIServer pid=129543)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=129543)   File "uvloop/loop.pyx", line 1518, in uvloop.loop.Loop.run_until_complete
(APIServer pid=129543)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/uvloop/__init__.py", line 48, in wrapper
(APIServer pid=129543)     return await main
(APIServer pid=129543)            ^^^^^^^^^^
(APIServer pid=129543)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/api_server.py", line 1398, in run_server
(APIServer pid=129543)     await run_server_worker(listen_address, sock, args, **uvicorn_kwargs)
(APIServer pid=129543)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/api_server.py", line 1416, in run_server_worker
(APIServer pid=129543)     async with build_async_engine_client(
(APIServer pid=129543)   File "/usr/local/python3.11.14/lib/python3.11/contextlib.py", line 210, in __aenter__
(APIServer pid=129543)     return await anext(self.gen)
(APIServer pid=129543)            ^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=129543)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/api_server.py", line 172, in build_async_engine_client
(APIServer pid=129543)     async with build_async_engine_client_from_engine_args(
(APIServer pid=129543)   File "/usr/local/python3.11.14/lib/python3.11/contextlib.py", line 210, in __aenter__
(APIServer pid=129543)     return await anext(self.gen)
(APIServer pid=129543)            ^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=129543)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/api_server.py", line 213, in build_async_engine_client_from_engine_args
(APIServer pid=129543)     async_llm = AsyncLLM.from_vllm_config(
(APIServer pid=129543)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=129543)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 215, in from_vllm_config
(APIServer pid=129543)     return cls(
(APIServer pid=129543)            ^^^^
(APIServer pid=129543)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/async_llm.py", line 134, in __init__
(APIServer pid=129543)     self.engine_core = EngineCoreClient.make_async_mp_client(
(APIServer pid=129543)                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=129543)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 120, in make_async_mp_client
(APIServer pid=129543)     return DPLBAsyncMPClient(*client_args)
(APIServer pid=129543)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=129543)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 1192, in __init__
(APIServer pid=129543)     super().__init__(
(APIServer pid=129543)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 1033, in __init__
(APIServer pid=129543)     super().__init__(
(APIServer pid=129543)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 820, in __init__
(APIServer pid=129543)     super().__init__(
(APIServer pid=129543)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core_client.py", line 477, in __init__
(APIServer pid=129543)     with launch_core_engines(vllm_config, executor_class, log_stats) as (
(APIServer pid=129543)   File "/usr/local/python3.11.14/lib/python3.11/contextlib.py", line 144, in __exit__
(APIServer pid=129543)     next(self.gen)
(APIServer pid=129543)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/utils.py", line 903, in launch_core_engines
(APIServer pid=129543)     wait_for_engine_startup(
(APIServer pid=129543)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/utils.py", line 962, in wait_for_engine_startup
(APIServer pid=129543)     raise RuntimeError(
(APIServer pid=129543) RuntimeError: Engine core initialization failed. See root cause above. Failed core proc(s): {}
(APIServer pid=129543) [ERROR] 2026-04-08-10:34:17 (PID:129543, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception
(APIServer pid=129543) sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute

拉起脚本：
ASCEND_RT_VISIBLE_DEVICES=0,1 vllm serve /home/weight/DSV2LiteWeight \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --max-model-len 4096 \
	--enable-dbo \
	--ubatch-size 3 \
	--dbo-prefill-token-threshold 12 \
	--dbo-decode-token-threshold 2 \
	--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
    --afd-config '{"afd_connector":"camp2pconnector", "afd_role": "attention", "num_afd_stages":"3","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "False", "afd_port": "29355"}' |& tee /home/ttg_p2p/log/v13_attn_multistream.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=2,3 vllm serve /home/weight/DSV2LiteWeight \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
	--ubatch-size 3 \
    --afd-config '{"afd_connector":"camp2pconnector", "num_afd_stages":"3", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "False", "afd_port": "29355"}' |& tee /home/ttg_p2p/log/v13_ffn_multistream.log
