(EngineCore_DP1 pid=15750) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(EngineCore_DP1 pid=15750) ERROR 03-18 11:45:42 [worker.py:314] FFN worker loop error: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP1 pid=15750) ERROR 03-18 11:45:42 [worker.py:314] [ERROR] 2026-03-18-11:45:42 (PID:15750, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP1 pid=15750) ERROR 03-18 11:45:42 [worker.py:314] [Error]: The aicore execution is abnormal. 
(EngineCore_DP1 pid=15750) ERROR 03-18 11:45:42 [worker.py:314]         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP1 pid=15750) ERROR 03-18 11:45:42 [worker.py:314] EZ9999: Inner Error!
(EngineCore_DP1 pid=15750) ERROR 03-18 11:45:42 [worker.py:314] EZ9999[PID: 15750] 2026-03-18-11:45:42.022.094 (EZ9999):  The error from device(chipId:2, dieId:1), serial number is 5, there is an exception of fftsplus aivector error, core id is 42, error code = 0x800000, dump info: pc start: 0x12c08135f000, current: 0x12c08135f784, vec error info: 0xf21cd534a4, mte error info: 0x7d030c17c7, ifu error info: 0x20001bdc5fe00, ccu error info: 0x3e55080800000000, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c10008b080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP1 pid=15750) ERROR 03-18 11:45:42 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP1 pid=15750) ERROR 03-18 11:45:42 [worker.py:314]        The extend info: errcode:(0x800000, 0, 0) errorStr: The DDR address of the MTE instruction is out of range. fixp_error0 info: 0x30c17c7, fixp_error1 info: 0x7d, fsmId:1, tslot:4, thread:0, ctxid:0, blk:47, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP1 pid=15750) ERROR 03-18 11:45:42 [worker.py:314]        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP1 pid=15750) ERROR 03-18 11:45:42 [worker.py:314]        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=15750) ERROR 03-18 11:45:42 [worker.py:314]        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=15750) ERROR 03-18 11:45:42 [worker.py:314] 
(EngineCore_DP1 pid=15750) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP1 pid=15750) Traceback (most recent call last):
(EngineCore_DP1 pid=15750)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP1 pid=15750)     self.run()
(EngineCore_DP1 pid=15750)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP1 pid=15750)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=15750)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 312, in ffn_worker_loop
(EngineCore_DP1 pid=15750)     torch.npu.synchronize()
(EngineCore_DP1 pid=15750)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/npu/utils.py", line 72, in synchronize
(EngineCore_DP1 pid=15750)     return torch_npu._C._npu_synchronize()
(EngineCore_DP1 pid=15750)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=15750) RuntimeError: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP1 pid=15750) [ERROR] 2026-03-18-11:45:42 (PID:15750, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP1 pid=15750) [Error]: The aicore execution is abnormal. 
(EngineCore_DP1 pid=15750)         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP1 pid=15750) EZ9999: Inner Error!
(EngineCore_DP1 pid=15750) EZ9999[PID: 15750] 2026-03-18-11:45:42.022.094 (EZ9999):  The error from device(chipId:2, dieId:1), serial number is 5, there is an exception of fftsplus aivector error, core id is 42, error code = 0x800000, dump info: pc start: 0x12c08135f000, current: 0x12c08135f784, vec error info: 0xf21cd534a4, mte error info: 0x7d030c17c7, ifu error info: 0x20001bdc5fe00, ccu error info: 0x3e55080800000000, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c10008b080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP1 pid=15750)         TraceBack (most recent call last):
(EngineCore_DP1 pid=15750)        The extend info: errcode:(0x800000, 0, 0) errorStr: The DDR address of the MTE instruction is out of range. fixp_error0 info: 0x30c17c7, fixp_error1 info: 0x7d, fsmId:1, tslot:4, thread:0, ctxid:0, blk:47, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP1 pid=15750)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP1 pid=15750)        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=15750)        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=15750) 