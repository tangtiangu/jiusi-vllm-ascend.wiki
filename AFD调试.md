F侧日志：
EngineCore_DP1 pid=57720) cam send_ffn_output success ,layer id is 23,ubatch_idx is 0
(EngineCore_DP1 pid=57720) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=57720) camp2pconnector recv_attn_output success ,layer id is 24, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=57720) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(EngineCore_DP1 pid=57720) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=57720) camp2pconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=57720) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(EngineCore_DP1 pid=57720) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=57720) camp2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=57720) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(EngineCore_DP0 pid=57719) ERROR 03-23 20:55:29 [worker.py:314] FFN worker loop error: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP0 pid=57719) ERROR 03-23 20:55:29 [worker.py:314] [ERROR] 2026-03-23-20:55:29 (PID:57719, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP0 pid=57719) ERROR 03-23 20:55:29 [worker.py:314] [Error]: The aicore execution is abnormal. 
(EngineCore_DP0 pid=57719) ERROR 03-23 20:55:29 [worker.py:314]         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP0 pid=57719) ERROR 03-23 20:55:29 [worker.py:314] EZ9999: Inner Error!
(EngineCore_DP0 pid=57719) ERROR 03-23 20:55:29 [worker.py:314] EZ9999[PID: 57719] 2026-03-23-20:55:29.141.449 (EZ9999):  The error from device(chipId:3, dieId:0), serial number is 7, there is an exception of fftsplus aivector error, core id is 18, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0xe9107ede0a, mte error info: 0x7d030be4c7, ifu error info: 0x200030007e180, ccu error info: 0x6c914e331f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c10000e080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP0 pid=57719) ERROR 03-23 20:55:29 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP0 pid=57719) ERROR 03-23 20:55:29 [worker.py:314]        The extend info: errcode:(0, 0x200000000000000, 0) errorStr: The MPU address access is invalid. fixp_error0 info: 0x30be4c7, fixp_error1 info: 0x7d, fsmId:0, tslot:5, thread:0, ctxid:0, blk:0, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP0 pid=57719) ERROR 03-23 20:55:29 [worker.py:314]        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP0 pid=57719) ERROR 03-23 20:55:29 [worker.py:314]        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP0 pid=57719) ERROR 03-23 20:55:29 [worker.py:314]        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP0 pid=57719) ERROR 03-23 20:55:29 [worker.py:314] 
(EngineCore_DP0 pid=57719) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP0 pid=57719) Traceback (most recent call last):
(EngineCore_DP0 pid=57719)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=57719)     self.run()
(EngineCore_DP0 pid=57719)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=57719)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=57719)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 312, in ffn_worker_loop
(EngineCore_DP0 pid=57719)     torch.npu.synchronize()
(EngineCore_DP0 pid=57719)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/npu/utils.py", line 72, in synchronize
(EngineCore_DP0 pid=57719)     return torch_npu._C._npu_synchronize()
(EngineCore_DP0 pid=57719)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=57719) RuntimeError: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP0 pid=57719) [ERROR] 2026-03-23-20:55:29 (PID:57719, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP0 pid=57719) [Error]: The aicore execution is abnormal. 
(EngineCore_DP0 pid=57719)         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP0 pid=57719) EZ9999: Inner Error!
(EngineCore_DP0 pid=57719) EZ9999[PID: 57719] 2026-03-23-20:55:29.141.449 (EZ9999):  The error from device(chipId:3, dieId:0), serial number is 7, there is an exception of fftsplus aivector error, core id is 18, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0xe9107ede0a, mte error info: 0x7d030be4c7, ifu error info: 0x200030007e180, ccu error info: 0x6c914e331f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c10000e080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP0 pid=57719)         TraceBack (most recent call last):
(EngineCore_DP0 pid=57719)        The extend info: errcode:(0, 0x200000000000000, 0) errorStr: The MPU address access is invalid. fixp_error0 info: 0x30be4c7, fixp_error1 info: 0x7d, fsmId:0, tslot:5, thread:0, ctxid:0, blk:0, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP0 pid=57719)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP0 pid=57719)        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP0 pid=57719)        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP0 pid=57719) 
(EngineCore_DP1 pid=57720) ERROR 03-23 20:55:29 [worker.py:314] FFN worker loop error: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP1 pid=57720) ERROR 03-23 20:55:29 [worker.py:314] [ERROR] 2026-03-23-20:55:29 (PID:57720, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP1 pid=57720) ERROR 03-23 20:55:29 [worker.py:314] [Error]: The aicore execution is abnormal. 
(EngineCore_DP1 pid=57720) ERROR 03-23 20:55:29 [worker.py:314]         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP1 pid=57720) ERROR 03-23 20:55:29 [worker.py:314] EZ9999: Inner Error!
(EngineCore_DP1 pid=57720) ERROR 03-23 20:55:29 [worker.py:314] EZ9999[PID: 57720] 2026-03-23-20:55:29.143.093 (EZ9999):  The error from device(chipId:3, dieId:1), serial number is 7, there is an exception of fftsplus aivector error, core id is 0, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fa6c, vec error info: 0x59018482b3, mte error info: 0x7d030c14c7, ifu error info: 0x200020007ec00, ccu error info: 0xe367301500000000, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c10000e080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP1 pid=57720) ERROR 03-23 20:55:29 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP1 pid=57720) ERROR 03-23 20:55:29 [worker.py:314]        The extend info: errcode:(0, 0x8000, 0) errorStr: When the D-cache reads and writes data to the UB, the response value returned by the bus is a non-zero value. fixp_error0 info: 0x30c14c7, fixp_error1 info: 0x7d, fsmId:0, tslot:3, thread:0, ctxid:0, blk:24, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP1 pid=57720) ERROR 03-23 20:55:29 [worker.py:314]        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP1 pid=57720) ERROR 03-23 20:55:29 [worker.py:314]        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=57720) ERROR 03-23 20:55:29 [worker.py:314]        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=57720) ERROR 03-23 20:55:29 [worker.py:314] 
(EngineCore_DP1 pid=57720) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP1 pid=57720) Traceback (most recent call last):
(EngineCore_DP1 pid=57720)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP1 pid=57720)     self.run()
(EngineCore_DP1 pid=57720)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP1 pid=57720)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=57720)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 312, in ffn_worker_loop
(EngineCore_DP1 pid=57720)     torch.npu.synchronize()
(EngineCore_DP1 pid=57720)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/npu/utils.py", line 72, in synchronize
(EngineCore_DP1 pid=57720)     return torch_npu._C._npu_synchronize()
(EngineCore_DP1 pid=57720)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=57720) RuntimeError: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP1 pid=57720) [ERROR] 2026-03-23-20:55:29 (PID:57720, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP1 pid=57720) [Error]: The aicore execution is abnormal. 
(EngineCore_DP1 pid=57720)         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP1 pid=57720) EZ9999: Inner Error!
(EngineCore_DP1 pid=57720) EZ9999[PID: 57720] 2026-03-23-20:55:29.143.093 (EZ9999):  The error from device(chipId:3, dieId:1), serial number is 7, there is an exception of fftsplus aivector error, core id is 0, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fa6c, vec error info: 0x59018482b3, mte error info: 0x7d030c14c7, ifu error info: 0x200020007ec00, ccu error info: 0xe367301500000000, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c10000e080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP1 pid=57720)         TraceBack (most recent call last):
(EngineCore_DP1 pid=57720)        The extend info: errcode:(0, 0x8000, 0) errorStr: When the D-cache reads and writes data to the UB, the response value returned by the bus is a non-zero value. fixp_error0 info: 0x30c14c7, fixp_error1 info: 0x7d, fsmId:0, tslot:3, thread:0, ctxid:0, blk:24, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP1 pid=57720)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP1 pid=57720)        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=57720)        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=57720) 


A侧日志：
(EngineCore_DP1 pid=57700) INFO 03-23 20:55:21 [model_runner_v1.py:2564] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=57699) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP0 pid=57699) INFO 03-23 20:55:25 [model_runner_v1.py:2594] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP1 pid=57700) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP1 pid=57700) INFO 03-23 20:55:25 [model_runner_v1.py:2594] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP0 pid=57699) INFO 03-23 20:55:25 [deepseek_v2.py:1643] forward_m2n deepseek_v2 layer_idx:0 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=57700) INFO 03-23 20:55:25 [deepseek_v2.py:1643] forward_m2n deepseek_v2 layer_idx:0 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=57700) INFO 03-23 20:55:26 [deepseek_v2.py:1680] ttg forward_m2n layer_idx:0, compute_gate:0
(EngineCore_DP1 pid=57700) [2026-03-23 20:55:26] INFO CAMP2PAFDConnector.py:266: Compute gate for layer_idx: 0, topk_weights: None, topk_idx: None
(EngineCore_DP1 pid=57700) INFO 03-23 20:55:26 [deepseek_v2.py:1643] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=57700) INFO 03-23 20:55:26 [deepseek_v2.py:1680] ttg forward_m2n layer_idx:1, compute_gate:1
(EngineCore_DP0 pid=57699) INFO 03-23 20:55:26 [deepseek_v2.py:1680] ttg forward_m2n layer_idx:0, compute_gate:0
(EngineCore_DP0 pid=57699) [2026-03-23 20:55:26] INFO CAMP2PAFDConnector.py:266: Compute gate for layer_idx: 0, topk_weights: None, topk_idx: None
(EngineCore_DP0 pid=57699) INFO 03-23 20:55:26 [deepseek_v2.py:1643] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=57699) INFO 03-23 20:55:26 [deepseek_v2.py:1680] ttg forward_m2n layer_idx:1, compute_gate:1
[rank0]:[W323 20:55:27.924332810 compiler_depend.ts:164] Warning: Device do not support double dtype now, dtype cast replace with float. (function operator())
[rank1]:[W323 20:55:27.936237690 compiler_depend.ts:164] Warning: Device do not support double dtype now, dtype cast replace with float. (function operator())
(EngineCore_DP0 pid=57699) [2026-03-23 20:55:27] INFO CAMP2PAFDConnector.py:266: Compute gate for layer_idx: 1, topk_weights: tensor([[0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=57699)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206]],
(EngineCore_DP0 pid=57699)        device='npu:0'), topk_idx: tensor([[ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=57699)         [ 4, 25, 57, 55, 26, 56, 24, 60]], device='npu:0', dtype=torch.int32)
(EngineCore_DP0 pid=57699) INFO 03-23 20:55:27 [deepseek_v2.py:1643] forward_m2n deepseek_v2 layer_idx:2 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=57699) INFO 03-23 20:55:27 [deepseek_v2.py:1680] ttg forward_m2n layer_idx:2, compute_gate:1
(EngineCore_DP1 pid=57700) [2026-03-23 20:55:27] INFO CAMP2PAFDConnector.py:266: Compute gate for layer_idx: 1, topk_weights: tensor([[0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=57700)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206]],
(EngineCore_DP1 pid=57700)        device='npu:0'), topk_idx: tensor([[ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=57700)         [ 4, 25, 57, 55, 26, 56, 24, 60]], device='npu:0', dtype=torch.int32)
(EngineCore_DP1 pid=57700) INFO 03-23 20:55:27 [deepseek_v2.py:1643] forward_m2n deepseek_v2 layer_idx:2 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=57700) INFO 03-23 20:55:27 [deepseek_v2.py:1680] ttg forward_m2n layer_idx:2, compute_gate:1
(EngineCore_DP1 pid=57700) [2026-03-23 20:55:29] INFO CAMP2PAFDConnector.py:266: Compute gate for layer_idx: 2, topk_weights: tensor([[0.2031, 0.1436, 0.1084, 0.1035, 0.0281, 0.0186, 0.0157, 0.0148],
(EngineCore_DP1 pid=57700)         [0.2031, 0.1436, 0.1084, 0.1035, 0.0281, 0.0186, 0.0157, 0.0148],
(EngineCore_DP1 pid=57700)         [0.2031, 0.1436, 0.1084, 0.1035, 0.0281, 0.0186, 0.0157, 0.0148],
(EngineCore_DP1 pid=57700)         [0.2031, 0.1436, 0.1084, 0.1035, 0.0281, 0.0186, 0.0157, 0.0148],
(EngineCore_DP1 pid=57700)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=57700)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=57700)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=57700)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=57700)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=57700)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=57700)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=57700)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=57700)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=57700)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=57700)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=57700)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=57700)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=57700)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=57700)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=57700)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110]],
(EngineCore_DP1 pid=57700)        device='npu:0'), topk_idx: tensor([[46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=57700)         [46,  8,  0, 19, 38, 51, 47, 60]], device='npu:0', dtype=torch.int32)
(EngineCore_DP1 pid=57700) INFO 03-23 20:55:29 [deepseek_v2.py:1643] forward_m2n deepseek_v2 layer_idx:3 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=57700) INFO 03-23 20:55:29 [deepseek_v2.py:1680] ttg forward_m2n layer_idx:3, compute_gate:1
(EngineCore_DP0 pid=57699) [2026-03-23 20:55:29] INFO CAMP2PAFDConnector.py:266: Compute gate for layer_idx: 2, topk_weights: tensor([[0.2031, 0.1436, 0.1084, 0.1035, 0.0281, 0.0186, 0.0157, 0.0148],
(EngineCore_DP0 pid=57699)         [0.2031, 0.1436, 0.1084, 0.1035, 0.0281, 0.0186, 0.0157, 0.0148],
(EngineCore_DP0 pid=57699)         [0.2031, 0.1436, 0.1084, 0.1035, 0.0281, 0.0186, 0.0157, 0.0148],
(EngineCore_DP0 pid=57699)         [0.2031, 0.1436, 0.1084, 0.1035, 0.0281, 0.0186, 0.0157, 0.0148],
(EngineCore_DP0 pid=57699)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=57699)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=57699)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=57699)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=57699)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=57699)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=57699)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=57699)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=57699)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=57699)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=57699)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=57699)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=57699)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=57699)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=57699)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=57699)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110]],
(EngineCore_DP0 pid=57699)        device='npu:0'), topk_idx: tensor([[46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=57699)         [46,  8,  0, 19, 38, 51, 47, 60]], device='npu:0', dtype=torch.int32)
(EngineCore_DP0 pid=57699) INFO 03-23 20:55:29 [deepseek_v2.py:1643] forward_m2n deepseek_v2 layer_idx:3 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=57699) INFO 03-23 20:55:29 [deepseek_v2.py:1680] ttg forward_m2n layer_idx:3, compute_gate:1
(EngineCore_DP1 pid=57700) [2026-03-23 20:55:29] INFO CAMP2PAFDConnector.py:266: Compute gate for layer_idx: 3, topk_weights: tensor([[0.1118, 0.0762, 0.0332, 0.0315, 0.0282, 0.0270, 0.0267, 0.0258],
(EngineCore_DP1 pid=57700)         [0.0732, 0.0630, 0.0522, 0.0457, 0.0410, 0.0400, 0.0334, 0.0298],
(EngineCore_DP1 pid=57700)         [0.0859, 0.0398, 0.0396, 0.0381, 0.0334, 0.0330, 0.0330, 0.0322],
(EngineCore_DP1 pid=57700)         [0.0532, 0.0491, 0.0488, 0.0447, 0.0410, 0.0386, 0.0359, 0.0334],
(EngineCore_DP1 pid=57700)         [0.0952, 0.0854, 0.0645, 0.0557, 0.0530, 0.0417, 0.0304, 0.0276],
(EngineCore_DP1 pid=57700)         [0.0913, 0.0598, 0.0381, 0.0374, 0.0352, 0.0303, 0.0281, 0.0280],
(EngineCore_DP1 pid=57700)         [0.0559, 0.0554, 0.0500, 0.0479, 0.0459, 0.0449, 0.0422, 0.0330],
(EngineCore_DP1 pid=57700)         [0.0674, 0.0613, 0.0571, 0.0544, 0.0500, 0.0471, 0.0403, 0.0359],
(EngineCore_DP1 pid=57700)         [0.0840, 0.0767, 0.0693, 0.0684, 0.0544, 0.0496, 0.0461, 0.0310],
(EngineCore_DP1 pid=57700)         [0.1338, 0.0879, 0.0654, 0.0342, 0.0309, 0.0295, 0.0278, 0.0270],
(EngineCore_DP1 pid=57700)         [0.1328, 0.0884, 0.0693, 0.0337, 0.0327, 0.0308, 0.0273, 0.0270],
(EngineCore_DP1 pid=57700)         [0.1211, 0.0845, 0.0364, 0.0317, 0.0300, 0.0280, 0.0262, 0.0260],
(EngineCore_DP1 pid=57700)         [0.0806, 0.0703, 0.0535, 0.0444, 0.0444, 0.0417, 0.0330, 0.0315],
(EngineCore_DP1 pid=57700)         [0.0957, 0.0435, 0.0408, 0.0366, 0.0364, 0.0332, 0.0325, 0.0322],
(EngineCore_DP1 pid=57700)         [0.0747, 0.0669, 0.0618, 0.0488, 0.0378, 0.0320, 0.0317, 0.0306],
(EngineCore_DP1 pid=57700)         [0.0962, 0.0786, 0.0723, 0.0496, 0.0444, 0.0356, 0.0337, 0.0332],
(EngineCore_DP1 pid=57700)         [0.0894, 0.0640, 0.0525, 0.0356, 0.0339, 0.0286, 0.0275, 0.0253],
(EngineCore_DP1 pid=57700)         [0.1167, 0.0586, 0.0442, 0.0356, 0.0334, 0.0320, 0.0320, 0.0264],
(EngineCore_DP1 pid=57700)         [0.0928, 0.0811, 0.0613, 0.0396, 0.0393, 0.0383, 0.0376, 0.0344],
(EngineCore_DP1 pid=57700)         [0.0820, 0.0554, 0.0493, 0.0330, 0.0315, 0.0315, 0.0310, 0.0308]],
(EngineCore_DP1 pid=57700)        device='npu:0'), topk_idx: tensor([[22, 55,  9, 45, 54, 28, 51, 23],
(EngineCore_DP1 pid=57700)         [22, 55, 45,  5, 59,  9, 12, 54],
(EngineCore_DP1 pid=57700)         [55, 45, 22, 36,  5, 24,  9, 11],
(EngineCore_DP1 pid=57700)         [ 9, 45,  1, 55, 42,  7, 46, 22],
(EngineCore_DP1 pid=57700)         [55, 45,  9, 22,  5,  1, 54, 13],
(EngineCore_DP1 pid=57700)         [22, 55, 63, 34,  9,  7,  5, 35],
(EngineCore_DP1 pid=57700)         [45, 55, 13,  9, 25,  1,  5, 42],
(EngineCore_DP1 pid=57700)         [22, 45, 55,  5, 15,  9,  1, 41],
(EngineCore_DP1 pid=57700)         [22,  9, 55, 45,  5,  1, 18, 48],
(EngineCore_DP1 pid=57700)         [22, 55, 45, 42,  9, 60, 13,  1],
(EngineCore_DP1 pid=57700)         [55, 45, 22, 25, 35,  9, 15, 31],
(EngineCore_DP1 pid=57700)         [22, 55,  9, 45, 54, 28,  1, 51],
(EngineCore_DP1 pid=57700)         [22, 55, 45,  5,  9, 59, 12, 54],
(EngineCore_DP1 pid=57700)         [55, 22, 45,  9, 36,  1,  5, 24],
(EngineCore_DP1 pid=57700)         [ 1,  9, 45, 55, 22, 46,  7,  5],
(EngineCore_DP1 pid=57700)         [22, 55, 45, 13,  9,  1,  7,  5],
(EngineCore_DP1 pid=57700)         [55, 45, 22,  9,  5, 46,  1, 48],
(EngineCore_DP1 pid=57700)         [22, 55,  9, 45,  1, 23, 59, 34],
(EngineCore_DP1 pid=57700)         [45, 22, 55, 23,  9,  1, 42,  7],
(EngineCore_DP1 pid=57700)         [55, 45, 22,  2,  9, 57, 60,  1]], device='npu:0', dtype=torch.int32)
(EngineCore_DP1 pid=57700) INFO 03-23 20:55:29 [deepseek_v2.py:1643] forward_m2n deepseek_v2 layer_idx:4 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=57699) [2026-03-23 20:55:29] INFO CAMP2PAFDConnector.py:266: Compute gate for layer_idx: 3, topk_weights: tensor([[0.1118, 0.0762, 0.0332, 0.0315, 0.0282, 0.0270, 0.0267, 0.0258],
(EngineCore_DP0 pid=57699)         [0.0732, 0.0630, 0.0522, 0.0457, 0.0410, 0.0400, 0.0334, 0.0298],
(EngineCore_DP0 pid=57699)         [0.0859, 0.0398, 0.0396, 0.0381, 0.0334, 0.0330, 0.0330, 0.0322],
(EngineCore_DP0 pid=57699)         [0.0532, 0.0491, 0.0488, 0.0447, 0.0410, 0.0386, 0.0359, 0.0334],
(EngineCore_DP0 pid=57699)         [0.0952, 0.0854, 0.0645, 0.0557, 0.0530, 0.0417, 0.0304, 0.0276],
(EngineCore_DP0 pid=57699)         [0.0913, 0.0598, 0.0381, 0.0374, 0.0352, 0.0303, 0.0281, 0.0280],
(EngineCore_DP0 pid=57699)         [0.0559, 0.0554, 0.0500, 0.0479, 0.0459, 0.0449, 0.0422, 0.0330],
(EngineCore_DP0 pid=57699)         [0.0674, 0.0613, 0.0571, 0.0544, 0.0500, 0.0471, 0.0403, 0.0359],
(EngineCore_DP0 pid=57699)         [0.0840, 0.0767, 0.0693, 0.0684, 0.0544, 0.0496, 0.0461, 0.0310],
(EngineCore_DP0 pid=57699)         [0.1338, 0.0879, 0.0654, 0.0342, 0.0309, 0.0295, 0.0278, 0.0270],
(EngineCore_DP0 pid=57699)         [0.1328, 0.0884, 0.0693, 0.0337, 0.0327, 0.0308, 0.0273, 0.0270],
(EngineCore_DP0 pid=57699)         [0.1211, 0.0845, 0.0364, 0.0317, 0.0300, 0.0280, 0.0262, 0.0260],
(EngineCore_DP0 pid=57699)         [0.0806, 0.0703, 0.0535, 0.0444, 0.0444, 0.0417, 0.0330, 0.0315],
(EngineCore_DP0 pid=57699)         [0.0957, 0.0435, 0.0408, 0.0366, 0.0364, 0.0332, 0.0325, 0.0322],
(EngineCore_DP1 pid=57700) INFO 03-23 20:55:29 [deepseek_v2.py:1680] ttg forward_m2n layer_idx:4, compute_gate:1
(EngineCore_DP0 pid=57699)         [0.0747, 0.0669, 0.0618, 0.0488, 0.0378, 0.0320, 0.0317, 0.0306],
(EngineCore_DP0 pid=57699)         [0.0962, 0.0786, 0.0723, 0.0496, 0.0444, 0.0356, 0.0337, 0.0332],
(EngineCore_DP0 pid=57699)         [0.0894, 0.0640, 0.0525, 0.0356, 0.0339, 0.0286, 0.0275, 0.0253],
(EngineCore_DP0 pid=57699)         [0.1167, 0.0586, 0.0442, 0.0356, 0.0334, 0.0320, 0.0320, 0.0264],
(EngineCore_DP0 pid=57699)         [0.0928, 0.0811, 0.0613, 0.0396, 0.0393, 0.0383, 0.0376, 0.0344],
(EngineCore_DP0 pid=57699)         [0.0820, 0.0554, 0.0493, 0.0330, 0.0315, 0.0315, 0.0310, 0.0308]],
(EngineCore_DP0 pid=57699)        device='npu:0'), topk_idx: tensor([[22, 55,  9, 45, 54, 28, 51, 23],
(EngineCore_DP0 pid=57699)         [22, 55, 45,  5, 59,  9, 12, 54],
(EngineCore_DP0 pid=57699)         [55, 45, 22, 36,  5, 24,  9, 11],
(EngineCore_DP0 pid=57699)         [ 9, 45,  1, 55, 42,  7, 46, 22],
(EngineCore_DP0 pid=57699)         [55, 45,  9, 22,  5,  1, 54, 13],
(EngineCore_DP0 pid=57699)         [22, 55, 63, 34,  9,  7,  5, 35],
(EngineCore_DP0 pid=57699)         [45, 55, 13,  9, 25,  1,  5, 42],
(EngineCore_DP0 pid=57699)         [22, 45, 55,  5, 15,  9,  1, 41],
(EngineCore_DP0 pid=57699)         [22,  9, 55, 45,  5,  1, 18, 48],
(EngineCore_DP0 pid=57699)         [22, 55, 45, 42,  9, 60, 13,  1],
(EngineCore_DP0 pid=57699)         [55, 45, 22, 25, 35,  9, 15, 31],
(EngineCore_DP0 pid=57699)         [22, 55,  9, 45, 54, 28,  1, 51],
(EngineCore_DP0 pid=57699)         [22, 55, 45,  5,  9, 59, 12, 54],
(EngineCore_DP0 pid=57699)         [55, 22, 45,  9, 36,  1,  5, 24],
(EngineCore_DP0 pid=57699)         [ 1,  9, 45, 55, 22, 46,  7,  5],
(EngineCore_DP0 pid=57699)         [22, 55, 45, 13,  9,  1,  7,  5],
(EngineCore_DP0 pid=57699)         [55, 45, 22,  9,  5, 46,  1, 48],
(EngineCore_DP0 pid=57699)         [22, 55,  9, 45,  1, 23, 59, 34],
(EngineCore_DP0 pid=57699)         [45, 22, 55, 23,  9,  1, 42,  7],
(EngineCore_DP0 pid=57699)         [55, 45, 22,  2,  9, 57, 60,  1]], device='npu:0', dtype=torch.int32)
(EngineCore_DP0 pid=57699) INFO 03-23 20:55:29 [deepseek_v2.py:1643] forward_m2n deepseek_v2 layer_idx:4 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=57699) INFO 03-23 20:55:29 [deepseek_v2.py:1680] ttg forward_m2n layer_idx:4, compute_gate:1