F侧日志：
(Worker_TP0_EP0 pid=32343) ffn_forward,is_ubatch is False
(Worker_TP0_EP0 pid=32343) ttg recv_attn_output k: 10
(Worker_TP1_EP1 pid=32346) ffn_forward,is_ubatch is False
(Worker_TP1_EP1 pid=32346) ttg recv_attn_output k: 10
(Worker_TP0_EP0 pid=32343) camp2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP0_EP0 pid=32343) ttg finish recv hidden_states
(Worker_TP1_EP1 pid=32346) camp2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP1_EP1 pid=32346) ttg finish recv hidden_states
(Worker_TP0_EP0 pid=32343) ttg ffn_forward topk_ids.shape: torch.Size([20, 10]), topk_ids: tensor([[         4,
         26,         25,         56,         55,         57,
(Worker_TP0_EP0 pid=32343)                  24,         13,         64,         65],
(Worker_TP0_EP0 pid=32343)         [         4,         26,         25,         56,         55,         57,
(Worker_TP0_EP0 pid=32343)                  24,         13,         64,         65],
(Worker_TP0_EP0 pid=32343)         [         4,         26,         25,         56,         55,         57,
(Worker_TP0_EP0 pid=32343)                  24,         13,         64,         65],
(Worker_TP0_EP0 pid=32343)         [         4,         26,         25,         56,         55,         57,
(Worker_TP0_EP0 pid=32343)                  24,         13,         64,         65],
(Worker_TP0_EP0 pid=32343)         [         4,         26,         25,         56,         55,         57,
(Worker_TP0_EP0 pid=32343)                  24,         13,         64,         65],
(Worker_TP0_EP0 pid=32343)         [         4,         26,         25,         56,         55,         57,
(Worker_TP0_EP0 pid=32343)                  24,         13,         64,         65],
(Worker_TP0_EP0 pid=32343)         [         4,         26,         25,         56,         55,         57,
(Worker_TP0_EP0 pid=32343)                  24,         13,         64,         65],
(Worker_TP0_EP0 pid=32343)         [         4,         26,         25,         56,         55,         57,
(Worker_TP0_EP0 pid=32343)                  24,         13,         64,         65],
(Worker_TP0_EP0 pid=32343)         [         4,         26,         25,         56,         55,         57,
(Worker_TP0_EP0 pid=32343)                  24,         13,         64,         65],
(Worker_TP0_EP0 pid=32343)         [         4,         26,         25,         56,         55,         57,
(Worker_TP0_EP0 pid=32343)                  24,         13,         64,         65],
(Worker_TP0_EP0 pid=32343)         [         4,         26,         25,         56,         55,         57,
(Worker_TP0_EP0 pid=32343)                  24,         13,         64,         65],
(Worker_TP0_EP0 pid=32343)         [         4,         26,         25,         56,         55,         57,
(Worker_TP0_EP0 pid=32343)                  24,         13,         64,         65],
(Worker_TP0_EP0 pid=32343)         [         4,         26,         25,         56,         55,         57,
(Worker_TP0_EP0 pid=32343)                  24,         13,         64,         65],
(Worker_TP0_EP0 pid=32343)         [         4,         26,         25,         56,         55,         57,
(Worker_TP0_EP0 pid=32343)                  24,         13,         64,         65],
(Worker_TP0_EP0 pid=32343)         [         4,         26,         25,         56,         55,         57,
(Worker_TP0_EP0 pid=32343)                  24,         13,         64,         65],
(Worker_TP0_EP0 pid=32343)         [         4,         26,         25,         56,         55,         57,
(Worker_TP0_EP0 pid=32343)                  24,         13,         64,         65],
(Worker_TP0_EP0 pid=32343)         [1051066368, 1040842752, 1040252928, 1036779520, 1036058624, 1035337728,
(Worker_TP0_EP0 pid=32343)          1032912896, 1031798784, 1053622272, 1053622272],
(Worker_TP0_EP0 pid=32343)         [1051066368, 1040842752, 1040252928, 1036779520, 1036058624, 1035337728,
(Worker_TP0_EP0 pid=32343)          1032912896, 1031798784, 1053622272, 1053622272],
(Worker_TP0_EP0 pid=32343)         [1051066368, 1040842752, 1040252928, 1036779520, 1036058624, 1035337728,
(Worker_TP0_EP0 pid=32343)          1032912896, 1031798784, 1053622272, 1053622272],
(Worker_TP0_EP0 pid=32343)         [1051066368, 1040842752, 1040252928, 1036779520, 1036058624, 1035337728,
(Worker_TP0_EP0 pid=32343)          1032912896, 1031798784, 1053622272, 1053622272]], device='npu:0',
(Worker_TP0_EP0 pid=32343)        dtype=torch.int32), topk_weights.shape: torch.Size([20, 10])
(Worker_TP1_EP1 pid=32346) ttg ffn_forward topk_ids.shape: torch.Size([20, 10]), topk_ids: tensor([[         4,
         26,         25,         56,         55,         57,
(Worker_TP1_EP1 pid=32346)                  24,         13,         64,         65],
(Worker_TP1_EP1 pid=32346)         [         4,         26,         25,         56,         55,         57,
(Worker_TP1_EP1 pid=32346)                  24,         13,         64,         65],
(Worker_TP1_EP1 pid=32346)         [         4,         26,         25,         56,         55,         57,
(Worker_TP1_EP1 pid=32346)                  24,         13,         64,         65],
(Worker_TP1_EP1 pid=32346)         [         4,         26,         25,         56,         55,         57,
(Worker_TP1_EP1 pid=32346)                  24,         13,         64,         65],
(Worker_TP1_EP1 pid=32346)         [         4,         26,         25,         56,         55,         57,
(Worker_TP1_EP1 pid=32346)                  24,         13,         64,         65],
(Worker_TP1_EP1 pid=32346)         [         4,         26,         25,         56,         55,         57,
(Worker_TP1_EP1 pid=32346)                  24,         13,         64,         65],
(Worker_TP1_EP1 pid=32346)         [         4,         26,         25,         56,         55,         57,
(Worker_TP1_EP1 pid=32346)                  24,         13,         64,         65],
(Worker_TP1_EP1 pid=32346)         [         4,         26,         25,         56,         55,         57,
(Worker_TP1_EP1 pid=32346)                  24,         13,         64,         65],
(Worker_TP1_EP1 pid=32346)         [         4,         26,         25,         56,         55,         57,
(Worker_TP1_EP1 pid=32346)                  24,         13,         64,         65],
(Worker_TP1_EP1 pid=32346)         [         4,         26,         25,         56,         55,         57,
(Worker_TP1_EP1 pid=32346)                  24,         13,         64,         65],
(Worker_TP1_EP1 pid=32346)         [         4,         26,         25,         56,         55,         57,
(Worker_TP1_EP1 pid=32346)                  24,         13,         64,         65],
(Worker_TP1_EP1 pid=32346)         [         4,         26,         25,         56,         55,         57,
(Worker_TP1_EP1 pid=32346)                  24,         13,         64,         65],
(Worker_TP1_EP1 pid=32346)         [         4,         26,         25,         56,         55,         57,
(Worker_TP1_EP1 pid=32346)                  24,         13,         64,         65],
(Worker_TP1_EP1 pid=32346)         [         4,         26,         25,         56,         55,         57,
(Worker_TP1_EP1 pid=32346)                  24,         13,         64,         65],
(Worker_TP1_EP1 pid=32346)         [         4,         26,         25,         56,         55,         57,
(Worker_TP1_EP1 pid=32346)                  24,         13,         64,         65],
(Worker_TP1_EP1 pid=32346)         [         4,         26,         25,         56,         55,         57,
(Worker_TP1_EP1 pid=32346)                  24,         13,         64,         65],
(Worker_TP1_EP1 pid=32346)         [1051066368, 1040842752, 1040252928, 1036779520, 1036058624, 1035337728,
(Worker_TP1_EP1 pid=32346)          1032912896, 1031798784, 1053622272, 1053622272],
(Worker_TP1_EP1 pid=32346)         [1051066368, 1040842752, 1040252928, 1036779520, 1036058624, 1035337728,
(Worker_TP1_EP1 pid=32346)          1032912896, 1031798784, 1053622272, 1053622272],
(Worker_TP1_EP1 pid=32346)         [1051066368, 1040842752, 1040252928, 1036779520, 1036058624, 1035337728,
(Worker_TP1_EP1 pid=32346)          1032912896, 1031798784, 1053622272, 1053622272],
(Worker_TP1_EP1 pid=32346)         [1051066368, 1040842752, 1040252928, 1036779520, 1036058624, 1035337728,
(Worker_TP1_EP1 pid=32346)          1032912896, 1031798784, 1053622272, 1053622272]], device='npu:1',
(Worker_TP1_EP1 pid=32346)        dtype=torch.int32), topk_weights.shape: torch.Size([20, 10])
(Worker_TP1_EP1 pid=32346) ##DEBUG before afd_ffn_compute -----
(Worker_TP0_EP0 pid=32343) ##DEBUG before afd_ffn_compute -----
(Worker_TP0_EP0 pid=32343) ##DEBUG## group_ep group_name_afd_moe
(Worker_TP0_EP0 pid=32343) ttg exec unquant_apply_mlp
(Worker_TP0_EP0 pid=32343) ttg start npu_grouped_matmul 1
(Worker_TP0_EP0 pid=32343) ttg npu_swiglu
(Worker_TP0_EP0 pid=32343) ttg start npu_grouped_matmul 2
(Worker_TP0_EP0 pid=32343) ERROR 03-09 10:51:43 [worker.py:320] FFN worker loop error: Error computing FFN: ope
rator():torch_npu/csrc/aten/common/LocalScalarDenseNpu.cpp:47 NPU function error: c10_npu::acl::AclrtSynchroniz
eStreamWithTimeout(copy_stream), error code is 507015
(Worker_TP0_EP0 pid=32343) ERROR 03-09 10:51:43 [worker.py:320] [ERROR] 2026-03-09-10:51:43 (PID:32343, Device:
0, RankID:-1) ERR00100 PTA call acl api failed
(Worker_TP0_EP0 pid=32343) ERROR 03-09 10:51:43 [worker.py:320] [Error]: The aicore execution is abnormal.
(Worker_TP0_EP0 pid=32343) ERROR 03-09 10:51:43 [worker.py:320]         Rectify the fault based on the error in
formation in the ascend log.
(Worker_TP0_EP0 pid=32343) ERROR 03-09 10:51:43 [worker.py:320] EZ9999: Inner Error!
(Worker_TP0_EP0 pid=32343) ERROR 03-09 10:51:43 [worker.py:320] EZ9999[PID: 32343] 2026-03-09-10:51:43.763.664
(EZ9999):  The error from device(chipId:3, dieId:0), serial number is 14, there is an exception of fftsplus aiv
ector error, core id is 12, error code = 0, dump info: pc start: 0x12c856c03000, current: 0x12c856c05990, vec e
rror info: 0x11197703ab, mte error info: 0x98d038ca64, ifu error info: 0x212c19fa00b80, ccu error info: 0x9e940
81d00000000, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c10001088
0.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:333]
(Worker_TP0_EP0 pid=32343) ERROR 03-09 10:51:43 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=32343) ERROR 03-09 10:51:43 [worker.py:320]        The extend info: errcode:(0, 0x8000, 0)
errorStr: When the D-cache reads and writes data to the UB, the response value returned by the bus is a non-zer
o value. fixp_error0 info: 0x38ca64, fixp_error1 info: 0x98, fsmId:0, tslot:1, thread:0, ctxid:0, blk:38, sublk
:0, subErrType:4.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:353]
(Worker_TP0_EP0 pid=32343) ERROR 03-09 10:51:43 [worker.py:320]        Kernel task happen error, retCode=0x26,
[aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1555]
(Worker_TP0_EP0 pid=32343) ERROR 03-09 10:51:43 [worker.py:320]        AICORE Kernel task happen error, retCode
=0x26.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=32343) ERROR 03-09 10:51:43 [worker.py:320]        rtStreamSynchronizeWithTimeout execute f
ailed, reason=[aicore exception][FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
(Worker_TP0_EP0 pid=32343) ERROR 03-09 10:51:43 [worker.py:320]        synchronize stream with timeout failed,
runtime result = 507015[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:162]
(Worker_TP0_EP0 pid=32343) ERROR 03-09 10:51:43 [worker.py:320]
(Worker_TP0_EP0 pid=32343) Exception in thread Thread-2 (ffn_worker_loop):
(Worker_TP0_EP0 pid=32343) Traceback (most recent call last):
(Worker_TP0_EP0 pid=32343)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_run
ner_v1.py", line 170, in execute_model
(Worker_TP0_EP0 pid=32343)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch)

(Worker_TP0_EP0 pid=32343)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_run
ner_v1.py", line 450, in _ffn_forward
(Worker_TP0_EP0 pid=32343)     rank_ffn_output = self._run_ffn_computation(
(Worker_TP0_EP0 pid=32343)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_run
ner_v1.py", line 505, in _run_ffn_computation
(Worker_TP0_EP0 pid=32343)     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=32343)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py",
 line 1884, in compute_ffn_output
(Worker_TP0_EP0 pid=32343)     hidden_states = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=32343)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py",
 line 1712, in compute_ffn_output
(Worker_TP0_EP0 pid=32343)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP0_EP0 pid=32343)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py",
 line 1457, in compute_ffn_output
(Worker_TP0_EP0 pid=32343)     hidden_states = self.mlp.afd_forward(
(Worker_TP0_EP0 pid=32343)                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deeps
eekv3.py", line 193, in afd_forward
(Worker_TP0_EP0 pid=32343)     fused_moe_out = afd_connector.compute_moe(
(Worker_TP0_EP0 pid=32343)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDCon
nector.py", line 239, in compute_moe
(Worker_TP0_EP0 pid=32343)     return experts.afd_m2n_ffn_compute(
(Worker_TP0_EP0 pid=32343)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.
py", line 889, in afd_m2n_ffn_compute
(Worker_TP1_EP1 pid=32346) ##DEBUG## group_ep group_name_afd_moe
(Worker_TP1_EP1 pid=32346) ttg exec unquant_apply_mlp
(Worker_TP1_EP1 pid=32346) ttg start npu_grouped_matmul 1
(Worker_TP1_EP1 pid=32346) ttg npu_swiglu
(Worker_TP1_EP1 pid=32346) ttg start npu_grouped_matmul 2
(Worker_TP1_EP1 pid=32346) ERROR 03-09 10:51:43 [worker.py:320] FFN worker loop error: Error computing FFN: ope
rator():torch_npu/csrc/aten/common/LocalScalarDenseNpu.cpp:47 NPU function error: c10_npu::acl::AclrtSynchroniz
eStreamWithTimeout(copy_stream), error code is 507015
(Worker_TP1_EP1 pid=32346) ERROR 03-09 10:51:43 [worker.py:320] [ERROR] 2026-03-09-10:51:43 (PID:32346, Device:
1, RankID:-1) ERR00100 PTA call acl api failed
(Worker_TP1_EP1 pid=32346) ERROR 03-09 10:51:43 [worker.py:320] [Error]: The aicore execution is abnormal.
(Worker_TP1_EP1 pid=32346) ERROR 03-09 10:51:43 [worker.py:320]         Rectify the fault based on the error in
formation in the ascend log.
(Worker_TP1_EP1 pid=32346) ERROR 03-09 10:51:43 [worker.py:320] EZ9999: Inner Error!
(Worker_TP1_EP1 pid=32346) ERROR 03-09 10:51:43 [worker.py:320] EZ9999[PID: 32346] 2026-03-09-10:51:43.765.362
(EZ9999):  The error from device(chipId:3, dieId:1), serial number is 14, there is an exception of fftsplus aiv
ector error, core id is 14, error code = 0, dump info: pc start: 0x12c856c03000, current: 0x12c856c05990, vec e
rror info: 0x43159531ec, mte error info: 0xc5ab9f7fab, ifu error info: 0x212c19fa00b80, ccu error info: 0xecde1
1da00000000, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c10001088
0.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:333]
(Worker_TP1_EP1 pid=32346) ERROR 03-09 10:51:43 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=32346) ERROR 03-09 10:51:43 [worker.py:320]        The extend info: errcode:(0, 0x8000, 0)
errorStr: When the D-cache reads and writes data to the UB, the response value returned by the bus is a non-zer
o value. fixp_error0 info: 0xb9f7fab, fixp_error1 info: 0xc5, fsmId:0, tslot:2, thread:0, ctxid:0, blk:38, subl
k:0, subErrType:4.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:353]
(Worker_TP1_EP1 pid=32346) ERROR 03-09 10:51:43 [worker.py:320]        Kernel task happen error, retCode=0x26,
[aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1555]
(Worker_TP1_EP1 pid=32346) ERROR 03-09 10:51:43 [worker.py:320]        AICORE Kernel task happen error, retCode
=0x26.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP1_EP1 pid=32346) ERROR 03-09 10:51:43 [worker.py:320]        rtStreamSynchronizeWithTimeout execute f
ailed, reason=[aicore exception][FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
(Worker_TP1_EP1 pid=32346) ERROR 03-09 10:51:43 [worker.py:320]        synchronize stream with timeout failed,
runtime result = 507015[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:162]
(Worker_TP1_EP1 pid=32346) ERROR 03-09 10:51:43 [worker.py:320]
(Worker_TP0_EP0 pid=32343)     mlp_output = self.fused_experts1(
(Worker_TP0_EP0 pid=32343)                  ^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.
py", line 820, in fused_experts1
(Worker_TP1_EP1 pid=32346) Exception in thread Thread-2 (ffn_worker_loop):
(Worker_TP1_EP1 pid=32346) Traceback (most recent call last):
(Worker_TP1_EP1 pid=32346)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_run
ner_v1.py", line 170, in execute_model
(Worker_TP0_EP0 pid=32343)     print(f"topk_ids: shape={topk_ids.shape}, dtype={topk_ids.dtype}, topk_ids: {top
k_ids}")
(Worker_TP0_EP0 pid=32343)           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor.py", lin
e 1130, in __format__
(Worker_TP1_EP1 pid=32346)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch)

(Worker_TP1_EP1 pid=32346)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32346)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_run
ner_v1.py", line 450, in _ffn_forward
(Worker_TP0_EP0 pid=32343)     return object.__format__(self, format_spec)
(Worker_TP0_EP0 pid=32343)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor.py", lin
e 590, in __repr__
(Worker_TP1_EP1 pid=32346)     rank_ffn_output = self._run_ffn_computation(
(Worker_TP1_EP1 pid=32346)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32346)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_run
ner_v1.py", line 505, in _run_ffn_computation
(Worker_TP0_EP0 pid=32343)     return torch._tensor_str._str(self, tensor_contents=tensor_contents)
(Worker_TP0_EP0 pid=32343)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py",
 line 726, in _str
(Worker_TP1_EP1 pid=32346)     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=32346)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32346)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py",
 line 1884, in compute_ffn_output
(Worker_TP0_EP0 pid=32343)     return _str_intern(self, tensor_contents=tensor_contents)
(Worker_TP0_EP0 pid=32343)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py",
 line 647, in _str_intern
(Worker_TP0_EP0 pid=32343)     tensor_str = _tensor_str(self, indent)
(Worker_TP0_EP0 pid=32343)                  ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py",
 line 379, in _tensor_str
(Worker_TP0_EP0 pid=32343)     formatter = _Formatter(get_summarized_data(self) if summarize else self)
(Worker_TP1_EP1 pid=32346)     hidden_states = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=32346)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32346)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py",
 line 1712, in compute_ffn_output
(Worker_TP0_EP0 pid=32343)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py",
 line 142, in __init__
(Worker_TP0_EP0 pid=32343)     value_str = f"{value}"
(Worker_TP1_EP1 pid=32346)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP0_EP0 pid=32343)                 ^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor.py", lin
e 1129, in __format__
(Worker_TP1_EP1 pid=32346)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32346)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py",
 line 1457, in compute_ffn_output
(Worker_TP0_EP0 pid=32343)     return self.detach().item().__format__(format_spec)
(Worker_TP1_EP1 pid=32346)     hidden_states = self.mlp.afd_forward(
(Worker_TP1_EP1 pid=32346)                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)            ^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343) RuntimeError: operator():torch_npu/csrc/aten/common/LocalScalarDenseNpu.cpp:47 NPU f
unction error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507015
(Worker_TP0_EP0 pid=32343) [ERROR] 2026-03-09-10:51:43 (PID:32343, Device:0, RankID:-1) ERR00100 PTA call acl a
pi failed
(Worker_TP1_EP1 pid=32346)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deeps
eekv3.py", line 193, in afd_forward
(Worker_TP0_EP0 pid=32343) [Error]: The aicore execution is abnormal.
(Worker_TP0_EP0 pid=32343)         Rectify the fault based on the error information in the ascend log.
(Worker_TP0_EP0 pid=32343) EZ9999: Inner Error!
(Worker_TP0_EP0 pid=32343) EZ9999[PID: 32343] 2026-03-09-10:51:43.763.664 (EZ9999):  The error from device(chip
Id:3, dieId:0), serial number is 14, there is an exception of fftsplus aivector error, core id is 12, error cod
e = 0, dump info: pc start: 0x12c856c03000, current: 0x12c856c05990, vec error info: 0x11197703ab, mte error in
fo: 0x98d038ca64, ifu error info: 0x212c19fa00b80, ccu error info: 0x9e94081d00000000, cube error info: 0, biu
error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100010880.[FUNC:ProcessStarsCoreErrorInfo][FI
LE:device_error_core_proc.cc][LINE:333]
(Worker_TP0_EP0 pid=32343)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=32346)     fused_moe_out = afd_connector.compute_moe(
(Worker_TP0_EP0 pid=32343)        The extend info: errcode:(0, 0x8000, 0) errorStr: When the D-cache reads and
writes data to the UB, the response value returned by the bus is a non-zero value. fixp_error0 info: 0x38ca64,
fixp_error1 info: 0x98, fsmId:0, tslot:1, thread:0, ctxid:0, blk:38, sublk:0, subErrType:4.[FUNC:ProcessStarsCo
reErrorInfo][FILE:device_error_core_proc.cc][LINE:353]
(Worker_TP0_EP0 pid=32343)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTask
Err][FILE:davinci_kernel_task.cc][LINE:1555]
(Worker_TP1_EP1 pid=32346)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32346)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDCon
nector.py", line 239, in compute_moe
(Worker_TP0_EP0 pid=32343)        AICORE Kernel task happen error, retCode=0x26.[FUNC:GetError][FILE:stream.cc]
[LINE:1191]
(Worker_TP0_EP0 pid=32343)        rtStreamSynchronizeWithTimeout execute failed, reason=[aicore exception][FUNC
:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
(Worker_TP0_EP0 pid=32343)        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCa
llError][FILE:log_inner.cpp][LINE:162]
(Worker_TP0_EP0 pid=32343)
(Worker_TP0_EP0 pid=32343)
(Worker_TP0_EP0 pid=32343) The above exception was the direct cause of the following exception:
(Worker_TP0_EP0 pid=32343)
(Worker_TP0_EP0 pid=32343) Traceback (most recent call last):
(Worker_TP0_EP0 pid=32343)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 1045, in _bootst
rap_inner
(Worker_TP1_EP1 pid=32346)     return experts.afd_m2n_ffn_compute(
(Worker_TP1_EP1 pid=32346)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32346)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.
py", line 889, in afd_m2n_ffn_compute
(Worker_TP0_EP0 pid=32343)     self.run()
(Worker_TP0_EP0 pid=32343)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 982, in run
(Worker_TP0_EP0 pid=32343)     self._target(*self._args, **self._kwargs)
(Worker_TP0_EP0 pid=32343)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line
318, in ffn_worker_loop
(Worker_TP1_EP1 pid=32346)     mlp_output = self.fused_experts1(
(Worker_TP0_EP0 pid=32343)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP1_EP1 pid=32346)                  ^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextli
b.py", line 120, in decorate_context
(Worker_TP1_EP1 pid=32346)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.
py", line 820, in fused_experts1
(Worker_TP0_EP0 pid=32343)     return func(*args, **kwargs)
(Worker_TP1_EP1 pid=32346)     print(f"topk_ids: shape={topk_ids.shape}, dtype={topk_ids.dtype}, topk_ids: {top
k_ids}")
(Worker_TP0_EP0 pid=32343)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=32343)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_run
ner_v1.py", line 173, in execute_model
(Worker_TP1_EP1 pid=32346)           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
^^^^^^^
(Worker_TP0_EP0 pid=32343)     raise ValueError(
(Worker_TP0_EP0 pid=32343) ValueError: Error computing FFN: operator():torch_npu/csrc/aten/common/LocalScalarDe
nseNpu.cpp:47 NPU function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 5
07015
(Worker_TP0_EP0 pid=32343) [ERROR] 2026-03-09-10:51:43 (PID:32343, Device:0, RankID:-1) ERR00100 PTA call acl a
pi failed
(Worker_TP0_EP0 pid=32343) [Error]: The aicore execution is abnormal.
(Worker_TP0_EP0 pid=32343)         Rectify the fault based on the error information in the ascend log.
(Worker_TP1_EP1 pid=32346)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor.py", lin
e 1130, in __format__
(Worker_TP0_EP0 pid=32343) EZ9999: Inner Error!
(Worker_TP0_EP0 pid=32343) EZ9999[PID: 32343] 2026-03-09-10:51:43.763.664 (EZ9999):  The error from device(chip
Id:3, dieId:0), serial number is 14, there is an exception of fftsplus aivector error, core id is 12, error cod
e = 0, dump info: pc start: 0x12c856c03000, current: 0x12c856c05990, vec error info: 0x11197703ab, mte error in
fo: 0x98d038ca64, ifu error info: 0x212c19fa00b80, ccu error info: 0x9e94081d00000000, cube error info: 0, biu
error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100010880.[FUNC:ProcessStarsCoreErrorInfo][FI
LE:device_error_core_proc.cc][LINE:333]
(Worker_TP0_EP0 pid=32343)         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=32343)        The extend info: errcode:(0, 0x8000, 0) errorStr: When the D-cache reads and
writes data to the UB, the response value returned by the bus is a non-zero value. fixp_error0 info: 0x38ca64,
fixp_error1 info: 0x98, fsmId:0, tslot:1, thread:0, ctxid:0, blk:38, sublk:0, subErrType:4.[FUNC:ProcessStarsCo
reErrorInfo][FILE:device_error_core_proc.cc][LINE:353]
(Worker_TP0_EP0 pid=32343)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTask
Err][FILE:davinci_kernel_task.cc][LINE:1555]
(Worker_TP0_EP0 pid=32343)        AICORE Kernel task happen error, retCode=0x26.[FUNC:GetError][FILE:stream.cc]
[LINE:1191]
(Worker_TP0_EP0 pid=32343)        rtStreamSynchronizeWithTimeout execute failed, reason=[aicore exception][FUNC
:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
(Worker_TP0_EP0 pid=32343)        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCa
llError][FILE:log_inner.cpp][LINE:162]
(Worker_TP0_EP0 pid=32343)
(Worker_TP1_EP1 pid=32346)     return object.__format__(self, format_spec)
(Worker_TP1_EP1 pid=32346)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32346)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor.py", lin
e 590, in __repr__
(Worker_TP1_EP1 pid=32346)     return torch._tensor_str._str(self, tensor_contents=tensor_contents)
(Worker_TP1_EP1 pid=32346)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32346)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py",
 line 726, in _str
(Worker_TP1_EP1 pid=32346)     return _str_intern(self, tensor_contents=tensor_contents)
(Worker_TP1_EP1 pid=32346)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32346)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py",
 line 647, in _str_intern
(Worker_TP1_EP1 pid=32346)     tensor_str = _tensor_str(self, indent)
(Worker_TP1_EP1 pid=32346)                  ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32346)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py",
 line 379, in _tensor_str
(Worker_TP1_EP1 pid=32346)     formatter = _Formatter(get_summarized_data(self) if summarize else self)
(Worker_TP1_EP1 pid=32346)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32346)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py",
 line 142, in __init__
(Worker_TP1_EP1 pid=32346)     value_str = f"{value}"
(Worker_TP1_EP1 pid=32346)                 ^^^^^^^^^^
(Worker_TP1_EP1 pid=32346)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor.py", lin
e 1129, in __format__
(Worker_TP1_EP1 pid=32346)     return self.detach().item().__format__(format_spec)
(Worker_TP1_EP1 pid=32346)            ^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32346) RuntimeError: operator():torch_npu/csrc/aten/common/LocalScalarDenseNpu.cpp:47 NPU f
unction error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507015
(Worker_TP1_EP1 pid=32346) [ERROR] 2026-03-09-10:51:43 (PID:32346, Device:1, RankID:-1) ERR00100 PTA call acl a
pi failed
(Worker_TP1_EP1 pid=32346) [Error]: The aicore execution is abnormal.
(Worker_TP1_EP1 pid=32346)         Rectify the fault based on the error information in the ascend log.
(Worker_TP1_EP1 pid=32346) EZ9999: Inner Error!
(Worker_TP1_EP1 pid=32346) EZ9999[PID: 32346] 2026-03-09-10:51:43.765.362 (EZ9999):  The error from device(chip
Id:3, dieId:1), serial number is 14, there is an exception of fftsplus aivector error, core id is 14, error cod
e = 0, dump info: pc start: 0x12c856c03000, current: 0x12c856c05990, vec error info: 0x43159531ec, mte error in
fo: 0xc5ab9f7fab, ifu error info: 0x212c19fa00b80, ccu error info: 0xecde11da00000000, cube error info: 0, biu
error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100010880.[FUNC:ProcessStarsCoreErrorInfo][FI
LE:device_error_core_proc.cc][LINE:333]
(Worker_TP1_EP1 pid=32346)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=32346)        The extend info: errcode:(0, 0x8000, 0) errorStr: When the D-cache reads and
writes data to the UB, the response value returned by the bus is a non-zero value. fixp_error0 info: 0xb9f7fab,
 fixp_error1 info: 0xc5, fsmId:0, tslot:2, thread:0, ctxid:0, blk:38, sublk:0, subErrType:4.[FUNC:ProcessStarsC
oreErrorInfo][FILE:device_error_core_proc.cc][LINE:353]
(Worker_TP1_EP1 pid=32346)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTask
Err][FILE:davinci_kernel_task.cc][LINE:1555]
(Worker_TP1_EP1 pid=32346)        AICORE Kernel task happen error, retCode=0x26.[FUNC:GetError][FILE:stream.cc]
[LINE:1191]
(Worker_TP1_EP1 pid=32346)        rtStreamSynchronizeWithTimeout execute failed, reason=[aicore exception][FUNC
:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
(Worker_TP1_EP1 pid=32346)        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCa
llError][FILE:log_inner.cpp][LINE:162]
(Worker_TP1_EP1 pid=32346)
(Worker_TP1_EP1 pid=32346)
(Worker_TP1_EP1 pid=32346) The above exception was the direct cause of the following exception:
(Worker_TP1_EP1 pid=32346)
(Worker_TP1_EP1 pid=32346) Traceback (most recent call last):
(Worker_TP1_EP1 pid=32346)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 1045, in _bootst
rap_inner
(Worker_TP1_EP1 pid=32346)     self.run()
(Worker_TP1_EP1 pid=32346)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 982, in run
(Worker_TP1_EP1 pid=32346)     self._target(*self._args, **self._kwargs)
(Worker_TP1_EP1 pid=32346)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line
318, in ffn_worker_loop
(Worker_TP1_EP1 pid=32346)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP1_EP1 pid=32346)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextli
b.py", line 120, in decorate_context
(Worker_TP1_EP1 pid=32346)     return func(*args, **kwargs)
(Worker_TP1_EP1 pid=32346)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32346)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_run
ner_v1.py", line 173, in execute_model
(Worker_TP1_EP1 pid=32346)     raise ValueError(
(Worker_TP1_EP1 pid=32346) ValueError: Error computing FFN: operator():torch_npu/csrc/aten/common/LocalScalarDe
nseNpu.cpp:47 NPU function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 5
07015
(Worker_TP1_EP1 pid=32346) [ERROR] 2026-03-09-10:51:43 (PID:32346, Device:1, RankID:-1) ERR00100 PTA call acl a
pi failed
(Worker_TP1_EP1 pid=32346) [Error]: The aicore execution is abnormal.
(Worker_TP1_EP1 pid=32346)         Rectify the fault based on the error information in the ascend log.
(Worker_TP1_EP1 pid=32346) EZ9999: Inner Error!
(Worker_TP1_EP1 pid=32346) EZ9999[PID: 32346] 2026-03-09-10:51:43.765.362 (EZ9999):  The error from device(chip
Id:3, dieId:1), serial number is 14, there is an exception of fftsplus aivector error, core id is 14, error cod
e = 0, dump info: pc start: 0x12c856c03000, current: 0x12c856c05990, vec error info: 0x43159531ec, mte error in
fo: 0xc5ab9f7fab, ifu error info: 0x212c19fa00b80, ccu error info: 0xecde11da00000000, cube error info: 0, biu
error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100010880.[FUNC:ProcessStarsCoreErrorInfo][FI
LE:device_error_core_proc.cc][LINE:333]
(Worker_TP1_EP1 pid=32346)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=32346)        The extend info: errcode:(0, 0x8000, 0) errorStr: When the D-cache reads and
writes data to the UB, the response value returned by the bus is a non-zero value. fixp_error0 info: 0xb9f7fab,
 fixp_error1 info: 0xc5, fsmId:0, tslot:2, thread:0, ctxid:0, blk:38, sublk:0, subErrType:4.[FUNC:ProcessStarsC
oreErrorInfo][FILE:device_error_core_proc.cc][LINE:353]
(Worker_TP1_EP1 pid=32346)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTask
Err][FILE:davinci_kernel_task.cc][LINE:1555]
(Worker_TP1_EP1 pid=32346)        AICORE Kernel task happen error, retCode=0x26.[FUNC:GetError][FILE:stream.cc]
[LINE:1191]
(Worker_TP1_EP1 pid=32346)        rtStreamSynchronizeWithTimeout execute failed, reason=[aicore exception][FUNC
:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
(Worker_TP1_EP1 pid=32346)        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCa

A侧部分日志：
(EngineCore_DP1 pid=26967) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP1 pid=26967) ttg finish select_experts
(EngineCore_DP1 pid=26967) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP1 pid=26967) INFO 03-09 09:59:15 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:22 start_loc:[0] stage_idx:0, hidd
en_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=26967) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP1 pid=26967) ttg finish select_experts
(EngineCore_DP1 pid=26967) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP1 pid=26967) INFO 03-09 09:59:15 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:23 start_loc:[0] stage_idx:0, hidd
en_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=26967) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP1 pid=26967) ttg finish select_experts
(EngineCore_DP1 pid=26967) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP1 pid=26967) INFO 03-09 09:59:15 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:24 start_loc:[0] stage_idx:0, hidd
en_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=26967) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP1 pid=26967) ttg finish select_experts
(EngineCore_DP1 pid=26967) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP1 pid=26967) INFO 03-09 09:59:15 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:25 start_loc:[0] stage_idx:0, hidd
en_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=26967) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP1 pid=26967) ttg finish select_experts
(EngineCore_DP1 pid=26967) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP1 pid=26967) INFO 03-09 09:59:15 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:26 start_loc:[0] stage_idx:0, hidd
en_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=26967) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP1 pid=26967) ttg finish select_experts
(EngineCore_DP1 pid=26967) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP1 pid=26967) attn_dummy_run_call_cnt is 0
(EngineCore_DP0 pid=26966) INFO 03-09 09:59:15 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:24 start_loc:[0] stage_idx:0, hidden_st
ates:torch.Size([20, 2048])
(EngineCore_DP0 pid=26966) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP0 pid=26966) ttg finish select_experts
(EngineCore_DP0 pid=26966) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP0 pid=26966) INFO 03-09 09:59:15 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:25 start_loc:[0] stage_idx:0, hidden_st
ates:torch.Size([20, 2048])
(EngineCore_DP0 pid=26966) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP0 pid=26966) ttg finish select_experts
(EngineCore_DP0 pid=26966) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP0 pid=26966) INFO 03-09 09:59:15 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:26 start_loc:[0] stage_idx:0, hidden_st
ates:torch.Size([20, 2048])
(EngineCore_DP0 pid=26966) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP0 pid=26966) ttg finish select_experts
(EngineCore_DP0 pid=26966) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP0 pid=26966) attn_dummy_run_call_cnt is 0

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
    --afd-config '{"afd_connector":"camp2pconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=6,7 python -m vllm.entrypoints.afd_ffn_server /home/ttg/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
	--additional-config '{"mix_placement": "True", "expert_map_path": "/home/ttg/scripts/expert_map2_mix_dsv2_lite.json"}' \
    --afd-config '{"afd_connector":"camp2pconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_ffn_eager_cam.log
