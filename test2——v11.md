(Worker_TP0_EP0 pid=66934) INFO 03-24 19:32:23 [worker.py:320] FFN server loop started in worker
(Worker_TP1_EP1 pid=66935) jcz dp_metadata_list:{0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)} is_attn_graph_capturing:False is_warmup:False
(Worker_TP1_EP1 pid=66935) jcz _ffn_forward max_num_tokens:20
(Worker_TP1_EP1 pid=66935) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(Worker_TP1_EP1 pid=66935) camp2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(Worker_TP0_EP0 pid=66934) jcz dp_metadata_list:{0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)} is_attn_graph_capturing:False is_warmup:False
(Worker_TP0_EP0 pid=66934) jcz _ffn_forward max_num_tokens:20
(Worker_TP0_EP0 pid=66934) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(Worker_TP0_EP0 pid=66934) camp2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(Worker_TP1_EP1 pid=66935) ERROR 03-24 19:32:24 [worker.py:314] FFN worker loop error: Error computing FFN: call aclnnE2a failed, detail:[PID: 66935] 2026-03-24-19:32:24.518.113 AclNN_Parameter_Error(EZ1001): Check attenBatchSize != nullptr failed
(Worker_TP1_EP1 pid=66935) ERROR 03-24 19:32:24 [worker.py:314] 
(Worker_TP1_EP1 pid=66935) Exception in thread Thread-2 (ffn_worker_loop):
(Worker_TP1_EP1 pid=66935) Traceback (most recent call last):
(Worker_TP1_EP1 pid=66935)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 166, in execute_model
(Worker_TP1_EP1 pid=66935)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, dp_metadata_list=dp_metadata_list)
(Worker_TP1_EP1 pid=66935)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 486, in _ffn_forward
(Worker_TP1_EP1 pid=66935)     self.connector.send_ffn_output(rank_ffn_output, afd_connector_data, ubatch_idx=ubatch_idx)
(Worker_TP1_EP1 pid=66935)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 316, in send_ffn_output
(Worker_TP1_EP1 pid=66935)     torch.ops.umdk_cam_op_lib.e2a(expand_x=ffn_output, atten_batch_size=handle[0],
(Worker_TP1_EP1 pid=66935)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP1_EP1 pid=66935)     return self._op(*args, **kwargs)
(Worker_TP1_EP1 pid=66935)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=66935) RuntimeError: call aclnnE2a failed, detail:[PID: 66935] 2026-03-24-19:32:24.518.113 AclNN_Parameter_Error(EZ1001): Check attenBatchSize != nullptr failed
(Worker_TP1_EP1 pid=66935) 
(Worker_TP1_EP1 pid=66935) 
(Worker_TP1_EP1 pid=66935) The above exception was the direct cause of the following exception:
(Worker_TP1_EP1 pid=66935) 
(Worker_TP1_EP1 pid=66935) Traceback (most recent call last):
(Worker_TP1_EP1 pid=66935)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP1_EP1 pid=66935)     self.run()
(Worker_TP1_EP1 pid=66935)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(Worker_TP1_EP1 pid=66935)     self._target(*self._args, **self._kwargs)
(Worker_TP1_EP1 pid=66935)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 307, in ffn_worker_loop
(Worker_TP1_EP1 pid=66935)     self.model_runner.execute_model(
(Worker_TP1_EP1 pid=66935)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(Worker_TP1_EP1 pid=66935)     return func(*args, **kwargs)
(Worker_TP1_EP1 pid=66935)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=66935)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 169, in execute_model
(Worker_TP1_EP1 pid=66935)     raise ValueError(
(Worker_TP1_EP1 pid=66935) ValueError: Error computing FFN: call aclnnE2a failed, detail:[PID: 66935] 2026-03-24-19:32:24.518.113 AclNN_Parameter_Error(EZ1001): Check attenBatchSize != nullptr failed
(Worker_TP1_EP1 pid=66935) 
(Worker_TP0_EP0 pid=66934) ERROR 03-24 19:32:25 [worker.py:314] FFN worker loop error: Error computing FFN: call aclnnE2a failed, detail:[PID: 66934] 2026-03-24-19:32:25.172.606 AclNN_Parameter_Error(EZ1001): Check attenBatchSize != nullptr failed
(Worker_TP0_EP0 pid=66934) ERROR 03-24 19:32:25 [worker.py:314] 
(Worker_TP0_EP0 pid=66934) Exception in thread Thread-2 (ffn_worker_loop):
(Worker_TP0_EP0 pid=66934) Traceback (most recent call last):
(Worker_TP0_EP0 pid=66934)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 166, in execute_model
(Worker_TP0_EP0 pid=66934)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, dp_metadata_list=dp_metadata_list)
(Worker_TP0_EP0 pid=66934)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 486, in _ffn_forward
(Worker_TP0_EP0 pid=66934)     self.connector.send_ffn_output(rank_ffn_output, afd_connector_data, ubatch_idx=ubatch_idx)
(Worker_TP0_EP0 pid=66934)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 316, in send_ffn_output
(Worker_TP0_EP0 pid=66934)     torch.ops.umdk_cam_op_lib.e2a(expand_x=ffn_output, atten_batch_size=handle[0],
(Worker_TP0_EP0 pid=66934)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP0_EP0 pid=66934)     return self._op(*args, **kwargs)
(Worker_TP0_EP0 pid=66934)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=66934) RuntimeError: call aclnnE2a failed, detail:[PID: 66934] 2026-03-24-19:32:25.172.606 AclNN_Parameter_Error(EZ1001): Check attenBatchSize != nullptr failed
(Worker_TP0_EP0 pid=66934) 
(Worker_TP0_EP0 pid=66934) 
(Worker_TP0_EP0 pid=66934) The above exception was the direct cause of the following exception:
(Worker_TP0_EP0 pid=66934) 
(Worker_TP0_EP0 pid=66934) Traceback (most recent call last):
(Worker_TP0_EP0 pid=66934)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP0_EP0 pid=66934)     self.run()
(Worker_TP0_EP0 pid=66934)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(Worker_TP0_EP0 pid=66934)     self._target(*self._args, **self._kwargs)
(Worker_TP0_EP0 pid=66934)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 307, in ffn_worker_loop
(Worker_TP0_EP0 pid=66934)     self.model_runner.execute_model(
(Worker_TP0_EP0 pid=66934)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(Worker_TP0_EP0 pid=66934)     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=66934)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=66934)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 169, in execute_model
(Worker_TP0_EP0 pid=66934)     raise ValueError(
(Worker_TP0_EP0 pid=66934) ValueError: Error computing FFN: call aclnnE2a failed, detail:[PID: 66934] 2026-03-24-19:32:25.172.606 AclNN_Parameter_Error(EZ1001): Check attenBatchSize != nullptr failed