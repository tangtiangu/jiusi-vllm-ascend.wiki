(EngineCore_DP0 pid=298390) INFO 01-12 11:26:41 [model_runner_v1.py:2566] dummy_run, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=298390) /home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py:299: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1577.)
(EngineCore_DP0 pid=298390)   object_tensor = torch.frombuffer(pickle.dumps(data), dtype=torch.uint8)
(EngineCore_DP1 pid=298391) INFO 01-12 11:26:41 [dp_utils.py:149] jcz _synchronize_dp_ranks should_ubatch:True num_tokens_after_padding:tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=298391) INFO 01-12 11:26:41 [model_runner_v1.py:2566] dummy_run, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=298391) /home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py:299: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1577.)
(EngineCore_DP1 pid=298391)   object_tensor = torch.frombuffer(pickle.dumps(data), dtype=torch.uint8)
(EngineCore_DP0 pid=298390) INFO 01-12 11:26:48 [model_runner_v1.py:2585] yxj dummy_run, max_query_len: 20
(EngineCore_DP0 pid=298390) WARNING 01-12 11:26:48 [cudagraph_dispatcher.py:106] cudagraph dispatching keys are not initialized. No cudagraph will be used.
(EngineCore_DP0 pid=298390) yxj num_tokens is 10,num_tokens_across_dp is tensor([10, 10], dtype=torch.int32)
(EngineCore_DP0 pid=298390) INFO 01-12 11:26:48 [model_runner_v1.py:2460] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=298391) INFO 01-12 11:26:48 [model_runner_v1.py:2585] yxj dummy_run, max_query_len: 20
(EngineCore_DP1 pid=298391) WARNING 01-12 11:26:48 [cudagraph_dispatcher.py:106] cudagraph dispatching keys are not initialized. No cudagraph will be used.
(EngineCore_DP1 pid=298391) yxj num_tokens is 10,num_tokens_across_dp is tensor([10, 10], dtype=torch.int32)
(EngineCore_DP1 pid=298391) INFO 01-12 11:26:48 [model_runner_v1.py:2460] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=298390) INFO 01-12 11:26:49 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0, 10], afd_reqs_start_loc=[0, 10], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcd09d48d0>, afd_tokens_lens=[10, 10], num_of_stages=2) hidden_states:torch.Size([10, 2048])
(EngineCore_DP0 pid=298390) INFO 01-12 11:26:49 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:1 start_loc:[0, 10] start_idx:0 end_idx:10 stage_idx:0
(EngineCore_DP0 pid=298390) INFO 01-12 11:26:49 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0, 10], afd_reqs_start_loc=[0, 10], afd_stage_idx=1, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcd09d48d0>, afd_tokens_lens=[10, 10], num_of_stages=2) hidden_states:torch.Size([10, 2048])
(EngineCore_DP0 pid=298390) INFO 01-12 11:26:49 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:1 start_loc:[0, 10] start_idx:10 end_idx:20 stage_idx:1
(EngineCore_DP0 pid=298390) INFO 01-12 11:26:49 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:2 metadata:AFDMetadata(afd_tokens_start_loc=[0, 10], afd_reqs_start_loc=[0, 10], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcd09d48d0>, afd_tokens_lens=[10, 10], num_of_stages=2) hidden_states:torch.Size([10, 2048])
(EngineCore_DP0 pid=298390) INFO 01-12 11:26:49 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:2 start_loc:[0, 10] start_idx:0 end_idx:10 stage_idx:0
(EngineCore_DP0 pid=298390) Exception in thread Thread-2 (_ubatch_thread):
[ERROR] CAM A2E1 opkernel rank = 2 dynamicQuant 0 magic 0 batchSize 10 topk 8 expertRankSize 2 attentionRankSize 2 sharedExpertNum 0 totalExpertNum 64             loadBalancingRankNum 1 loadBalancingThreshold 0 aivAlgNum 48 ubSize 196352
[ERROR] CAM A2E1 opkernel rank = 2 dynamicQuant 0 magic 0 batchSize 10 topk 8 expertRankSize 2 attentionRankSize 2 sharedExpertNum 0 totalExpertNum 64             loadBalancingRankNum 1 loadBalancingThreshold 0 aivAlgNum 48 ubSize 196352
(EngineCore_DP0 pid=298390) Traceback (most recent call last):
(EngineCore_DP0 pid=298390)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=298390) INFO 01-12 11:26:49 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:2 metadata:AFDMetadata(afd_tokens_start_loc=[0, 10], afd_reqs_start_loc=[0, 10], afd_stage_idx=1, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcd09d48d0>, afd_tokens_lens=[10, 10], num_of_stages=2) hidden_states:torch.Size([10, 2048])
(EngineCore_DP0 pid=298390) INFO 01-12 11:26:49 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:2 start_loc:[0, 10] start_idx:10 end_idx:20 stage_idx:1
(EngineCore_DP0 pid=298390) Exception in thread Thread-3 (_ubatch_thread):
(EngineCore_DP0 pid=298390) Traceback (most recent call last):
(EngineCore_DP0 pid=298390)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=298390)     self.run()
(EngineCore_DP0 pid=298390)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=298390)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=298390)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(EngineCore_DP0 pid=298390)     return func(*args, **kwargs)
(EngineCore_DP0 pid=298390)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=298390)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 230, in _ubatch_thread
(EngineCore_DP0 pid=298390)     self.run()
(EngineCore_DP0 pid=298390)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=298390)     model_output = model(
(EngineCore_DP0 pid=298390)                    ^^^^^^
(EngineCore_DP0 pid=298390)   File "/home/z30071871/t00791201/sources/vllm/vllm/compilation/decorators.py", line 225, in __call__
(EngineCore_DP0 pid=298390)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=298390)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(EngineCore_DP0 pid=298390)     return self.forward(*args, **kwargs)
(EngineCore_DP0 pid=298390)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=298390)   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1099, in forward
(EngineCore_DP0 pid=298390)     return func(*args, **kwargs)
(EngineCore_DP0 pid=298390)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=298390)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 230, in _ubatch_thread
(EngineCore_DP0 pid=298390)     model_output = model(
(EngineCore_DP0 pid=298390)                    ^^^^^^
(EngineCore_DP0 pid=298390)   File "/home/z30071871/t00791201/sources/vllm/vllm/compilation/decorators.py", line 225, in __call__
(EngineCore_DP0 pid=298390)     return self.forward(*args, **kwargs)
(EngineCore_DP0 pid=298390)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=298390)   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1099, in forward
(EngineCore_DP0 pid=298390)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata)
(EngineCore_DP0 pid=298390)                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=298390)   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1026, in forward_m2n
(EngineCore_DP0 pid=298390)     work.wait()
(EngineCore_DP0 pid=298390)     ^^^^^^^^^
(EngineCore_DP0 pid=298390) AttributeError: 'Tensor' object has no attribute 'wait'
(EngineCore_DP0 pid=298390)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata)
(EngineCore_DP0 pid=298390)                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=298390)   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1026, in forward_m2n
(EngineCore_DP0 pid=298390)     work.wait()
(EngineCore_DP0 pid=298390)     ^^^^^^^^^
(EngineCore_DP0 pid=298390) AttributeError: 'Tensor' object has no attribute 'wait'