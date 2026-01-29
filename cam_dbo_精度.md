A侧日志：
(EngineCore_DP0 pid=132518) 
(EngineCore_DP0 pid=132518) INFO 01-29 12:30:20 [default_loader.py:308] Loading weights took 0.49 seconds
(EngineCore_DP1 pid=132519) INFO 01-29 12:30:20 [default_loader.py:308] Loading weights took 0.53 seconds
(EngineCore_DP0 pid=132518) INFO 01-29 12:30:20 [model_runner_v1.py:2553] Loading model weights took 1.7636 GB
(EngineCore_DP1 pid=132519) INFO 01-29 12:30:20 [model_runner_v1.py:2553] Loading model weights took 1.7636 GB
(EngineCore_DP0 pid=132518) INFO 01-29 12:30:21 [model_runner_v1.py:2316] dummy_run: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=132518) INFO 01-29 12:30:21 [model_runner_v1.py:2319] afd_connector.rank in dummy_run is 0
(EngineCore_DP1 pid=132519) INFO 01-29 12:30:21 [model_runner_v1.py:2316] dummy_run: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=132519) INFO 01-29 12:30:21 [model_runner_v1.py:2319] afd_connector.rank in dummy_run is 1
(EngineCore_DP0 pid=132518) INFO 01-29 12:30:25 [model_runner_v1.py:2321] afd_connector.rank in dummy_run is 0, should_ubatch in dummy_run  is True
(EngineCore_DP0 pid=132518) INFO 01-29 12:30:25 [model_runner_v1.py:2442] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=132518) INFO 01-29 12:30:25 [model_runner_v1.py:2171] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=132518) INFO 01-29 12:30:25 [model_runner_v1.py:2126] ttg generate_dummy_run_hidden_states input_ids: tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
(EngineCore_DP0 pid=132518) INFO 01-29 12:30:25 [model_runner_v1.py:2126]        device='npu:0', dtype=torch.int32)
(EngineCore_DP0 pid=132518) [2026-01-29 12:30:25] INFO npu_ubatch_wrapper.py:363: ttg ubatch_wrapper call: ubatch_slices is [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 347, in determine_available_memory
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2525, in profile_run
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]     super().profile_run()
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 4576, in profile_run
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2457, in _dummy_run
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2131, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]     logger.info(f'ttg generate_dummy_run_hidden_states hidden_states.shape in is {hidden_states.shape}')
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68]                                                                                   ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518) ERROR 01-29 12:30:25 [patch_core.py:68] AttributeError: 'NoneType' object has no attribute 'shape'
(EngineCore_DP1 pid=132519) INFO 01-29 12:30:26 [model_runner_v1.py:2321] afd_connector.rank in dummy_run is 1, should_ubatch in dummy_run  is True
(EngineCore_DP1 pid=132519) INFO 01-29 12:30:26 [model_runner_v1.py:2442] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=132519) INFO 01-29 12:30:26 [model_runner_v1.py:2171] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=132519) INFO 01-29 12:30:26 [model_runner_v1.py:2126] ttg generate_dummy_run_hidden_states input_ids: tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
(EngineCore_DP1 pid=132519) INFO 01-29 12:30:26 [model_runner_v1.py:2126]        device='npu:0', dtype=torch.int32)
(EngineCore_DP1 pid=132519) [2026-01-29 12:30:26] INFO npu_ubatch_wrapper.py:363: ttg ubatch_wrapper call: ubatch_slices is [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 347, in determine_available_memory
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2525, in profile_run
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]     super().profile_run()
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 4576, in profile_run
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2457, in _dummy_run
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2131, in _generate_dummy_run_hidden_states
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]     logger.info(f'ttg generate_dummy_run_hidden_states hidden_states.shape in is {hidden_states.shape}')
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68]                                                                                   ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519) ERROR 01-29 12:30:26 [patch_core.py:68] AttributeError: 'NoneType' object has no attribute 'shape'
(EngineCore_DP0 pid=132518) Process EngineCore_DP0:
(EngineCore_DP0 pid=132518) Traceback (most recent call last):
(EngineCore_DP0 pid=132518)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=132518)     self.run()
(EngineCore_DP0 pid=132518)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=132518)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=132518)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP0 pid=132518)     raise e
(EngineCore_DP0 pid=132518)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=132518)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=132518)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=132518)     super().__init__(
(EngineCore_DP0 pid=132518)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=132518)     super().__init__(
(EngineCore_DP0 pid=132518)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=132518)     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=132518)                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=132518)     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=132518)                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=132518)     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=132518)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=132518)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=132518)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=132518)     return func(*args, **kwargs)
(EngineCore_DP0 pid=132518)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=132518)     return func(*args, **kwargs)
(EngineCore_DP0 pid=132518)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 347, in determine_available_memory
(EngineCore_DP0 pid=132518)     self.model_runner.profile_run()
(EngineCore_DP0 pid=132518)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2525, in profile_run
(EngineCore_DP0 pid=132518)     super().profile_run()
(EngineCore_DP0 pid=132518)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 4576, in profile_run
(EngineCore_DP0 pid=132518)     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=132518)                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=132518)     return func(*args, **kwargs)
(EngineCore_DP0 pid=132518)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2457, in _dummy_run
(EngineCore_DP0 pid=132518)     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=132518)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2131, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=132518)     logger.info(f'ttg generate_dummy_run_hidden_states hidden_states.shape in is {hidden_states.shape}')
(EngineCore_DP0 pid=132518)                                                                                   ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=132518) AttributeError: 'NoneType' object has no attribute 'shape'
(EngineCore_DP1 pid=132519) Process EngineCore_DP1:
(EngineCore_DP1 pid=132519) Traceback (most recent call last):
(EngineCore_DP1 pid=132519)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP1 pid=132519)     self.run()
(EngineCore_DP1 pid=132519)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP1 pid=132519)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=132519)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP1 pid=132519)     raise e
(EngineCore_DP1 pid=132519)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=132519)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=132519)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=132519)     super().__init__(
(EngineCore_DP1 pid=132519)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=132519)     super().__init__(
(EngineCore_DP1 pid=132519)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP1 pid=132519)     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP1 pid=132519)                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP1 pid=132519)     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP1 pid=132519)                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP1 pid=132519)     return self.collective_rpc("determine_available_memory")
(EngineCore_DP1 pid=132519)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP1 pid=132519)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP1 pid=132519)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP1 pid=132519)     return func(*args, **kwargs)
(EngineCore_DP1 pid=132519)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=132519)     return func(*args, **kwargs)
(EngineCore_DP1 pid=132519)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 347, in determine_available_memory
(EngineCore_DP1 pid=132519)     self.model_runner.profile_run()
(EngineCore_DP1 pid=132519)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2525, in profile_run
(EngineCore_DP1 pid=132519)     super().profile_run()
(EngineCore_DP1 pid=132519)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 4576, in profile_run
(EngineCore_DP1 pid=132519)     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP1 pid=132519)                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=132519)     return func(*args, **kwargs)
(EngineCore_DP1 pid=132519)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2457, in _dummy_run
(EngineCore_DP1 pid=132519)     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP1 pid=132519)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2131, in _generate_dummy_run_hidden_states
(EngineCore_DP1 pid=132519)     logger.info(f'ttg generate_dummy_run_hidden_states hidden_states.shape in is {hidden_states.shape}')
(EngineCore_DP1 pid=132519)                                                                                   ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=132519) AttributeError: 'NoneType' object has no attribute 'shape'
(APIServer pid=132311) Traceback (most recent call last):
(APIServer pid=132311)   File "/usr/local/bin/vllm", line 7, in <module>
(APIServer pid=132311)     sys.exit(main())
(APIServer pid=132311)              ^^^^^^
(APIServer pid=132311)   File "/home/z30071871/ttg_test/sources/vllm/vllm/entrypoints/cli/main.py", line 75, in main
(APIServer pid=132311)     args.dispatch_function(args)
(APIServer pid=132311)   File "/home/z30071871/ttg_test/sources/vllm/vllm/entrypoints/cli/serve.py", line 60, in cmd
(APIServer pid=132311)     uvloop.run(run_server(args))
(APIServer pid=132311)   File "/usr/local/lib/python3.11/site-packages/uvloop/__init__.py", line 92, in run
(APIServer pid=132311)     return runner.run(wrapper())
(APIServer pid=132311)            ^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=132311)   File "/usr/local/lib/python3.11/asyncio/runners.py", line 118, in run
(APIServer pid=132311)     return self._loop.run_until_complete(task)
(APIServer pid=132311)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=132311)   File "uvloop/loop.pyx", line 1518, in uvloop.loop.Loop.run_until_complete
(APIServer pid=132311)   File "/usr/local/lib/python3.11/site-packages/uvloop/__init__.py", line 48, in wrapper
(APIServer pid=132311)     return await main
(APIServer pid=132311)            ^^^^^^^^^^
(APIServer pid=132311)   File "/home/z30071871/ttg_test/sources/vllm/vllm/entrypoints/openai/api_server.py", line 1398, in run_server
(APIServer pid=132311)     await run_server_worker(listen_address, sock, args, **uvicorn_kwargs)
(APIServer pid=132311)   File "/home/z30071871/ttg_test/sources/vllm/vllm/entrypoints/openai/api_server.py", line 1416, in run_server_worker
(APIServer pid=132311)     async with build_async_engine_client(
(APIServer pid=132311)   File "/usr/local/lib/python3.11/contextlib.py", line 210, in __aenter__
(APIServer pid=132311)     return await anext(self.gen)
(APIServer pid=132311)            ^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=132311)   File "/home/z30071871/ttg_test/sources/vllm/vllm/entrypoints/openai/api_server.py", line 172, in build_async_engine_client
(APIServer pid=132311)     async with build_async_engine_client_from_engine_args(
(APIServer pid=132311)   File "/usr/local/lib/python3.11/contextlib.py", line 210, in __aenter__
(APIServer pid=132311)     return await anext(self.gen)
(APIServer pid=132311)            ^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=132311)   File "/home/z30071871/ttg_test/sources/vllm/vllm/entrypoints/openai/api_server.py", line 213, in build_async_engine_client_from_engine_args
(APIServer pid=132311)     async_llm = AsyncLLM.from_vllm_config(
(APIServer pid=132311)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=132311)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/async_llm.py", line 215, in from_vllm_config
(APIServer pid=132311)     return cls(
(APIServer pid=132311)            ^^^^
(APIServer pid=132311)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/async_llm.py", line 134, in __init__
(APIServer pid=132311)     self.engine_core = EngineCoreClient.make_async_mp_client(
(APIServer pid=132311)                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=132311)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core_client.py", line 120, in make_async_mp_client
(APIServer pid=132311)     return DPLBAsyncMPClient(*client_args)
(APIServer pid=132311)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=132311)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core_client.py", line 1192, in __init__
(APIServer pid=132311)     super().__init__(
(APIServer pid=132311)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core_client.py", line 1033, in __init__
(APIServer pid=132311)     super().__init__(
(APIServer pid=132311)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core_client.py", line 820, in __init__
(APIServer pid=132311)     super().__init__(
(APIServer pid=132311)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core_client.py", line 477, in __init__
(APIServer pid=132311)     with launch_core_engines(vllm_config, executor_class, log_stats) as (
(APIServer pid=132311)   File "/usr/local/lib/python3.11/contextlib.py", line 144, in __exit__
(APIServer pid=132311)     next(self.gen)
(APIServer pid=132311)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/utils.py", line 903, in launch_core_engines
(APIServer pid=132311)     wait_for_engine_startup(
(APIServer pid=132311)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/utils.py", line 962, in wait_for_engine_startup
(APIServer pid=132311)     raise RuntimeError(
(APIServer pid=132311) RuntimeError: Engine core initialization failed. See root cause above. Failed core proc(s): {}
(APIServer pid=132311) [ERROR] 2026-01-29-12:30:33 (PID:132311, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception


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
    --enforce-eager \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"npup2pconnector", "afd_role": "attention", "num_afd_stages":"2","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "False", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=2,3 python -m vllm.entrypoints.afd_ffn_server /home/t00791201/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
	--ubatch-size 2\
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
    --afd-config '{"afd_connector":"npup2pconnector", "num_afd_stages":"2", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "False", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_ffn_eager_cam.log
