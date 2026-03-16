(EngineCore_DP5 pid=351990) Set TORCHDYNAMO_VERBOSE=1 for the internal stack trace (please do this especially if you're reporting a bug to PyTorch). For even more developer context, set TORCH_LOGS="+dynamo"
(EngineCore_DP5 pid=351990) 
(EngineCore_DP5 pid=351990) Exception in thread Thread-3 (_ubatch_thread):
(EngineCore_DP5 pid=351990) Traceback (most recent call last):
(EngineCore_DP5 pid=351990)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP5 pid=351990)     self.run()
(EngineCore_DP5 pid=351990)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP5 pid=351990)     self._target(*self._args, **self._kwargs)
(EngineCore_DP5 pid=351990)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP5 pid=351990)     return func(*args, **kwargs)
(EngineCore_DP5 pid=351990)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 195, in _ubatch_thread
(EngineCore_DP5 pid=351990)     model_output = model(
(EngineCore_DP5 pid=351990)                    ^^^^^^
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 526, in __call__
(EngineCore_DP5 pid=351990)     output = TorchCompileWithNoGuardsWrapper.__call__(self, *args, **kwargs)
(EngineCore_DP5 pid=351990)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 218, in __call__
(EngineCore_DP5 pid=351990)     return self._call_with_optional_nvtx_range(
(EngineCore_DP5 pid=351990)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 109, in _call_with_optional_nvtx_range
(EngineCore_DP5 pid=351990)     return callable_fn(*args, **kwargs)
(EngineCore_DP5 pid=351990)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 745, in compile_wrapper
(EngineCore_DP5 pid=351990)     raise e.with_traceback(None) from e.__cause__  # User compiler error
(EngineCore_DP5 pid=351990)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) torch._dynamo.exc.Unsupported: Data-dependent assertion failed (cannot compile partial graph)
(EngineCore_DP5 pid=351990)   Explanation: Dynamo has determined when encountering a data-dependent assert failure that it should not compile the partial graph.
(EngineCore_DP5 pid=351990)   Hint: This graph break is fundamental - it is unlikely that Dynamo will ever be able to trace through your code. Consider finding a workaround.
(EngineCore_DP5 pid=351990)   Hint: Use `torch._assert()` to raise a hard AssertionError when the check fails. This error will propagate back the user code that called the compiled function (i.e. Dynamo will not trace any exception handling).
(EngineCore_DP5 pid=351990)   Hint: Remove the assert statement.
(EngineCore_DP5 pid=351990)   Hint: Move the assert statement outside of any context managers in order to graph break with partial graph compilation (if fullgraph=False).
(EngineCore_DP5 pid=351990) 
(EngineCore_DP5 pid=351990)   Developer debug context: value: ConstantVariable(bool: False)
(EngineCore_DP5 pid=351990) 
(EngineCore_DP5 pid=351990) 
(EngineCore_DP5 pid=351990) from user code:
(EngineCore_DP5 pid=351990)    File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP5 pid=351990)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1623, in forward_m2n
(EngineCore_DP5 pid=351990)     layer.compute_attn_output(positions, hidden_states, residual)
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1424, in compute_attn_output
(EngineCore_DP5 pid=351990)     topk_weights, topk_ids = afd_connector.select_experts(
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 218, in select_experts
(EngineCore_DP5 pid=351990)     return select_experts(
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/experts_selector.py", line 89, in select_experts
(EngineCore_DP5 pid=351990)     topk_weights, topk_ids = _native_select_experts(
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/experts_selector.py", line 307, in _native_select_experts
(EngineCore_DP5 pid=351990)     return _select_expert_use_group_topk(
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/experts_selector.py", line 194, in _select_expert_use_group_topk
(EngineCore_DP5 pid=351990)     assert topk_group is not None
(EngineCore_DP5 pid=351990) 
(EngineCore_DP5 pid=351990) Set TORCHDYNAMO_VERBOSE=1 for the internal stack trace (please do this especially if you're reporting a bug to PyTorch). For even more developer context, set TORCH_LOGS="+dynamo"
(EngineCore_DP5 pid=351990) 
(EngineCore_DP5 pid=351990) self.use_aclgraph in CAMP2PAFDConnector is True
(EngineCore_DP5 pid=351990) world_size = 16, world_rank = 13
(EngineCore_DP5 pid=351990) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     super().__init__(
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     super().__init__(
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 340, in determine_available_memory
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2665, in profile_run
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     super().profile_run()
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4577, in profile_run
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2597, in _dummy_run
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2239, in _generate_dummy_run_hidden_states
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     return func(*args, **kwds)
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 446, in __call__
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     return self._run_ubatches(ubatch_metadata, self.model)
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     return func(*args, **kwds)
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 226, in _run_ubatches
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]     result = torch.cat(sorted_results, dim=0)
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) ERROR 03-16 19:17:17 [patch_core.py:68] RuntimeError: torch.cat(): expected a non-empty list of Tensors
(EngineCore_DP5 pid=351990) Process EngineCore_DP5:
(EngineCore_DP5 pid=351990) Traceback (most recent call last):
(EngineCore_DP5 pid=351990)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP5 pid=351990)     self.run()
(EngineCore_DP5 pid=351990)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP5 pid=351990)     self._target(*self._args, **self._kwargs)
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP5 pid=351990)     raise e
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP5 pid=351990)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP5 pid=351990)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP5 pid=351990)     super().__init__(
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP5 pid=351990)     super().__init__(
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP5 pid=351990)     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP5 pid=351990)                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP5 pid=351990)     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP5 pid=351990)                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP5 pid=351990)     return self.collective_rpc("determine_available_memory")
(EngineCore_DP5 pid=351990)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP5 pid=351990)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP5 pid=351990)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP5 pid=351990)     return func(*args, **kwargs)
(EngineCore_DP5 pid=351990)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP5 pid=351990)     return func(*args, **kwargs)
(EngineCore_DP5 pid=351990)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 340, in determine_available_memory
(EngineCore_DP5 pid=351990)     self.model_runner.profile_run()
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2665, in profile_run
(EngineCore_DP5 pid=351990)     super().profile_run()
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4577, in profile_run
(EngineCore_DP5 pid=351990)     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP5 pid=351990)                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP5 pid=351990)     return func(*args, **kwargs)
(EngineCore_DP5 pid=351990)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2597, in _dummy_run
(EngineCore_DP5 pid=351990)     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP5 pid=351990)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2239, in _generate_dummy_run_hidden_states
(EngineCore_DP5 pid=351990)     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP5 pid=351990)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/usr/local/python3.11.13/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore_DP5 pid=351990)     return func(*args, **kwds)
(EngineCore_DP5 pid=351990)            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 446, in __call__
(EngineCore_DP5 pid=351990)     return self._run_ubatches(ubatch_metadata, self.model)
(EngineCore_DP5 pid=351990)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/usr/local/python3.11.13/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore_DP5 pid=351990)     return func(*args, **kwds)
(EngineCore_DP5 pid=351990)            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 226, in _run_ubatches
(EngineCore_DP5 pid=351990)     result = torch.cat(sorted_results, dim=0)
(EngineCore_DP5 pid=351990)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP5 pid=351990) RuntimeError: torch.cat(): expected a non-empty list of Tensors
