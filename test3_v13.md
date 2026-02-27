(Worker_TP0_EP0 pid=39400) INFO 02-27 11:28:47 [default_loader.py:308] Loading weights took 1.71 seconds
(Worker_TP0_EP0 pid=39400) INFO 02-27 11:28:47 [model_runner_v1.py:2650] Loading model weights took 14.3057 GB
(Worker_TP1_EP1 pid=39403) INFO 02-27 11:28:48 [model_runner_v1.py:2650] Loading model weights took 14.3057 GB
[2026-02-27 11:28:48] INFO afd_ffn_server.py:52: AFD FFN Server started, workers running...
(Worker_TP1_EP1 pid=39403) INFO 02-27 11:28:48 [worker.py:311] FFN worker loop started
(Worker_TP0_EP0 pid=39400) INFO 02-27 11:28:48 [worker.py:311] FFN worker loop started
(Worker_TP1_EP1 pid=39403) INFO 02-27 11:28:48 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=39400) INFO 02-27 11:28:48 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=39400) ffn_forward,is_ubatch is False
****************GetOpApiLibHandler****************
name:libcust_opapi.so
handler:0x55f0dc9c09e0
(Worker_TP1_EP1 pid=39403) ffn_forward,is_ubatch is False
****************GetOpApiLibHandler****************
name:libcust_opapi.so
handler:0x55f0dc9c8f10
(Worker_TP0_EP0 pid=39400) ttg recv_attn_output group_list.shape: torch.Size([32]), group_list: tensor([ 0,  0,  0,  0, 40,  0,  0,  0,  0,  0,  0,  0,  0, 40,  0,  0,  0,  0,
(Worker_TP0_EP0 pid=39400)          0,  0,  0,  0,  0,  0, 40, 40, 40,  0,  0,  0,  0,  0],
(Worker_TP0_EP0 pid=39400)        device='npu:0'), topk_ids.shape: torch.Size([20, 8]), topk_ids: tensor([[ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13]], device='npu:0', dtype=torch.int32), topk_weights.shape: torch.Size([20, 8])
(Worker_TP1_EP1 pid=39403) ttg recv_attn_output group_list.shape: torch.Size([32]), group_list: tensor([ 0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
(Worker_TP1_EP1 pid=39403)          0,  0,  0,  0,  0, 40, 40, 40,  0,  0,  0,  0,  0,  0],
(Worker_TP1_EP1 pid=39403)        device='npu:1'), topk_ids.shape: torch.Size([20, 8]), topk_ids: tensor([[ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13]], device='npu:1', dtype=torch.int32), topk_weights.shape: torch.Size([20, 8])
(Worker_TP0_EP0 pid=39400) camm2nconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP1_EP1 pid=39403) camm2nconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP0_EP0 pid=39400) ttg ffn_forward group_list.shape: torch.Size([34]), group_list: tensor([ 0,  0,  0,  0, 40,  0,  0,  0,  0,  0,  0,  0,  0, 40,  0,  0,  0,  0,
(Worker_TP0_EP0 pid=39400)          0,  0,  0,  0,  0,  0, 40, 40, 40,  0,  0,  0,  0,  0, 20, 20],
(Worker_TP0_EP0 pid=39400)        device='npu:0'), topk_ids.shape: torch.Size([20, 10]), topk_ids: tensor([[ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP0_EP0 pid=39400)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65]], device='npu:0',
(Worker_TP0_EP0 pid=39400)        dtype=torch.int32), topk_weights.shape: torch.Size([20, 10])
(Worker_TP1_EP1 pid=39403) ttg ffn_forward group_list.shape: torch.Size([34]), group_list: tensor([ 0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
(Worker_TP1_EP1 pid=39403)          0,  0,  0,  0,  0, 40, 40, 40,  0,  0,  0,  0,  0,  0, 20, 20],
(Worker_TP1_EP1 pid=39403)        device='npu:1'), topk_ids.shape: torch.Size([20, 10]), topk_ids: tensor([[ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(Worker_TP1_EP1 pid=39403)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65]], device='npu:1',
(Worker_TP1_EP1 pid=39403)        dtype=torch.int32), topk_weights.shape: torch.Size([20, 10])
(Worker_TP0_EP0 pid=39400) ERROR 02-27 11:28:50 [worker.py:320] FFN worker loop error: Error computing FFN: npu_grouped_matmul:third_party/op-plugin/op_plugin/ops/opapi/GroupedMatmulKernelNpuOpApi.cpp:266 NPU function error: call aclnnGroupedMatmulV5 failed, error code is 161002
(Worker_TP0_EP0 pid=39400) ERROR 02-27 11:28:50 [worker.py:320] [ERROR] 2026-02-27-11:28:50 (PID:39400, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP0_EP0 pid=39400) ERROR 02-27 11:28:50 [worker.py:320] [PID: 39400] 2026-02-27-11:28:50.459.920 AclNN_Parameter_Error(EZ1001): When groupList is not null, size of groupList(tensor) 34 should be equal to weight dim 0 33 with groupType 0.
(Worker_TP0_EP0 pid=39400) ERROR 02-27 11:28:50 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=39400) ERROR 02-27 11:28:50 [worker.py:320]         CheckGroupListCommonTensor failed in groupType 0.
(Worker_TP0_EP0 pid=39400) ERROR 02-27 11:28:50 [worker.py:320]         Invalid groupList.
(Worker_TP0_EP0 pid=39400) ERROR 02-27 11:28:50 [worker.py:320]         Split m, single x, single weight, single y case failed.
(Worker_TP0_EP0 pid=39400) ERROR 02-27 11:28:50 [worker.py:320]         Invalid inputs!
(Worker_TP0_EP0 pid=39400) ERROR 02-27 11:28:50 [worker.py:320] 
(Worker_TP0_EP0 pid=39400) Exception in thread Thread-2 (ffn_worker_loop):
(Worker_TP0_EP0 pid=39400) Traceback (most recent call last):
(Worker_TP0_EP0 pid=39400)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 170, in execute_model
(Worker_TP0_EP0 pid=39400)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP0_EP0 pid=39400)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=39400)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 443, in _ffn_forward
(Worker_TP0_EP0 pid=39400)     rank_ffn_output = self._run_ffn_computation(
(Worker_TP0_EP0 pid=39400)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=39400)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 498, in _run_ffn_computation
(Worker_TP0_EP0 pid=39400)     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=39400)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=39400)   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1877, in compute_ffn_output
(Worker_TP0_EP0 pid=39400)     hidden_states = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=39400)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=39400)   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1705, in compute_ffn_output
(Worker_TP0_EP0 pid=39400)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP0_EP0 pid=39400)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=39400)   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1455, in compute_ffn_output
(Worker_TP0_EP0 pid=39400)     hidden_states = self.mlp.afd_forward(
(Worker_TP0_EP0 pid=39400)                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=39400)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseekv3.py", line 193, in afd_forward
(Worker_TP0_EP0 pid=39400)     fused_moe_out = afd_connector.compute_moe(
(Worker_TP0_EP0 pid=39400)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=39400)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 216, in compute_moe
(Worker_TP0_EP0 pid=39400)     return experts.afd_m2n_ffn_compute(
(Worker_TP0_EP0 pid=39400)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=39400)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 804, in afd_m2n_ffn_compute
(Worker_TP0_EP0 pid=39400)     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
(Worker_TP0_EP0 pid=39400)                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=39400)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 361, in unified_apply_mlp
(Worker_TP0_EP0 pid=39400)     return unquant_apply_mlp(hidden_states=hidden_states,
(Worker_TP0_EP0 pid=39400)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=39403) ERROR 02-27 11:28:50 [worker.py:320] FFN worker loop error: Error computing FFN: npu_grouped_matmul:third_party/op-plugin/op_plugin/ops/opapi/GroupedMatmulKernelNpuOpApi.cpp:266 NPU function error: call aclnnGroupedMatmulV5 failed, error code is 161002
(Worker_TP1_EP1 pid=39403) ERROR 02-27 11:28:50 [worker.py:320] [ERROR] 2026-02-27-11:28:50 (PID:39403, Device:1, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP1_EP1 pid=39403) ERROR 02-27 11:28:50 [worker.py:320] [PID: 39403] 2026-02-27-11:28:50.461.569 AclNN_Parameter_Error(EZ1001): When groupList is not null, size of groupList(tensor) 34 should be equal to weight dim 0 33 with groupType 0.
(Worker_TP1_EP1 pid=39403) ERROR 02-27 11:28:50 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=39403) ERROR 02-27 11:28:50 [worker.py:320]         CheckGroupListCommonTensor failed in groupType 0.
(Worker_TP1_EP1 pid=39403) ERROR 02-27 11:28:50 [worker.py:320]         Invalid groupList.
(Worker_TP1_EP1 pid=39403) ERROR 02-27 11:28:50 [worker.py:320]         Split m, single x, single weight, single y case failed.
(Worker_TP1_EP1 pid=39403) ERROR 02-27 11:28:50 [worker.py:320]         Invalid inputs!
(Worker_TP1_EP1 pid=39403) ERROR 02-27 11:28:50 [worker.py:320] 
(Worker_TP0_EP0 pid=39400)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 290, in unquant_apply_mlp
(Worker_TP1_EP1 pid=39403) Exception in thread Thread-2 (ffn_worker_loop):
(Worker_TP1_EP1 pid=39403) Traceback (most recent call last):
(Worker_TP1_EP1 pid=39403)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 170, in execute_model
(Worker_TP0_EP0 pid=39400)     gate_up_out = torch_npu.npu_grouped_matmul(
(Worker_TP0_EP0 pid=39400)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=39400)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP1_EP1 pid=39403)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP1_EP1 pid=39403)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=39400)     return self._op(*args, **kwargs)
(Worker_TP1_EP1 pid=39403)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 443, in _ffn_forward
(Worker_TP0_EP0 pid=39400)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=39400) RuntimeError: npu_grouped_matmul:third_party/op-plugin/op_plugin/ops/opapi/GroupedMatmulKernelNpuOpApi.cpp:266 NPU function error: call aclnnGroupedMatmulV5 failed, error code is 161002
(Worker_TP0_EP0 pid=39400) [ERROR] 2026-02-27-11:28:50 (PID:39400, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP0_EP0 pid=39400) [PID: 39400] 2026-02-27-11:28:50.459.920 AclNN_Parameter_Error(EZ1001): When groupList is not null, size of groupList(tensor) 34 should be equal to weight dim 0 33 with groupType 0.
(Worker_TP0_EP0 pid=39400)         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=39400)         CheckGroupListCommonTensor failed in groupType 0.
(Worker_TP0_EP0 pid=39400)         Invalid groupList.
(Worker_TP0_EP0 pid=39400)         Split m, single x, single weight, single y case failed.
(Worker_TP0_EP0 pid=39400)         Invalid inputs!

启动命令：
ASCEND_RT_VISIBLE_DEVICES=4,5 vllm serve /home/ttg/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --enforce-eager \
    --max-model-len 4096 \
	--additional-config '{"mix_placement": "True", "expert_map_path": "/home/ttg/scripts/expert_map2_mix_dsv2_lite.json"}' \
    --afd-config '{"afd_connector":"camm2nconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=6,7 python -m vllm.entrypoints.afd_ffn_server /home/ttg/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
	--additional-config '{"mix_placement": "True", "expert_map_path": "/home/ttg/scripts/expert_map2_mix_dsv2_lite.json"}' \
    --afd-config '{"afd_connector":"camm2nconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_ffn_eager_cam.log