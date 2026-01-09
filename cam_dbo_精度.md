(Worker_TP1_EP1 pid=274779) INFO 01-09 15:40:05 [worker_v1.py:263] FFN server loop started in worker
(Worker_TP0_EP0 pid=274774) INFO 01-09 15:40:05 [worker_v1.py:263] FFN server loop started in worker
(Worker_TP0_EP0 pid=274774) INFO 01-09 15:40:05 [worker_v1.py:249] FFN worker loop started
(Worker_TP0_EP0 pid=274774) src in recv_metadata is 2
(Worker_TP0_EP0 pid=274774) self.p2p_rank in recv_metadata is 0
(Worker_TP0_EP0 pid=274774) self.min_size in recv_metadata is 2
(Worker_TP0_EP0 pid=274774) ffn_forward,is_ubatch is True
(Worker_TP1_EP1 pid=274779) INFO 01-09 15:40:05 [worker_v1.py:249] FFN worker loop started
(Worker_TP0_EP0 pid=274774) ERROR 01-09 15:40:05 [worker_v1.py:257] FFN worker loop error: Error computing FFN: npu::cam_a2e() is missing value for argument 'sharedExpertNum'. Declaration: npu::cam_a2e(Tensor expandX, Tensor expertIds, Tensor scales, Tensor commArgs, Tensor expandXOutDType, int commId, int batchSize, int hiddenSize, int topk, int expertRankSize, int attentionRankSize, int sharedExpertNum, int totalExpertNum, int rank, int loadBalancingRankNum, int loadBalancingThreshold, int dynamicQuant, str groupEp, int aivNum) -> (Tensor, Tensor, Tensor, Tensor, Tensor, Tensor, Tensor, Tensor)
(Worker_TP0_EP0 pid=274774) Exception in thread Thread-4 (ffn_worker_loop):
(Worker_TP0_EP0 pid=274774) Traceback (most recent call last):
(Worker_TP0_EP0 pid=274774)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 153, in execute_model
(Worker_TP0_EP0 pid=274774)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP0_EP0 pid=274774)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=274774)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 414, in _ffn_forward
(Worker_TP0_EP0 pid=274774)     output1, afdConnectorMetadata = self.connector.recv_attn_output(metadata=cam_afdconnector_data, ubatch_idx=ubatch_idx)
(Worker_TP0_EP0 pid=274774)                                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=274774)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 293, in recv_attn_output
(Worker_TP0_EP0 pid=274774)     outputs = torch_npu.cam_a2e(expandX = torch.tensor([], dtype=torch.bfloat16, device='npu'),
(Worker_TP0_EP0 pid=274774)               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=274774)   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1158, in __call__
(Worker_TP0_EP0 pid=274774)     return self._op(*args, **(kwargs or {}))
(Worker_TP0_EP0 pid=274774)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=274774) RuntimeError: npu::cam_a2e() is missing value for argument 'sharedExpertNum'. Declaration: npu::cam_a2e(Tensor expandX, Tensor expertIds, Tensor scales, Tensor commArgs, Tensor expandXOutDType, int commId, int batchSize, int hiddenSize, int topk, int expertRankSize, int attentionRankSize, int sharedExpertNum, int totalExpertNum, int rank, int loadBalancingRankNum, int loadBalancingThreshold, int dynamicQuant, str groupEp, int aivNum) -> (Tensor, Tensor, Tensor, Tensor, Tensor, Tensor, Tensor, Tensor)
(Worker_TP0_EP0 pid=274774) 
(Worker_TP0_EP0 pid=274774) The above exception was the direct cause of the following exception:
(Worker_TP0_EP0 pid=274774) 
(Worker_TP0_EP0 pid=274774) Traceback (most recent call last):
(Worker_TP0_EP0 pid=274774)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP0_EP0 pid=274774)     self.run()
(Worker_TP0_EP0 pid=274774)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(Worker_TP0_EP0 pid=274774)     self._target(*self._args, **self._kwargs)
(Worker_TP0_EP0 pid=274774)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 255, in ffn_worker_loop
(Worker_TP0_EP0 pid=274774)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP0_EP0 pid=274774)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(Worker_TP0_EP0 pid=274774)     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=274774)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=274774)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 156, in execute_model
(Worker_TP0_EP0 pid=274774)     raise ValueError(
(Worker_TP0_EP0 pid=274774) ValueError: Error computing FFN: npu::cam_a2e() is missing value for argument 'sharedExpertNum'. Declaration: npu::cam_a2e(Tensor expandX, Tensor expertIds, Tensor scales, Tensor commArgs, Tensor expandXOutDType, int commId, int batchSize, int hiddenSize, int topk, int expertRankSize, int attentionRankSize, int sharedExpertNum, int totalExpertNum, int rank, int loadBalancingRankNum, int loadBalancingThreshold, int dynamicQuant, str groupEp, int aivNum) -> (Tensor, Tensor, Tensor, Tensor, Tensor, Tensor, Tensor, Tensor)
(Worker_TP1_EP1 pid=274779) src in recv_metadata is 3
(Worker_TP1_EP1 pid=274779) self.p2p_rank in recv_metadata is 1
(Worker_TP1_EP1 pid=274779) self.min_size in recv_metadata is 2
(Worker_TP1_EP1 pid=274779) ffn_forward,is_ubatch is True
(Worker_TP1_EP1 pid=274779) ERROR 01-09 15:40:05 [worker_v1.py:257] FFN worker loop error: Error computing FFN: npu::cam_a2e() is missing value for argument 'sharedExpertNum'. Declaration: npu::cam_a2e(Tensor expandX, Tensor expertIds, Tensor scales, Tensor commArgs, Tensor expandXOutDType, int commId, int batchSize, int hiddenSize, int topk, int expertRankSize, int attentionRankSize, int sharedExpertNum, int totalExpertNum, int rank, int loadBalancingRankNum, int loadBalancingThreshold, int dynamicQuant, str groupEp, int aivNum) -> (Tensor, Tensor, Tensor, Tensor, Tensor, Tensor, Tensor, Tensor)
(Worker_TP1_EP1 pid=274779) Exception in thread Thread-4 (ffn_worker_loop):
(Worker_TP1_EP1 pid=274779) Traceback (most recent call last):
(Worker_TP1_EP1 pid=274779)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 153, in execute_model
(Worker_TP1_EP1 pid=274779)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP1_EP1 pid=274779)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=274779)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 414, in _ffn_forward
(Worker_TP1_EP1 pid=274779)     output1, afdConnectorMetadata = self.connector.recv_attn_output(metadata=cam_afdconnector_data, ubatch_idx=ubatch_idx)
(Worker_TP1_EP1 pid=274779)                                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=274779)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 293, in recv_attn_output
(Worker_TP1_EP1 pid=274779)     outputs = torch_npu.cam_a2e(expandX = torch.tensor([], dtype=torch.bfloat16, device='npu'),
(Worker_TP1_EP1 pid=274779)               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=274779)   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1158, in __call__
(Worker_TP1_EP1 pid=274779)     return self._op(*args, **(kwargs or {}))
(Worker_TP1_EP1 pid=274779)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=274779) RuntimeError: npu::cam_a2e() is missing value for argument 'sharedExpertNum'. Declaration: npu::cam_a2e(Tensor expandX, Tensor expertIds, Tensor scales, Tensor commArgs, Tensor expandXOutDType, int commId, int batchSize, int hiddenSize, int topk, int expertRankSize, int attentionRankSize, int sharedExpertNum, int totalExpertNum, int rank, int loadBalancingRankNum, int loadBalancingThreshold, int dynamicQuant, str groupEp, int aivNum) -> (Tensor, Tensor, Tensor, Tensor, Tensor, Tensor, Tensor, Tensor)
(Worker_TP1_EP1 pid=274779) 
(Worker_TP1_EP1 pid=274779) The above exception was the direct cause of the following exception:
(Worker_TP1_EP1 pid=274779) 
(Worker_TP1_EP1 pid=274779) Traceback (most recent call last):
(Worker_TP1_EP1 pid=274779)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP1_EP1 pid=274779)     self.run()
(Worker_TP1_EP1 pid=274779)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(Worker_TP1_EP1 pid=274779)     self._target(*self._args, **self._kwargs)
(Worker_TP1_EP1 pid=274779)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 255, in ffn_worker_loop
(Worker_TP1_EP1 pid=274779)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP1_EP1 pid=274779)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(Worker_TP1_EP1 pid=274779)     return func(*args, **kwargs)
(Worker_TP1_EP1 pid=274779)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=274779)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 156, in execute_model
(Worker_TP1_EP1 pid=274779)     raise ValueError(
(Worker_TP1_EP1 pid=274779) ValueError: Error computing FFN: npu::cam_a2e() is missing value for argument 'sharedExpertNum'. Declaration: npu::cam_a2e(Tensor expandX, Tensor expertIds, Tensor scales, Tensor commArgs, Tensor expandXOutDType, int commId, int batchSize, int hiddenSize, int topk, int expertRankSize, int attentionRankSize, int sharedExpertNum, int totalExpertNum, int rank, int loadBalancingRankNum, int loadBalancingThreshold, int dynamicQuant, str groupEp, int aivNum) -> (Tensor, Tensor, Tensor, Tensor, Tensor, Tensor, Tensor, Tensor)