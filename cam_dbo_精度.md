h_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=398688) Error in _torch_cuda_wrapper: only integer tensors of a single element can be converted to an index
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714] EngineCore failed to start.
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714] Traceback (most recent call last):
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 701, in run_engine_core
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 989, in __init__
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     super().__init__(vllm_config, local_client, handshake_address,
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 504, in __init__
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     super().__init__(vllm_config, executor_class, log_stats,
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 97, in __init__
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     self._initialize_kv_caches(vllm_config)
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 195, in _initialize_kv_caches
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     self.model_executor.determine_available_memory())
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/abstract.py", line 85, in determine_available_memory
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/executor/uniproc_executor.py", line 83, in collective_rpc
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     return [run_method(self.driver_worker, method, args, kwargs)]
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/utils/__init__.py", line 3121, in run_method
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     return func(*args, **kwargs)
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 281, in determine_available_memory
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     self.model_runner.profile_run()
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2718, in profile_run
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     hidden_states = self._dummy_run(self.max_num_tokens,
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     return func(*args, **kwargs)
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2682, in _dummy_run
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2425, in _generate_dummy_run_hidden_states
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/usr/local/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     return func(*args, **kwds)
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 126, in __call__
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     return super().__call__(*args, **kwargs)
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/worker/gpu_ubatch_wrapper.py", line 413, in __call__
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     ubatch_metadata = self._make_ubatch_metadata(
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/worker/gpu_ubatch_wrapper.py", line 287, in _make_ubatch_metadata
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     ubatch_dp_metadata = DPMetadata.make(
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]                          ^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/forward_context.py", line 240, in make
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     num_tokens_across_dp_cpu = DPMetadata.num_tokens_across_dp(
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]                                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/forward_context.py", line 111, in num_tokens_across_dp
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]     num_tokens_tensor = torch.tensor(num_tokens_across_dp,
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714]                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=398688) ERROR 01-14 11:39:23 [core.py:714] TypeError: only integer tensors of a single element can be converted to an index
(EngineCore_DP1 pid=398688) Process EngineCore_DP1: