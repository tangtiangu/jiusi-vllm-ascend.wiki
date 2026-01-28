A侧日志：
(EngineCore_DP1 pid=69462) INFO 01-28 11:55:43 [model_runner_v1.py:2440] num_tokens is 20,num_tokens_across_dp is None
(EngineCore_DP0 pid=69461) INFO 01-28 11:55:44 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffccb58aa90>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=69462) INFO 01-28 11:55:44 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffc8068b590>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=69461) INFO 01-28 11:55:44 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:1 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP1 pid=69462) INFO 01-28 11:55:44 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:1 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP1 pid=69462) /home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py:659: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1578.)
(EngineCore_DP1 pid=69462)   object_tensor = torch.frombuffer(pickle.dumps(obj), dtype=torch.uint8)
(EngineCore_DP0 pid=69461) /home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py:659: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1578.)
(EngineCore_DP0 pid=69461)   object_tensor = torch.frombuffer(pickle.dumps(obj), dtype=torch.uint8)
(EngineCore_DP0 pid=69461) INFO 01-28 11:55:44 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:2 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffccb58aa90>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=69461) INFO 01-28 11:55:44 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:2 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP1 pid=69462) INFO 01-28 11:55:44 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:2 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffc8068b590>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=69462) INFO 01-28 11:55:44 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:2 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 347, in determine_available_memory
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2523, in profile_run
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     super().profile_run()
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 4576, in profile_run
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2455, in _dummy_run
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2126, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1849, in forward
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/compilation/decorators.py", line 372, in __call__
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     return self.forward(*args, **kwargs)
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1584, in forward_m2n
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     recv_hidden_states = afd_connector.recv_ffn_output(
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/distributed/NPUP2PAFDConnector.py", line 405, in recv_ffn_output
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     intermediate_tensors, work_list = self._recv_tensor_dict_async(
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/distributed/NPUP2PAFDConnector.py", line 233, in _recv_tensor_dict_async
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     recv_metadata_list = process_group.recv_object(src=src)
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py", line 687, in recv_object
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     rank_size = torch.distributed.recv(
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]                 ^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/distributed/c10d_logger.py", line 81, in wrapper
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/distributed/distributed_c10d.py", line 2520, in recv
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68]     work.wait()
(EngineCore_DP0 pid=69461) ERROR 01-28 11:55:46 [patch_core.py:68] RuntimeError: [/pytorch/third_party/gloo/gloo/transport/tcp/pair.cc:544] Connection closed by peer [127.0.0.1]:10154
(EngineCore_DP1 pid=69462) ERROR 01-28 11:55:47 [patch_core.py:68] EngineCore failed to start.


B侧错误日志：
(Worker_TP0_EP0 pid=69730) INFO 01-28 11:55:42 [worker.py:311] FFN worker loop started
(Worker_TP0_EP0 pid=69730) INFO 01-28 11:55:42 [worker.py:326] FFN server loop started in worker
(Worker_TP1_EP1 pid=69735) INFO 01-28 11:55:42 [worker.py:311] FFN worker loop started
(Worker_TP1_EP1 pid=69735) INFO 01-28 11:55:42 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=69730) ffn_forward,is_ubatch is False
(Worker_TP1_EP1 pid=69735) ffn_forward,is_ubatch is False
(Worker_TP0_EP0 pid=69730) npup2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP1_EP1 pid=69735) npup2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP0_EP0 pid=69730) ERROR 01-28 11:55:45 [worker.py:320] FFN worker loop error: Error computing FFN: Invalid function argument. Expected parameter `tensor` of type torch.Tensor
(Worker_TP0_EP0 pid=69730) ERROR 01-28 11:55:45 [worker.py:320]              but got <class 'vllm_ascend.ops.fused_moe.moe_comm_method.FusedExpertsResult'> instead.
(Worker_TP1_EP1 pid=69735) ERROR 01-28 11:55:45 [worker.py:320] FFN worker loop error: Error computing FFN: Invalid function argument. Expected parameter `tensor` of type torch.Tensor
(Worker_TP1_EP1 pid=69735) ERROR 01-28 11:55:45 [worker.py:320]              but got <class 'vllm_ascend.ops.fused_moe.moe_comm_method.FusedExpertsResult'> instead.
(Worker_TP0_EP0 pid=69730) Exception in thread Thread-3 (ffn_worker_loop):
(Worker_TP0_EP0 pid=69730) Traceback (most recent call last):
(Worker_TP0_EP0 pid=69730)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 154, in execute_model
(Worker_TP1_EP1 pid=69735) Exception in thread Thread-3 (ffn_worker_loop):
(Worker_TP1_EP1 pid=69735) Traceback (most recent call last):
(Worker_TP1_EP1 pid=69735)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 154, in execute_model
(Worker_TP0_EP0 pid=69730)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP1_EP1 pid=69735)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP0_EP0 pid=69730)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=69735)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=69730)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 419, in _ffn_forward
(Worker_TP1_EP1 pid=69735)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 419, in _ffn_forward
(Worker_TP0_EP0 pid=69730)     rank_ffn_output = self._run_ffn_computation(
(Worker_TP1_EP1 pid=69735)     rank_ffn_output = self._run_ffn_computation(
(Worker_TP0_EP0 pid=69730)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=69735)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=69730)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 474, in _run_ffn_computation
(Worker_TP1_EP1 pid=69735)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 474, in _run_ffn_computation
(Worker_TP0_EP0 pid=69730)     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=69735)     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=69730)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=69735)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=69730)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP1_EP1 pid=69735)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP1_EP1 pid=69735)     hidden_states = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=69730)     hidden_states = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=69730)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=69730)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP1_EP1 pid=69735)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=69735)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP0_EP0 pid=69730)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP1_EP1 pid=69735)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP0_EP0 pid=69730)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=69730)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1445, in compute_ffn_output
(Worker_TP1_EP1 pid=69735)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=69735)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1445, in compute_ffn_output
(Worker_TP0_EP0 pid=69730)     hidden_states = self.mlp.afd_forward(
(Worker_TP0_EP0 pid=69730)                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=69735)     hidden_states = self.mlp.afd_forward(
(Worker_TP0_EP0 pid=69730)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP1_EP1 pid=69735)                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=69735)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP0_EP0 pid=69730)     fused_moe_out = afd_connector.compute_moe(
(Worker_TP0_EP0 pid=69730)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=69735)     fused_moe_out = afd_connector.compute_moe(
(Worker_TP0_EP0 pid=69730)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/distributed/NPUP2PAFDConnector.py", line 468, in compute_moe
(Worker_TP1_EP1 pid=69735)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=69735)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/distributed/NPUP2PAFDConnector.py", line 468, in compute_moe
(Worker_TP0_EP0 pid=69730)     return experts.afd_ffn_compute(
(Worker_TP1_EP1 pid=69735)     return experts.afd_ffn_compute(
(Worker_TP0_EP0 pid=69730)            ^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=69730)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 617, in afd_ffn_compute
(Worker_TP1_EP1 pid=69735)            ^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=69735)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 617, in afd_ffn_compute
(Worker_TP0_EP0 pid=69730)     final_hidden_states = forward_context.moe_comm_method.finalize(
(Worker_TP1_EP1 pid=69735)     final_hidden_states = forward_context.moe_comm_method.finalize(
(Worker_TP0_EP0 pid=69730)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=69730)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/moe_comm_method.py", line 86, in finalize
(Worker_TP1_EP1 pid=69735)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=69735)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/moe_comm_method.py", line 86, in finalize
(Worker_TP0_EP0 pid=69730)     hidden_states = self.prepare_finalize.finalize(hidden_states,
(Worker_TP1_EP1 pid=69735)     hidden_states = self.prepare_finalize.finalize(hidden_states,
(Worker_TP0_EP0 pid=69730)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=69730)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/prepare_finalize.py", line 201, in finalize
(Worker_TP1_EP1 pid=69735)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=69735)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/prepare_finalize.py", line 201, in finalize
(Worker_TP0_EP0 pid=69730)     dist.all_gather(list(split_hidden_states), hidden_states,
(Worker_TP1_EP1 pid=69735)     dist.all_gather(list(split_hidden_states), hidden_states,
(Worker_TP0_EP0 pid=69730)   File "/usr/local/lib/python3.11/site-packages/torch/distributed/c10d_logger.py", line 81, in wrapper
(Worker_TP1_EP1 pid=69735)   File "/usr/local/lib/python3.11/site-packages/torch/distributed/c10d_logger.py", line 81, in wrapper
(Worker_TP1_EP1 pid=69735)     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=69730)     return func(*args, **kwargs)
(Worker_TP1_EP1 pid=69735)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=69730)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=69735)   File "/usr/local/lib/python3.11/site-packages/torch/distributed/distributed_c10d.py", line 3865, in all_gather
(Worker_TP0_EP0 pid=69730)   File "/usr/local/lib/python3.11/site-packages/torch/distributed/distributed_c10d.py", line 3865, in all_gather
(Worker_TP0_EP0 pid=69730)     _check_single_tensor(tensor, "tensor")
(Worker_TP1_EP1 pid=69735)     _check_single_tensor(tensor, "tensor")
(Worker_TP0_EP0 pid=69730)   File "/usr/local/lib/python3.11/site-packages/torch/distributed/distributed_c10d.py", line 1116, in _check_single_tensor
(Worker_TP1_EP1 pid=69735)   File "/usr/local/lib/python3.11/site-packages/torch/distributed/distributed_c10d.py", line 1116, in _check_single_tensor
(Worker_TP0_EP0 pid=69730)     raise TypeError(
(Worker_TP1_EP1 pid=69735)     raise TypeError(
(Worker_TP0_EP0 pid=69730) TypeError: Invalid function argument. Expected parameter `tensor` of type torch.Tensor
(Worker_TP1_EP1 pid=69735) TypeError: Invalid function argument. Expected parameter `tensor` of type torch.Tensor
(Worker_TP0_EP0 pid=69730)              but got <class 'vllm_ascend.ops.fused_moe.moe_comm_method.FusedExpertsResult'> instead.
(Worker_TP1_EP1 pid=69735)              but got <class 'vllm_ascend.ops.fused_moe.moe_comm_method.FusedExpertsResult'> instead.
(Worker_TP0_EP0 pid=69730) 
(Worker_TP1_EP1 pid=69735) 
(Worker_TP0_EP0 pid=69730) The above exception was the direct cause of the following exception:
(Worker_TP1_EP1 pid=69735) The above exception was the direct cause of the following exception:
(Worker_TP0_EP0 pid=69730) 
(Worker_TP1_EP1 pid=69735) 
(Worker_TP0_EP0 pid=69730) Traceback (most recent call last):
(Worker_TP0_EP0 pid=69730)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP1_EP1 pid=69735) Traceback (most recent call last):
(Worker_TP1_EP1 pid=69735)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP0_EP0 pid=69730)     self.run()
(Worker_TP1_EP1 pid=69735)     self.run()
(Worker_TP0_EP0 pid=69730)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(Worker_TP1_EP1 pid=69735)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(Worker_TP0_EP0 pid=69730)     self._target(*self._args, **self._kwargs)
(Worker_TP1_EP1 pid=69735)     self._target(*self._args, **self._kwargs)
(Worker_TP0_EP0 pid=69730)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 318, in ffn_worker_loop
(Worker_TP1_EP1 pid=69735)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 318, in ffn_worker_loop
(Worker_TP0_EP0 pid=69730)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP1_EP1 pid=69735)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP0_EP0 pid=69730)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(Worker_TP1_EP1 pid=69735)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(Worker_TP1_EP1 pid=69735)     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=69730)     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=69730)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=69735)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=69730)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 157, in execute_model
(Worker_TP1_EP1 pid=69735)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 157, in execute_model
(Worker_TP0_EP0 pid=69730)     raise ValueError(
(Worker_TP1_EP1 pid=69735)     raise ValueError(
(Worker_TP0_EP0 pid=69730) ValueError: Error computing FFN: Invalid function argument. Expected parameter `tensor` of type torch.Tensor
(Worker_TP1_EP1 pid=69735) ValueError: Error computing FFN: Invalid function argument. Expected parameter `tensor` of type torch.Tensor
(Worker_TP0_EP0 pid=69730)              but got <class 'vllm_ascend.ops.fused_moe.moe_comm_method.FusedExpertsResult'> instead.
(Worker_TP1_EP1 pid=69735)              but got <class 'vllm_ascend.ops.fused_moe.moe_comm_method.FusedExpertsResult'> instead.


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