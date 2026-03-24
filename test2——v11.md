F侧最后部分日志：
(EngineCore_DP0 pid=63185) INFO 03-24 16:55:46 [deepseek_v2.py:1524] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=63185) cam send_ffn_output success ,layer id is 23,ubatch_idx is 0
(EngineCore_DP0 pid=63185) [2026-03-24 16:55:46] INFO CAMP2PAFDConnector.py:370: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP0 pid=63185) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=63185) camp2pconnector recv_attn_output success ,layer id is 24, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=63185) INFO 03-24 16:55:46 [deepseek_v2.py:1791] ttg compute_ffn_output layer_idx 24
(EngineCore_DP0 pid=63185) INFO 03-24 16:55:46 [deepseek_v2.py:1524] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=63185) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(EngineCore_DP0 pid=63185) [2026-03-24 16:55:46] INFO CAMP2PAFDConnector.py:370: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP0 pid=63185) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=63185) camp2pconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=63185) INFO 03-24 16:55:46 [deepseek_v2.py:1791] ttg compute_ffn_output layer_idx 25
(EngineCore_DP0 pid=63185) INFO 03-24 16:55:46 [deepseek_v2.py:1524] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=63185) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(EngineCore_DP0 pid=63185) [2026-03-24 16:55:46] INFO CAMP2PAFDConnector.py:370: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP0 pid=63185) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=63185) camp2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=63185) INFO 03-24 16:55:46 [deepseek_v2.py:1791] ttg compute_ffn_output layer_idx 26
(EngineCore_DP0 pid=63185) INFO 03-24 16:55:46 [deepseek_v2.py:1524] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=63185) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(EngineCore_DP1 pid=63186) ERROR 03-24 16:55:47 [worker.py:314] FFN worker loop error: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP1 pid=63186) ERROR 03-24 16:55:47 [worker.py:314] [ERROR] 2026-03-24-16:55:47 (PID:63186, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP1 pid=63186) ERROR 03-24 16:55:47 [worker.py:314] [Error]: The aicore execution is abnormal. 
(EngineCore_DP1 pid=63186) ERROR 03-24 16:55:47 [worker.py:314]         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP1 pid=63186) ERROR 03-24 16:55:47 [worker.py:314] EZ9999: Inner Error!
(EngineCore_DP1 pid=63186) ERROR 03-24 16:55:47 [worker.py:314] EZ9999[PID: 63186] 2026-03-24-16:55:46.990.925 (EZ9999):  The error from device(chipId:3, dieId:1), serial number is 11, there is an exception of fftsplus aivector error, core id is 13, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0xfb152fd0b1, mte error info: 0x7d030be4c7, ifu error info: 0x200034007dec0, ccu error info: 0x9d08195d1f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100086080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP1 pid=63186) ERROR 03-24 16:55:47 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP1 pid=63186) ERROR 03-24 16:55:47 [worker.py:314]        The extend info: errcode:(0, 0x200000000000000, 0) errorStr: The MPU address access is invalid. fixp_error0 info: 0x30be4c7, fixp_error1 info: 0x7d, fsmId:1, tslot:3, thread:0, ctxid:0, blk:29, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP1 pid=63186) ERROR 03-24 16:55:47 [worker.py:314]        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP1 pid=63186) ERROR 03-24 16:55:47 [worker.py:314]        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=63186) ERROR 03-24 16:55:47 [worker.py:314]        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=63186) ERROR 03-24 16:55:47 [worker.py:314] 
(EngineCore_DP1 pid=63186) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP1 pid=63186) Traceback (most recent call last):
(EngineCore_DP1 pid=63186)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP1 pid=63186)     self.run()
(EngineCore_DP1 pid=63186)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP1 pid=63186)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=63186)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 312, in ffn_worker_loop
(EngineCore_DP1 pid=63186)     torch.npu.synchronize()
(EngineCore_DP1 pid=63186)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/npu/utils.py", line 72, in synchronize
(EngineCore_DP1 pid=63186)     return torch_npu._C._npu_synchronize()
(EngineCore_DP1 pid=63186)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=63186) RuntimeError: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP1 pid=63186) [ERROR] 2026-03-24-16:55:47 (PID:63186, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP1 pid=63186) [Error]: The aicore execution is abnormal. 
(EngineCore_DP1 pid=63186)         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP1 pid=63186) EZ9999: Inner Error!
(EngineCore_DP1 pid=63186) EZ9999[PID: 63186] 2026-03-24-16:55:46.990.925 (EZ9999):  The error from device(chipId:3, dieId:1), serial number is 11, there is an exception of fftsplus aivector error, core id is 13, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0xfb152fd0b1, mte error info: 0x7d030be4c7, ifu error info: 0x200034007dec0, ccu error info: 0x9d08195d1f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100086080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP1 pid=63186)         TraceBack (most recent call last):
(EngineCore_DP1 pid=63186)        The extend info: errcode:(0, 0x200000000000000, 0) errorStr: The MPU address access is invalid. fixp_error0 info: 0x30be4c7, fixp_error1 info: 0x7d, fsmId:1, tslot:3, thread:0, ctxid:0, blk:29, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP1 pid=63186)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP1 pid=63186)        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=63186)        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=63186) 
(EngineCore_DP0 pid=63185) ERROR 03-24 16:55:47 [worker.py:314] FFN worker loop error: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP0 pid=63185) ERROR 03-24 16:55:47 [worker.py:314] [ERROR] 2026-03-24-16:55:47 (PID:63185, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP0 pid=63185) ERROR 03-24 16:55:47 [worker.py:314] [Error]: The aicore execution is abnormal. 
(EngineCore_DP0 pid=63185) ERROR 03-24 16:55:47 [worker.py:314]         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP0 pid=63185) ERROR 03-24 16:55:47 [worker.py:314] EZ9999: Inner Error!
(EngineCore_DP0 pid=63185) ERROR 03-24 16:55:47 [worker.py:314] EZ9999[PID: 63185] 2026-03-24-16:55:47.044.941 (EZ9999):  The error from device(chipId:3, dieId:0), serial number is 11, there is an exception of fftsplus aivector error, core id is 27, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0x6904d09f75, mte error info: 0x7d030c2cc7, ifu error info: 0x20000eab2a200, ccu error info: 0x1590d4d1f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c10000b080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP0 pid=63185) ERROR 03-24 16:55:47 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP0 pid=63185) ERROR 03-24 16:55:47 [worker.py:314]        The extend info: errcode:(0, 0x200000000000000, 0) errorStr: The MPU address access is invalid. fixp_error0 info: 0x30c2cc7, fixp_error1 info: 0x7d, fsmId:0, tslot:5, thread:0, ctxid:0, blk:1, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP0 pid=63185) ERROR 03-24 16:55:47 [worker.py:314]        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP0 pid=63185) ERROR 03-24 16:55:47 [worker.py:314]        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP0 pid=63185) ERROR 03-24 16:55:47 [worker.py:314]        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP0 pid=63185) ERROR 03-24 16:55:47 [worker.py:314] 
(EngineCore_DP0 pid=63185) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP0 pid=63185) Traceback (most recent call last):
(EngineCore_DP0 pid=63185)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=63185)     self.run()
(EngineCore_DP0 pid=63185)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=63185)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=63185)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 312, in ffn_worker_loop
(EngineCore_DP0 pid=63185)     torch.npu.synchronize()
(EngineCore_DP0 pid=63185)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/npu/utils.py", line 72, in synchronize
(EngineCore_DP0 pid=63185)     return torch_npu._C._npu_synchronize()
(EngineCore_DP0 pid=63185)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=63185) RuntimeError: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP0 pid=63185) [ERROR] 2026-03-24-16:55:47 (PID:63185, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP0 pid=63185) [Error]: The aicore execution is abnormal. 
(EngineCore_DP0 pid=63185)         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP0 pid=63185) EZ9999: Inner Error!
(EngineCore_DP0 pid=63185) EZ9999[PID: 63185] 2026-03-24-16:55:47.044.941 (EZ9999):  The error from device(chipId:3, dieId:0), serial number is 11, there is an exception of fftsplus aivector error, core id is 27, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0x6904d09f75, mte error info: 0x7d030c2cc7, ifu error info: 0x20000eab2a200, ccu error info: 0x1590d4d1f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c10000b080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP0 pid=63185)         TraceBack (most recent call last):
(EngineCore_DP0 pid=63185)        The extend info: errcode:(0, 0x200000000000000, 0) errorStr: The MPU address access is invalid. fixp_error0 info: 0x30c2cc7, fixp_error1 info: 0x7d, fsmId:0, tslot:5, thread:0, ctxid:0, blk:1, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP0 pid=63185)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP0 pid=63185)        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP0 pid=63185)        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP0 pid=63185)