(Worker_TP0_EP0 pid=285890) 
(Worker_TP0_EP0 pid=285890) INFO 01-09 15:56:47 [default_loader.py:267] Loading weights took 3.76 seconds
(Worker_TP1_EP1 pid=285895) INFO 01-09 15:56:47 [default_loader.py:267] Loading weights took 3.66 seconds
(Worker_TP1_EP1 pid=285895) INFO 01-09 15:56:50 [model_runner_v1.py:2865] Loading model weights took 14.7237 GB
(Worker_TP0_EP0 pid=285890) INFO 01-09 15:56:51 [model_runner_v1.py:2865] Loading model weights took 14.7237 GB
(Worker_TP1_EP1 pid=285895) INFO 01-09 15:56:51 [worker_v1.py:249] FFN worker loop started
(Worker_TP0_EP0 pid=285890) INFO 01-09 15:56:51 [worker_v1.py:249] FFN worker loop started
(Worker_TP0_EP0 pid=285890) src in recv_metadata is 2
(Worker_TP0_EP0 pid=285890) self.p2p_rank in recv_metadata is 0
(Worker_TP0_EP0 pid=285890) self.min_size in recv_metadata is 2
(Worker_TP0_EP0 pid=285890) INFO 01-09 15:56:51 [worker_v1.py:263] FFN server loop started in worker
(Worker_TP1_EP1 pid=285895) src in recv_metadata is 3
(Worker_TP1_EP1 pid=285895) self.p2p_rank in recv_metadata is 1
(Worker_TP1_EP1 pid=285895) self.min_size in recv_metadata is 2
(Worker_TP1_EP1 pid=285895) INFO 01-09 15:56:51 [worker_v1.py:263] FFN server loop started in worker
(Worker_TP1_EP1 pid=285895) ffn_forward,is_ubatch is True
(Worker_TP0_EP0 pid=285890) ffn_forward,is_ubatch is True
(Worker_TP1_EP1 pid=285895) cam recv_attn_output success ,layer id is 1,ubatch_idx is 0
(Worker_TP1_EP1 pid=285895) INFO 01-09 15:56:52 [deepseek_v2.py:330] ttg afd_forward use afd_ffn_compute
(Worker_TP0_EP0 pid=285890) cam recv_attn_output success ,layer id is 1,ubatch_idx is 0
(Worker_TP0_EP0 pid=285890) INFO 01-09 15:56:52 [deepseek_v2.py:330] ttg afd_forward use afd_ffn_compute
(Worker_TP1_EP1 pid=285895) ERROR 01-09 15:56:52 [worker_v1.py:257] FFN worker loop error: Error computing FFN: 'ForwardContext' object has no attribute 'padded_num_tokens'
(Worker_TP1_EP1 pid=285895) Exception in thread Thread-4 (ffn_worker_loop):
[ERROR] CAM A2E1 opkernel rank = 1 dynamicQuant 0 magic 0 batchSize 20 topk 8 expertRankSize 2 attentionRankSize 2 sharedExpertNum 0 totalExpertNum 64             loadBalancingRankNum 1 loadBalancingThreshold 0 aivAlgNum 48 ubSize 196352
(Worker_TP1_EP1 pid=285895) Traceback (most recent call last):
(Worker_TP1_EP1 pid=285895)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 153, in execute_model
(Worker_TP1_EP1 pid=285895)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP1_EP1 pid=285895)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=285895)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 454, in _ffn_forward
(Worker_TP1_EP1 pid=285895)     rank_ffn_output = self._run_ffn_computation(hidden_states = hidden_states,
(Worker_TP1_EP1 pid=285895)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=285895)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 522, in _run_ffn_computation
(Worker_TP1_EP1 pid=285895)     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=285895)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=285895)   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1282, in compute_ffn_output
(Worker_TP1_EP1 pid=285895)     hidden_states = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=285895)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=285895)   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1135, in compute_ffn_output
(Worker_TP1_EP1 pid=285895)     hidden_states = self.layers[layer_idx].compute_ffn_output(hidden_states=hidden_states,
(Worker_TP1_EP1 pid=285895)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=285895)   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 901, in compute_ffn_output
(Worker_TP1_EP1 pid=285895)     hidden_states = self.mlp.afd_forward(
(Worker_TP1_EP1 pid=285895)                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=285895)   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 331, in afd_forward
(Worker_TP1_EP1 pid=285895)     fused_moe_out = self.experts.afd_ffn_compute(
(Worker_TP1_EP1 pid=285895)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=285895)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/ops/common_fused_moe.py", line 605, in afd_ffn_compute
(Worker_TP1_EP1 pid=285895)     target_pad_length = forward_context.padded_num_tokens
(Worker_TP1_EP1 pid=285895)                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=285895) AttributeError: 'ForwardContext' object has no attribute 'padded_num_tokens'
(Worker_TP1_EP1 pid=285895) 
(Worker_TP1_EP1 pid=285895) The above exception was the direct cause of the following exception:
(Worker_TP1_EP1 pid=285895) 
(Worker_TP1_EP1 pid=285895) Traceback (most recent call last):
(Worker_TP1_EP1 pid=285895)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner