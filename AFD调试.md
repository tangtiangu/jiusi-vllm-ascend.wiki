(EngineCore_DP0 pid=57081) INFO 03-23 20:48:51 [default_loader.py:308] Loading weights took 0.41 seconds
(EngineCore_DP1 pid=57082) INFO 03-23 20:48:51 [default_loader.py:308] Loading weights took 0.41 seconds
(EngineCore_DP0 pid=57081) INFO 03-23 20:48:51 [model_runner_v1.py:2694] Loading model weights took 1.6443 GB
(EngineCore_DP1 pid=57082) INFO 03-23 20:48:51 [model_runner_v1.py:2694] Loading model weights took 1.6443 GB
(EngineCore_DP1 pid=57082) INFO 03-23 20:48:52 [model_runner_v1.py:2564] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=57081) INFO 03-23 20:48:52 [model_runner_v1.py:2564] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=57081) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP0 pid=57081) INFO 03-23 20:48:57 [model_runner_v1.py:2594] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP1 pid=57082) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP1 pid=57082) INFO 03-23 20:48:57 [model_runner_v1.py:2594] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP0 pid=57081) INFO 03-23 20:48:57 [deepseek_v2.py:1643] forward_m2n deepseek_v2 layer_idx:0 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=57082) INFO 03-23 20:48:57 [deepseek_v2.py:1643] forward_m2n deepseek_v2 layer_idx:0 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=57081) INFO 03-23 20:48:57 [deepseek_v2.py:1680] ttg forward_m2n layer_idx:0, compute_gate:0
(EngineCore_DP1 pid=57082) INFO 03-23 20:48:57 [deepseek_v2.py:1680] ttg forward_m2n layer_idx:0, compute_gate:0
(EngineCore_DP0 pid=57081) [2026-03-23 20:48:57] INFO CAMP2PAFDConnector.py:264: Compute gate for layer_idx: 0, topk_weights: None, topk_idx: None
(EngineCore_DP1 pid=57082) [2026-03-23 20:48:57] INFO CAMP2PAFDConnector.py:264: Compute gate for layer_idx: 0, topk_weights: None, topk_idx: None
(EngineCore_DP0 pid=57081) INFO 03-23 20:48:57 [deepseek_v2.py:1643] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=57082) INFO 03-23 20:48:57 [deepseek_v2.py:1643] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 341, in determine_available_memory
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2664, in profile_run
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     super().profile_run()
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4577, in profile_run
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2596, in _dummy_run
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2239, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1929, in forward
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 372, in __call__
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     return self.forward(*args, **kwargs)
(EngineCore_DP0 pid=57081) (EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 341, in determine_available_memory
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2664, in profile_run
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     super().profile_run()
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4577, in profile_run
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2596, in _dummy_run
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2239, in _generate_dummy_run_hidden_states
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     return self._call_impl(*args, **kwargs)
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     return forward_call(*args, **kwargs)
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1929, in forward
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 372, in __call__
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]     return self.forward(*args, **kwargs)
(EngineCore_DP1 pid=57082) ERROR 03-23 20:48:57 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1658, in forward_m2n
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     layer.compute_attn_output(positions, hidden_states, residual)
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1467, in compute_attn_output
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     topk_weights, topk_ids = afd_connector.select_experts(
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]                              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 218, in select_experts
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     return torch.ops.vllm.cam_select_experts(
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]     return self._op(*args, **kwargs)
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68] RuntimeError: vllm::cam_select_experts() Expected a value of type 'str' for argument 'scoring_func' but instead found type 'float'.
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68] Position: 7
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68] Value: 1.0
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68] Declaration: vllm::cam_select_experts(Tensor hidden_states, Tensor router_logits, SymInt top_k, bool use_grouped_topk, bool renormalize, SymInt? topk_group, SymInt? num_expert_group, str scoring_func, float routed_scaling_factor, Tensor? e_score_correction_bias, bool mix_placement, SymInt num_logical_experts, SymInt num_shared_experts, SymInt global_num_experts) -> (Tensor, Tensor)
(EngineCore_DP0 pid=57081) ERROR 03-23 20:48:57 [patch_core.py:68] Cast error details: Unable to cast Python instance of type <class 'float'> to C++ type '?' (#define PYBIND11_DETAILED_ERROR_MESSAGES or compile in debug mode for details)