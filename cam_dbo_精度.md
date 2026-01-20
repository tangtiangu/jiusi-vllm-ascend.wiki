(EngineCore_DP1 pid=498658) INFO 01-20 14:56:41 [core.py:77] Initializing a V1 LLM engine (v0.11.0rc3) with config: model='/home/t00791201/DeepSeek-V2-Lite', speculative_config=None, tokenizer='/home/t00791201/DeepSeek-V2-Lite', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.bfloat16, max_seq_len=4096, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=2, disable_custom_all_reduce=True, quantization=None, enforce_eager=False, kv_cache_dtype=auto, device_config=npu, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_fallback=False, disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser=''), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None), seed=0, served_model_name=/home/t00791201/DeepSeek-V2-Lite, enable_prefix_caching=True, chunked_prefill_enabled=True, pooler_config=None, compilation_config={"level":3,"debug_dump_path":"","cache_dir":"","backend":"","custom_ops":["all"],"splitting_ops":["vllm.unified_attention","vllm.unified_attention_with_output","vllm.mamba_mixer2","vllm.mamba_mixer","vllm.short_conv","vllm.linear_attention","vllm.plamo2_mamba_mixer","vllm.gdn_attention"],"use_inductor":false,"compile_sizes":[],"inductor_compile_config":{"enable_auto_functionalized_v2":false},"inductor_passes":{},"cudagraph_mode":[2,0],"use_cudagraph":true,"cudagraph_num_of_warmups":1,"cudagraph_capture_sizes":[20],"cudagraph_copy_inputs":false,"full_cuda_graph":false,"use_inductor_graph_partition":false,"pass_config":{},"max_capture_size":20,"local_cache_dir":null}
(EngineCore_DP0 pid=498657) WARNING 01-20 14:56:41 [camem.py:64] Failed to import vllm_ascend_C:/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/vllm_ascend_C.cpython-311-aarch64-linux-gnu.so: undefined symbol: _ZNK3c106SymInt22operator_div_slow_pathERKS0_. Sleep mode will be disabled. 
(EngineCore_DP1 pid=498658) WARNING 01-20 14:56:41 [camem.py:64] Failed to import vllm_ascend_C:/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/vllm_ascend_C.cpython-311-aarch64-linux-gnu.so: undefined symbol: _ZNK3c106SymInt22operator_div_slow_pathERKS0_. Sleep mode will be disabled. 
(EngineCore_DP1 pid=498658) INFO 01-20 14:56:42 [parallel_state.py:1109] Adjusting world_size=2 rank=1 distributed_init_method=tcp://127.0.0.1:57573 for DP
[W120 14:56:42.206719460 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
(EngineCore_DP0 pid=498657) INFO 01-20 14:56:42 [parallel_state.py:1109] Adjusting world_size=2 rank=0 distributed_init_method=tcp://127.0.0.1:57573 for DP
[W120 14:56:42.292438830 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W120 14:56:42.292684130 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W120 14:56:43.645043530 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W120 14:56:43.645230270 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
(EngineCore_DP0 pid=498657) INFO 01-20 14:56:43 [parallel_state.py:1270] rank 0 in world size 2 is assigned as DP rank 0, PP rank 0, TP rank 0, EP rank 0
(EngineCore_DP1 pid=498658) INFO 01-20 14:56:43 [parallel_state.py:1270] rank 1 in world size 2 is assigned as DP rank 1, PP rank 0, TP rank 0, EP rank 1
(EngineCore_DP0 pid=498657) INFO 01-20 14:56:43 [factory.py:106] Loaded AFD connector plugin: ascend_afd_connector
[rank0]:[W120 14:56:43.035669960 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W120 14:56:43.036987090 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
(EngineCore_DP1 pid=498658) INFO 01-20 14:56:43 [factory.py:106] Loaded AFD connector plugin: ascend_afd_connector
[rank1]:[W120 14:56:43.151239410 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank1]:[W120 14:56:43.152568360 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W120 14:56:44.888912730 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
(EngineCore_DP0 pid=498657) self.use_aclgraph in CAMM2NAFDConnector is True
(EngineCore_DP0 pid=498657) world_size = 4, world_rank = 2
(EngineCore_DP0 pid=498657) [CAM] world_rank=2, p2p_rank=2, min_size=2, dst_list=[0], cam connector initialized
(EngineCore_DP0 pid=498657) INFO 01-20 14:56:44 [model_runner_v1.py:2836] Starting to load model /home/t00791201/DeepSeek-V2-Lite...
[rank1]:[W120 14:56:44.988987210 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
(EngineCore_DP1 pid=498658) self.use_aclgraph in CAMM2NAFDConnector is True
(EngineCore_DP1 pid=498658) world_size = 4, world_rank = 3
(EngineCore_DP1 pid=498658) [CAM] world_rank=3, p2p_rank=3, min_size=2, dst_list=[1], cam connector initialized
(EngineCore_DP1 pid=498658) INFO 01-20 14:56:44 [model_runner_v1.py:2836] Starting to load model /home/t00791201/DeepSeek-V2-Lite...
Loading safetensors checkpoint shards:   0% Completed | 0/4 [00:00<?, ?it/s]
Loading safetensors checkpoint shards:  50% Completed | 2/4 [00:00<00:00, 13.32it/s]
Loading safetensors checkpoint shards: 100% Completed | 4/4 [00:00<00:00,  7.37it/s]
Loading safetensors checkpoint shards: 100% Completed | 4/4 [00:00<00:00,  7.90it/s]
(EngineCore_DP0 pid=498657) 
(EngineCore_DP0 pid=498657) INFO 01-20 14:56:45 [default_loader.py:267] Loading weights took 0.53 seconds
(EngineCore_DP1 pid=498658) INFO 01-20 14:56:45 [default_loader.py:267] Loading weights took 0.53 seconds
(EngineCore_DP0 pid=498657) INFO 01-20 14:56:45 [model_runner_v1.py:2865] Loading model weights took 1.7700 GB
(EngineCore_DP1 pid=498658) INFO 01-20 14:56:46 [model_runner_v1.py:2865] Loading model weights took 1.7700 GB
(EngineCore_DP0 pid=498657) INFO 01-20 14:56:46 [dp_utils.py:149] jcz _synchronize_dp_ranks should_ubatch:True num_tokens_after_padding:tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=498657) INFO 01-20 14:56:46 [model_runner_v1.py:2566] dummy_run, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=498658) INFO 01-20 14:56:46 [dp_utils.py:149] jcz _synchronize_dp_ranks should_ubatch:True num_tokens_after_padding:tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=498658) INFO 01-20 14:56:46 [model_runner_v1.py:2566] dummy_run, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=498657) INFO 01-20 14:56:53 [model_runner_v1.py:2585] yxj dummy_run, max_query_len: 20
(EngineCore_DP0 pid=498657) WARNING 01-20 14:56:53 [cudagraph_dispatcher.py:106] cudagraph dispatching keys are not initialized. No cudagraph will be used.
(EngineCore_DP0 pid=498657) yxj num_tokens is 10,num_tokens_across_dp is tensor([10, 10], dtype=torch.int32)
(EngineCore_DP0 pid=498657) INFO 01-20 14:56:53 [model_runner_v1.py:2460] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=498658) INFO 01-20 14:56:53 [model_runner_v1.py:2585] yxj dummy_run, max_query_len: 20
(EngineCore_DP1 pid=498658) WARNING 01-20 14:56:53 [cudagraph_dispatcher.py:106] cudagraph dispatching keys are not initialized. No cudagraph will be used.
(EngineCore_DP1 pid=498658) yxj num_tokens is 10,num_tokens_across_dp is tensor([10, 10], dtype=torch.int32)
(EngineCore_DP1 pid=498658) INFO 01-20 14:56:53 [model_runner_v1.py:2460] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=498657) Exception in thread Thread-2 (_ubatch_thread):
(EngineCore_DP0 pid=498657) Traceback (most recent call last):
(EngineCore_DP0 pid=498657)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=498657)     self.run()
(EngineCore_DP0 pid=498657)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=498657)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=498657)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(EngineCore_DP0 pid=498657)     return func(*args, **kwargs)
(EngineCore_DP0 pid=498657)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 190, in _ubatch_thread
(EngineCore_DP0 pid=498657)     model_output = model(
(EngineCore_DP0 pid=498657)                    ^^^^^^
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm/vllm/compilation/decorators.py", line 310, in __call__
(EngineCore_DP0 pid=498657)     output = self.compiled_callable(*args, **kwargs)
(EngineCore_DP0 pid=498657)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657)   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 659, in _fn
(EngineCore_DP0 pid=498657)     raise e.with_traceback(None) from None
(EngineCore_DP0 pid=498657) torch._dynamo.exc.Unsupported: Observed exception
(EngineCore_DP0 pid=498657)   Explanation: Dynamo found no exception handler at the top-level compiled function when encountering an exception. Exception will propagate outside the compiled region.
(EngineCore_DP0 pid=498657)   Hint: Dynamo has detected that tracing the code will result in an error when running in eager. Please double check that your code doesn't contain a similar error when actually running eager/uncompiled.
(EngineCore_DP0 pid=498657)   Hint: It may be possible to write Dynamo tracing rules for this code. Please report an issue to PyTorch if you encounter this graph break often and it is causing performance issues.
(EngineCore_DP0 pid=498657) 
(EngineCore_DP0 pid=498657)   Developer debug context: 
(EngineCore_DP0 pid=498657) 
(EngineCore_DP0 pid=498657) 
(EngineCore_DP0 pid=498657) from user code:
(EngineCore_DP0 pid=498657)    File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1089, in forward
(EngineCore_DP0 pid=498657)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata)
(EngineCore_DP0 pid=498657) 
(EngineCore_DP0 pid=498657) Set TORCHDYNAMO_VERBOSE=1 for the internal stack trace (please do this especially if you're reporting a bug to PyTorch). For even more developer context, set TORCH_LOGS="+dynamo"
(EngineCore_DP0 pid=498657) 
(EngineCore_DP0 pid=498657) Exception in thread Thread-3 (_ubatch_thread):
(EngineCore_DP0 pid=498657) Traceback (most recent call last):
(EngineCore_DP0 pid=498657)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=498657)     self.run()
(EngineCore_DP0 pid=498657)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=498657)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=498657)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(EngineCore_DP0 pid=498657)     return func(*args, **kwargs)
(EngineCore_DP0 pid=498657)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 190, in _ubatch_thread
(EngineCore_DP0 pid=498657)     model_output = model(
(EngineCore_DP0 pid=498657)                    ^^^^^^
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm/vllm/compilation/decorators.py", line 310, in __call__
(EngineCore_DP0 pid=498657)     output = self.compiled_callable(*args, **kwargs)
(EngineCore_DP0 pid=498657)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657)   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 659, in _fn
(EngineCore_DP0 pid=498657)     raise e.with_traceback(None) from None
(EngineCore_DP0 pid=498657) torch._dynamo.exc.Unsupported: Observed exception
(EngineCore_DP0 pid=498657)   Explanation: Dynamo found no exception handler at the top-level compiled function when encountering an exception. Exception will propagate outside the compiled region.
(EngineCore_DP0 pid=498657)   Hint: Dynamo has detected that tracing the code will result in an error when running in eager. Please double check that your code doesn't contain a similar error when actually running eager/uncompiled.
(EngineCore_DP0 pid=498657)   Hint: It may be possible to write Dynamo tracing rules for this code. Please report an issue to PyTorch if you encounter this graph break often and it is causing performance issues.
(EngineCore_DP0 pid=498657) 
(EngineCore_DP0 pid=498657)   Developer debug context: 
(EngineCore_DP0 pid=498657) 
(EngineCore_DP0 pid=498657) 
(EngineCore_DP0 pid=498657) from user code:
(EngineCore_DP0 pid=498657)    File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1089, in forward
(EngineCore_DP0 pid=498657)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata)
(EngineCore_DP0 pid=498657) 
(EngineCore_DP0 pid=498657) Set TORCHDYNAMO_VERBOSE=1 for the internal stack trace (please do this especially if you're reporting a bug to PyTorch). For even more developer context, set TORCH_LOGS="+dynamo"
(EngineCore_DP0 pid=498657) 
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714] EngineCore failed to start.
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714] Traceback (most recent call last):
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 701, in run_engine_core
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 989, in __init__
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]     super().__init__(vllm_config, local_client, handshake_address,
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 504, in __init__
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]     super().__init__(vllm_config, executor_class, log_stats,
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 97, in __init__
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]     self._initialize_kv_caches(vllm_config)
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 195, in _initialize_kv_caches
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]     self.model_executor.determine_available_memory())
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/abstract.py", line 85, in determine_available_memory
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/executor/uniproc_executor.py", line 83, in collective_rpc
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]     return [run_method(self.driver_worker, method, args, kwargs)]
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/utils/__init__.py", line 3121, in run_method
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]     return func(*args, **kwargs)
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 282, in determine_available_memory
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]     self.model_runner.profile_run()
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2718, in profile_run
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]     hidden_states = self._dummy_run(self.max_num_tokens,
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]     return func(*args, **kwargs)
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2682, in _dummy_run
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2429, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]     print(f'hidden_states.shape in _generate_dummy_run_hidden_states is {hidden_states.shape}',flush=True)
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714]                                                                          ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657) ERROR 01-20 14:56:54 [core.py:714] AttributeError: 'NoneType' object has no attribute 'shape'
(EngineCore_DP0 pid=498657) Process EngineCore_DP0:
(EngineCore_DP0 pid=498657) Traceback (most recent call last):
(EngineCore_DP0 pid=498657)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=498657)     self.run()
(EngineCore_DP0 pid=498657)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=498657)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 718, in run_engine_core
(EngineCore_DP0 pid=498657)     raise e
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 701, in run_engine_core
(EngineCore_DP0 pid=498657)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=498657)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 989, in __init__
(EngineCore_DP0 pid=498657)     super().__init__(vllm_config, local_client, handshake_address,
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 504, in __init__
(EngineCore_DP0 pid=498657)     super().__init__(vllm_config, executor_class, log_stats,
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 97, in __init__
(EngineCore_DP0 pid=498657)     self._initialize_kv_caches(vllm_config)
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 195, in _initialize_kv_caches
(EngineCore_DP0 pid=498657)     self.model_executor.determine_available_memory())
(EngineCore_DP0 pid=498657)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/abstract.py", line 85, in determine_available_memory
(EngineCore_DP0 pid=498657)     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=498657)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm/vllm/executor/uniproc_executor.py", line 83, in collective_rpc
(EngineCore_DP0 pid=498657)     return [run_method(self.driver_worker, method, args, kwargs)]
(EngineCore_DP0 pid=498657)             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm/vllm/utils/__init__.py", line 3121, in run_method
(EngineCore_DP0 pid=498657)     return func(*args, **kwargs)
(EngineCore_DP0 pid=498657)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 282, in determine_available_memory
(EngineCore_DP0 pid=498657)     self.model_runner.profile_run()
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2718, in profile_run
(EngineCore_DP0 pid=498657)     hidden_states = self._dummy_run(self.max_num_tokens,
(EngineCore_DP0 pid=498657)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(EngineCore_DP0 pid=498657)     return func(*args, **kwargs)
(EngineCore_DP0 pid=498657)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2682, in _dummy_run
(EngineCore_DP0 pid=498657)     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=498657)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2429, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=498657)     print(f'hidden_states.shape in _generate_dummy_run_hidden_states is {hidden_states.shape}',flush=True)
(EngineCore_DP0 pid=498657)                                                                          ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=498657) AttributeError: 'NoneType' object has no attribute 'shape'
(EngineCore_DP1 pid=498658) Exception in thread Thread-2 (_ubatch_thread):
(EngineCore_DP1 pid=498658) Traceback (most recent call last):
(EngineCore_DP1 pid=498658)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP1 pid=498658)     self.run()
(EngineCore_DP1 pid=498658)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP1 pid=498658)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=498658)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(EngineCore_DP1 pid=498658)     return func(*args, **kwargs)
(EngineCore_DP1 pid=498658)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 190, in _ubatch_thread
(EngineCore_DP1 pid=498658)     model_output = model(
(EngineCore_DP1 pid=498658)                    ^^^^^^
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm/vllm/compilation/decorators.py", line 310, in __call__
(EngineCore_DP1 pid=498658)     output = self.compiled_callable(*args, **kwargs)
(EngineCore_DP1 pid=498658)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658)   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 659, in _fn
(EngineCore_DP1 pid=498658)     raise e.with_traceback(None) from None
(EngineCore_DP1 pid=498658) torch._dynamo.exc.Unsupported: Observed exception
(EngineCore_DP1 pid=498658)   Explanation: Dynamo found no exception handler at the top-level compiled function when encountering an exception. Exception will propagate outside the compiled region.
(EngineCore_DP1 pid=498658)   Hint: Dynamo has detected that tracing the code will result in an error when running in eager. Please double check that your code doesn't contain a similar error when actually running eager/uncompiled.
(EngineCore_DP1 pid=498658)   Hint: It may be possible to write Dynamo tracing rules for this code. Please report an issue to PyTorch if you encounter this graph break often and it is causing performance issues.
(EngineCore_DP1 pid=498658) 
(EngineCore_DP1 pid=498658)   Developer debug context: 
(EngineCore_DP1 pid=498658) 
(EngineCore_DP1 pid=498658) 
(EngineCore_DP1 pid=498658) from user code:
(EngineCore_DP1 pid=498658)    File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1089, in forward
(EngineCore_DP1 pid=498658)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata)
(EngineCore_DP1 pid=498658) 
(EngineCore_DP1 pid=498658) Set TORCHDYNAMO_VERBOSE=1 for the internal stack trace (please do this especially if you're reporting a bug to PyTorch). For even more developer context, set TORCH_LOGS="+dynamo"
(EngineCore_DP1 pid=498658) 
(EngineCore_DP1 pid=498658) Exception in thread Thread-3 (_ubatch_thread):
(EngineCore_DP1 pid=498658) Traceback (most recent call last):
(EngineCore_DP1 pid=498658)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP1 pid=498658)     self.run()
(EngineCore_DP1 pid=498658)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP1 pid=498658)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=498658)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(EngineCore_DP1 pid=498658)     return func(*args, **kwargs)
(EngineCore_DP1 pid=498658)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 190, in _ubatch_thread
(EngineCore_DP1 pid=498658)     model_output = model(
(EngineCore_DP1 pid=498658)                    ^^^^^^
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm/vllm/compilation/decorators.py", line 310, in __call__
(EngineCore_DP1 pid=498658)     output = self.compiled_callable(*args, **kwargs)
(EngineCore_DP1 pid=498658)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658)   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 659, in _fn
(EngineCore_DP1 pid=498658)     raise e.with_traceback(None) from None
(EngineCore_DP1 pid=498658) torch._dynamo.exc.Unsupported: Observed exception
(EngineCore_DP1 pid=498658)   Explanation: Dynamo found no exception handler at the top-level compiled function when encountering an exception. Exception will propagate outside the compiled region.
(EngineCore_DP1 pid=498658)   Hint: Dynamo has detected that tracing the code will result in an error when running in eager. Please double check that your code doesn't contain a similar error when actually running eager/uncompiled.
(EngineCore_DP1 pid=498658)   Hint: It may be possible to write Dynamo tracing rules for this code. Please report an issue to PyTorch if you encounter this graph break often and it is causing performance issues.
(EngineCore_DP1 pid=498658) 
(EngineCore_DP1 pid=498658)   Developer debug context: 
(EngineCore_DP1 pid=498658) 
(EngineCore_DP1 pid=498658) 
(EngineCore_DP1 pid=498658) from user code:
(EngineCore_DP1 pid=498658)    File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1089, in forward
(EngineCore_DP1 pid=498658)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata)
(EngineCore_DP1 pid=498658) 
(EngineCore_DP1 pid=498658) Set TORCHDYNAMO_VERBOSE=1 for the internal stack trace (please do this especially if you're reporting a bug to PyTorch). For even more developer context, set TORCH_LOGS="+dynamo"
(EngineCore_DP1 pid=498658) 
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714] EngineCore failed to start.
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714] Traceback (most recent call last):
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 701, in run_engine_core
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 989, in __init__
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]     super().__init__(vllm_config, local_client, handshake_address,
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 504, in __init__
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]     super().__init__(vllm_config, executor_class, log_stats,
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 97, in __init__
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]     self._initialize_kv_caches(vllm_config)
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 195, in _initialize_kv_caches
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]     self.model_executor.determine_available_memory())
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/abstract.py", line 85, in determine_available_memory
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/executor/uniproc_executor.py", line 83, in collective_rpc
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]     return [run_method(self.driver_worker, method, args, kwargs)]
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/utils/__init__.py", line 3121, in run_method
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]     return func(*args, **kwargs)
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 282, in determine_available_memory
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]     self.model_runner.profile_run()
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2718, in profile_run
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]     hidden_states = self._dummy_run(self.max_num_tokens,
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]     return func(*args, **kwargs)
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2682, in _dummy_run
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2429, in _generate_dummy_run_hidden_states
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]     print(f'hidden_states.shape in _generate_dummy_run_hidden_states is {hidden_states.shape}',flush=True)
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714]                                                                          ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658) ERROR 01-20 14:56:54 [core.py:714] AttributeError: 'NoneType' object has no attribute 'shape'
(EngineCore_DP1 pid=498658) Process EngineCore_DP1:
(EngineCore_DP1 pid=498658) Traceback (most recent call last):
(EngineCore_DP1 pid=498658)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP1 pid=498658)     self.run()
(EngineCore_DP1 pid=498658)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP1 pid=498658)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 718, in run_engine_core
(EngineCore_DP1 pid=498658)     raise e
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 701, in run_engine_core
(EngineCore_DP1 pid=498658)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=498658)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 989, in __init__
(EngineCore_DP1 pid=498658)     super().__init__(vllm_config, local_client, handshake_address,
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 504, in __init__
(EngineCore_DP1 pid=498658)     super().__init__(vllm_config, executor_class, log_stats,
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 97, in __init__
(EngineCore_DP1 pid=498658)     self._initialize_kv_caches(vllm_config)
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 195, in _initialize_kv_caches
(EngineCore_DP1 pid=498658)     self.model_executor.determine_available_memory())
(EngineCore_DP1 pid=498658)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/abstract.py", line 85, in determine_available_memory
(EngineCore_DP1 pid=498658)     return self.collective_rpc("determine_available_memory")
(EngineCore_DP1 pid=498658)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm/vllm/executor/uniproc_executor.py", line 83, in collective_rpc
(EngineCore_DP1 pid=498658)     return [run_method(self.driver_worker, method, args, kwargs)]
(EngineCore_DP1 pid=498658)             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm/vllm/utils/__init__.py", line 3121, in run_method
(EngineCore_DP1 pid=498658)     return func(*args, **kwargs)
(EngineCore_DP1 pid=498658)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 282, in determine_available_memory
(EngineCore_DP1 pid=498658)     self.model_runner.profile_run()
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2718, in profile_run
(EngineCore_DP1 pid=498658)     hidden_states = self._dummy_run(self.max_num_tokens,
(EngineCore_DP1 pid=498658)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(EngineCore_DP1 pid=498658)     return func(*args, **kwargs)
(EngineCore_DP1 pid=498658)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2682, in _dummy_run
(EngineCore_DP1 pid=498658)     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP1 pid=498658)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2429, in _generate_dummy_run_hidden_states
(EngineCore_DP1 pid=498658)     print(f'hidden_states.shape in _generate_dummy_run_hidden_states is {hidden_states.shape}',flush=True)
(EngineCore_DP1 pid=498658)                                                                          ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=498658) AttributeError: 'NoneType' object has no attribute 'shape'
(APIServer pid=498453) Traceback (most recent call last):
(APIServer pid=498453)   File "/usr/local/bin/vllm", line 7, in <module>
(APIServer pid=498453)     sys.exit(main())
(APIServer pid=498453)              ^^^^^^
(APIServer pid=498453)   File "/home/z30071871/t00791201/sources/vllm/vllm/entrypoints/cli/main.py", line 56, in main
(APIServer pid=498453)     args.dispatch_function(args)
(APIServer pid=498453)   File "/home/z30071871/t00791201/sources/vllm/vllm/entrypoints/cli/serve.py", line 57, in cmd
(APIServer pid=498453)     uvloop.run(run_server(args))
(APIServer pid=498453)   File "/usr/local/lib/python3.11/site-packages/uvloop/__init__.py", line 92, in run
(APIServer pid=498453)     return runner.run(wrapper())
(APIServer pid=498453)            ^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=498453)   File "/usr/local/lib/python3.11/asyncio/runners.py", line 118, in run
(APIServer pid=498453)     return self._loop.run_until_complete(task)
(APIServer pid=498453)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=498453)   File "uvloop/loop.pyx", line 1518, in uvloop.loop.Loop.run_until_complete
(APIServer pid=498453)   File "/usr/local/lib/python3.11/site-packages/uvloop/__init__.py", line 48, in wrapper
(APIServer pid=498453)     return await main
(APIServer pid=498453)            ^^^^^^^^^^
(APIServer pid=498453)   File "/home/z30071871/t00791201/sources/vllm/vllm/entrypoints/openai/api_server.py", line 1884, in run_server
(APIServer pid=498453)     await run_server_worker(listen_address, sock, args, **uvicorn_kwargs)
(APIServer pid=498453)   File "/home/z30071871/t00791201/sources/vllm/vllm/entrypoints/openai/api_server.py", line 1902, in run_server_worker
(APIServer pid=498453)     async with build_async_engine_client(
(APIServer pid=498453)   File "/usr/local/lib/python3.11/contextlib.py", line 210, in __aenter__
(APIServer pid=498453)     return await anext(self.gen)
(APIServer pid=498453)            ^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=498453)   File "/home/z30071871/t00791201/sources/vllm/vllm/entrypoints/openai/api_server.py", line 180, in build_async_engine_client
(APIServer pid=498453)     async with build_async_engine_client_from_engine_args(
(APIServer pid=498453)   File "/usr/local/lib/python3.11/contextlib.py", line 210, in __aenter__
(APIServer pid=498453)     return await anext(self.gen)
(APIServer pid=498453)            ^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=498453)   File "/home/z30071871/t00791201/sources/vllm/vllm/entrypoints/openai/api_server.py", line 225, in build_async_engine_client_from_engine_args
(APIServer pid=498453)     async_llm = AsyncLLM.from_vllm_config(
(APIServer pid=498453)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=498453)   File "/home/z30071871/t00791201/sources/vllm/vllm/utils/__init__.py", line 1571, in inner
(APIServer pid=498453)     return fn(*args, **kwargs)
(APIServer pid=498453)            ^^^^^^^^^^^^^^^^^^^
(APIServer pid=498453)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/async_llm.py", line 207, in from_vllm_config
(APIServer pid=498453)     return cls(
(APIServer pid=498453)            ^^^^
(APIServer pid=498453)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/async_llm.py", line 134, in __init__
(APIServer pid=498453)     self.engine_core = EngineCoreClient.make_async_mp_client(
(APIServer pid=498453)                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=498453)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core_client.py", line 101, in make_async_mp_client
(APIServer pid=498453)     return DPLBAsyncMPClient(*client_args)
(APIServer pid=498453)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=498453)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core_client.py", line 1125, in __init__
(APIServer pid=498453)     super().__init__(vllm_config, executor_class, log_stats,
(APIServer pid=498453)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core_client.py", line 975, in __init__
(APIServer pid=498453)     super().__init__(vllm_config, executor_class, log_stats,
(APIServer pid=498453)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core_client.py", line 769, in __init__
(APIServer pid=498453)     super().__init__(
(APIServer pid=498453)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core_client.py", line 448, in __init__
(APIServer pid=498453)     with launch_core_engines(vllm_config, executor_class,
(APIServer pid=498453)   File "/usr/local/lib/python3.11/contextlib.py", line 144, in __exit__
(APIServer pid=498453)     next(self.gen)
(APIServer pid=498453)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/utils.py", line 732, in launch_core_engines
(APIServer pid=498453)     wait_for_engine_startup(
(APIServer pid=498453)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/utils.py", line 787, in wait_for_engine_startup
(APIServer pid=498453)     raise RuntimeError("Engine core initialization failed. "
(APIServer pid=498453) RuntimeError: Engine core initialization failed. See root cause above. Failed core proc(s): {}
(APIServer pid=498453) [ERROR] 2026-01-20-14:57:00 (PID:498453, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception