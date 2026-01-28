A侧日志：
(EngineCore_DP1 pid=72849) INFO 01-28 12:31:52 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffcc8867090>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=72849) INFO 01-28 12:31:52 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:1 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP0 pid=72848) INFO 01-28 12:31:52 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffc734823d0>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=72848) INFO 01-28 12:31:52 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:1 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP1 pid=72849) /home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py:659: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1578.)
(EngineCore_DP1 pid=72849)   object_tensor = torch.frombuffer(pickle.dumps(obj), dtype=torch.uint8)
(EngineCore_DP0 pid=72848) /home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py:659: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1578.)
(EngineCore_DP0 pid=72848)   object_tensor = torch.frombuffer(pickle.dumps(obj), dtype=torch.uint8)
(EngineCore_DP1 pid=72849) INFO 01-28 12:31:53 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:2 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffcc8867090>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=72849) INFO 01-28 12:31:53 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:2 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP0 pid=72848) INFO 01-28 12:31:53 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:2 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffc734823d0>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=72848) INFO 01-28 12:31:53 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:2 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 347, in determine_available_memory
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2523, in profile_run
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     super().profile_run()
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 4576, in profile_run
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2455, in _dummy_run
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2126, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1849, in forward
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/compilation/decorators.py", line 372, in __call__
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     return self.forward(*args, **kwargs)
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1584, in forward_m2n
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     recv_hidden_states = afd_connector.recv_ffn_output(
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/distributed/NPUP2PAFDConnector.py", line 413, in recv_ffn_output
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     metadata.recv_handle_list = work_list
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68]     ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=72848) ERROR 01-28 12:31:53 [patch_core.py:68] AttributeError: 'NoneType' object has no attribute 'recv_handle_list'
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 347, in determine_available_memory
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2523, in profile_run
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     super().profile_run()
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 4576, in profile_run
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2455, in _dummy_run
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2126, in _generate_dummy_run_hidden_states
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     return self._call_impl(*args, **kwargs)
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     return forward_call(*args, **kwargs)
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1849, in forward
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/compilation/decorators.py", line 372, in __call__
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     return self.forward(*args, **kwargs)
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1584, in forward_m2n
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     recv_hidden_states = afd_connector.recv_ffn_output(
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/distributed/NPUP2PAFDConnector.py", line 413, in recv_ffn_output
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     metadata.recv_handle_list = work_list
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68]     ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=72849) ERROR 01-28 12:31:53 [patch_core.py:68] AttributeError: 'NoneType' object has no attribute 'recv_handle_list'
(EngineCore_DP0 pid=72848) Process EngineCore_DP0


拉起脚本：
ASCEND_RT_VISIBLE_DEVICES=0,1 vllm serve /home/t00791201/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --enforce-eager \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"npup2pconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=2,3 python -m vllm.entrypoints.afd_ffn_server /home/t00791201/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
    --afd-config '{"afd_connector":"npup2pconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_ffn_eager_cam.log