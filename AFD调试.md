F侧服务日志：
INFO 03-11 17:34:15 [__init__.py:108] Registered model loader `<class 'vllm_ascend.model_loader.netloader.netloader.ModelNetLoaderElastic'>` with load format `netloader`
`rope_scaling`'s factor field must be a float >= 1, got 40
`rope_scaling`'s beta_fast field must be a float, got 32
`rope_scaling`'s beta_slow field must be a float, got 1
INFO 03-11 17:34:16 [model.py:514] Resolved architecture: DeepseekV2ForCausalLM
INFO 03-11 17:34:16 [model.py:1661] Using max model len 4096
INFO 03-11 17:34:16 [scheduler.py:230] Chunked prefill is enabled with max_num_batched_tokens=20.
WARNING 03-11 17:34:16 [vllm.py:629] Enforce eager set, overriding optimization level to -O0
INFO 03-11 17:34:16 [vllm.py:729] Cudagraph is disabled under eager mode
INFO 03-11 17:34:16 [ascend_config.py:55] Linear layer sharding enabled with config: None. Note: This feature works optimally with FLASHCOMM2 and DSA-CP enabled; using it without these features may result in significant performance degradation.
INFO 03-11 17:34:16 [platform.py:202] Compilation disabled, using eager mode by default
WARNING 03-11 17:34:16 [vllm.py:896] Disabling cascade attention when DBO is enabled.
[2026-03-11 17:34:16] INFO afd_ffn_server.py:32: Start AFD FFN Server with vllm_config: model='/home/ttg/DeepSeek-V2-Lite', speculative_config=None, tokenizer='/home/ttg/DeepSeek-V2-Lite', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.bfloat16, max_seq_len=4096, download_dir=None, load_format=auto, tensor_parallel_size=2, pipeline_parallel_size=1, data_parallel_size=1, disable_custom_all_reduce=True, quantization=None, enforce_eager=True, kv_cache_dtype=auto, device_config=npu, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_fallback=False, disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False), seed=0, served_model_name=/home/ttg/DeepSeek-V2-Lite, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'level': None, 'mode': <CompilationMode.NONE: 0>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'vllm_ascend.compilation.compiler_interface.AscendCompiler', 'custom_ops': ['all'], 'splitting_ops': [], 'compile_mm_encoder': False, 'compile_sizes': [], 'compile_ranges_split_points': [20], 'inductor_compile_config': {'enable_auto_functionalized_v2': False}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.NONE: 0>, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': False, 'fuse_act_quant': False, 'fuse_attn_quant': False, 'eliminate_noops': False, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False}, 'max_cudagraph_capture_size': 0, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False}, 'local_cache_dir': None}
WARNING 03-11 17:34:16 [multiproc_executor.py:888] Reducing Torch parallelism from 192 threads to 1 to avoid unnecessary CPU contention. Set OMP_NUM_THREADS in the external environment to tune this value as needed.
INFO 03-11 17:34:18 [parallel_state.py:1269] world_size=2 rank=1 local_rank=1 distributed_init_method=tcp://127.0.0.1:40613 backend=hccl
[W311 17:34:18.037378672 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
INFO 03-11 17:34:18 [parallel_state.py:1269] world_size=2 rank=0 local_rank=0 distributed_init_method=tcp://127.0.0.1:40613 backend=hccl
[W311 17:34:18.045092314 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W311 17:34:18.045322490 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W311 17:34:18.316718840 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W311 17:34:18.316874867 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank1]:[W311 17:34:18.319479977 ProcessGroupGloo.cpp:514] Warning: Unable to resolve hostname to a (local) address. Using the loopback address as fallback. Manually set the network interface to bind to with GLOO_SOCKET_IFNAME. (function operator())
[rank0]:[W311 17:34:18.320069296 ProcessGroupGloo.cpp:514] Warning: Unable to resolve hostname to a (local) address. Using the loopback address as fallback. Manually set the network interface to bind to with GLOO_SOCKET_IFNAME. (function operator())
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 1 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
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
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 1 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
INFO 03-11 17:34:18 [parallel_state.py:1477] rank 0 in world size 2 is assigned as DP rank 0, PP rank 0, PCP rank 0, TP rank 0, EP rank 0
INFO 03-11 17:34:18 [parallel_state.py:1477] rank 1 in world size 2 is assigned as DP rank 0, PP rank 0, PCP rank 0, TP rank 1, EP rank 1
[Gloo] Rank 1 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
INFO 03-11 17:34:18 [factory.py:98] Loaded AFD connector plugin: ascend_afd_connector
INFO 03-11 17:34:18 [factory.py:98] Loaded AFD connector plugin: ascend_afd_connector
[rank1]:[W311 17:34:18.467846870 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W311 17:34:18.467945539 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W311 17:34:18.468191464 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W311 17:34:18.468263822 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W311 17:34:20.251169831 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W311 17:34:20.255112235 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W311 17:34:20.633760075 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W311 17:34:20.633921962 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W311 17:34:20.818478263 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank1]:[W311 17:34:20.844776330 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W311 17:34:20.844862308 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W311 17:34:20.864868126 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W311 17:34:20.914774921 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W311 17:34:20.914893099 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W311 17:34:21.055601229 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank1]:[W311 17:34:21.074105615 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W311 17:34:21.074241672 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W311 17:34:21.094396807 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
self.use_aclgraph in CAMP2PAFDConnector is False
world_size = 4, world_rank = 0
ERROR 03-11 17:36:20 [multiproc_executor.py:757] WorkerProc failed to start.
ERROR 03-11 17:36:20 [multiproc_executor.py:757] Traceback (most recent call last):
ERROR 03-11 17:36:20 [multiproc_executor.py:757]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 728, in worker_main
ERROR 03-11 17:36:20 [multiproc_executor.py:757]     worker = WorkerProc(*args, **kwargs)
ERROR 03-11 17:36:20 [multiproc_executor.py:757]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^
ERROR 03-11 17:36:20 [multiproc_executor.py:757]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 556, in __init__
ERROR 03-11 17:36:20 [multiproc_executor.py:757]     self.worker.init_device()
ERROR 03-11 17:36:20 [multiproc_executor.py:757]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/worker_base.py", line 326, in init_device
ERROR 03-11 17:36:20 [multiproc_executor.py:757]     self.worker.init_device()  # type: ignore
ERROR 03-11 17:36:20 [multiproc_executor.py:757]     ^^^^^^^^^^^^^^^^^^^^^^^^^
ERROR 03-11 17:36:20 [multiproc_executor.py:757]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 264, in init_device
ERROR 03-11 17:36:20 [multiproc_executor.py:757]     self.model_runner = NPUFFNModelRunner(self.vllm_config,
ERROR 03-11 17:36:20 [multiproc_executor.py:757]                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ERROR 03-11 17:36:20 [multiproc_executor.py:757]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 83, in __init__
ERROR 03-11 17:36:20 [multiproc_executor.py:757]     self.connector.init_afd_connector()
ERROR 03-11 17:36:20 [multiproc_executor.py:757]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 119, in init_afd_connector
ERROR 03-11 17:36:20 [multiproc_executor.py:757]     self.hccl_comm_name_list.append(afd_pg._get_backend(torch.device("npu")).get_hccl_comm_name(self.rank))
ERROR 03-11 17:36:20 [multiproc_executor.py:757]                                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ERROR 03-11 17:36:20 [multiproc_executor.py:757] RuntimeError: create_config:torch_npu/csrc/distributed/HCCLUtils.cpp:148 HCCL function error: hcclCommInitRootInfoConfig(numRanks, &rootInfo, rank, config, &(comm->hcclComm_)), error code is 1
ERROR 03-11 17:36:20 [multiproc_executor.py:757] [ERROR] 2026-03-11-17:36:20 (PID:117944, Device:0, RankID:-1) ERR02200 DIST call hccl api failed.
ERROR 03-11 17:36:20 [multiproc_executor.py:757] 
self.use_aclgraph in CAMP2PAFDConnector is False
world_size = 4, world_rank = 1
[2026-03-11 17:36:21] ERROR afd_ffn_server.py:47: Failed to start AFD FFN server: WorkerProc initialization failed due to an exception in a background process. See stack trace for root cause.
[2026-03-11 17:36:21] ERROR afd_ffn_server.py:77: Server error: WorkerProc initialization failed due to an exception in a background process. See stack trace for root cause.
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/afd_ffn_server.py", line 91, in <module>
    main(args)
  File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/afd_ffn_server.py", line 73, in main
    server.start()
  File "/home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/afd_ffn_server.py", line 42, in start
    self.model_executor = executor_class(vllm_config=self.vllm_config)
                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 97, in __init__
    super().__init__(vllm_config)
  File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 101, in __init__
    self._init_executor()
  File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 172, in _init_executor
    self.workers = WorkerProc.wait_for_ready(unready_workers)
                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 666, in wait_for_ready
    raise e from None
Exception: WorkerProc initialization failed due to an exception in a background process. See stack trace for root cause.
[ERROR] 2026-03-11-17:36:21 (PID:117399, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute
/usr/local/python3.11.13/lib/python3.11/multiprocessing/resource_tracker.py:254: UserWarning: resource_tracker: There appear to be 1 leaked shared_memory objects to clean up at shutdown
  warnings.warn('resource_tracker: There appear to be %d '
root@ttg_afd_13_p2p:/home/ttg_p2p/sources/jiusi-vllm# kill -9 $(ps aux|grep python | awk '{ print $2 }')
kill -9 $(ps aux|grep VLLM | awk '{ print $2 }')

拉起脚本：
ASCEND_RT_VISIBLE_DEVICES=4,5 vllm serve /home/ttg/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
	--enable-dbo \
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