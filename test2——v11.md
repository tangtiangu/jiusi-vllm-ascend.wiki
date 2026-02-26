(Worker_TP0_EP0 pid=30103) 
(Worker_TP0_EP0 pid=30103) INFO 02-26 20:57:20 [default_loader.py:308] Loading weights took 2.92 seconds
(Worker_TP0_EP0 pid=30103) INFO 02-26 20:57:21 [model_runner_v1.py:2650] Loading model weights took 14.3174 GB
(Worker_TP1_EP1 pid=30106) INFO 02-26 20:57:21 [model_runner_v1.py:2650] Loading model weights took 14.3174 GB
[2026-02-26 20:57:21] INFO afd_ffn_server.py:52: AFD FFN Server started, workers running...
(Worker_TP1_EP1 pid=30106) INFO 02-26 20:57:21 [worker.py:311] FFN worker loop started
(Worker_TP0_EP0 pid=30103) INFO 02-26 20:57:21 [worker.py:311] FFN worker loop started
(Worker_TP1_EP1 pid=30106) INFO 02-26 20:57:21 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=30103) INFO 02-26 20:57:21 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=30103) ffn_forward,is_ubatch is False
****************GetOpApiLibHandler****************
name:libcust_opapi.so
handler:0x55dcd0f432a0
(Worker_TP1_EP1 pid=30106) ffn_forward,is_ubatch is False
****************GetOpApiLibHandler****************
name:libcust_opapi.so
handler:0x55dcd0f4a8a0
(Worker_TP0_EP0 pid=30103) ERROR 02-26 20:57:24 [worker.py:320] FFN worker loop error: Error computing FFN: operator():torch_npu/csrc/aten/common/LocalScalarDenseNpu.cpp:47 NPU function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507015
(Worker_TP0_EP0 pid=30103) ERROR 02-26 20:57:24 [worker.py:320] [ERROR] 2026-02-26-20:57:24 (PID:30103, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(Worker_TP0_EP0 pid=30103) ERROR 02-26 20:57:24 [worker.py:320] [Error]: The aicore execution is abnormal. 
(Worker_TP0_EP0 pid=30103) ERROR 02-26 20:57:24 [worker.py:320]         Rectify the fault based on the error information in the ascend log.
(Worker_TP0_EP0 pid=30103) ERROR 02-26 20:57:24 [worker.py:320] EZ9999: Inner Error!
(Worker_TP0_EP0 pid=30103) ERROR 02-26 20:57:24 [worker.py:320] EZ9999[PID: 30103] 2026-02-26-20:57:24.864.131 (EZ9999):  The error from device(chipId:3, dieId:0), serial number is 34, there is an exception of fftsplus aivector error, core id is 1, error code = 0x800000, dump info: pc start: 0x12c5e2200000, current: 0x12c5e220a444, vec error info: 0x171dd563e1, mte error info: 0x28030040f9, ifu error info: 0x1f8715793b400, ccu error info: 0x87c11f0770000d8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100010880.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:333]
(Worker_TP0_EP0 pid=30103) ERROR 02-26 20:57:24 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=30103) ERROR 02-26 20:57:24 [worker.py:320]        The extend info: errcode:(0x800000, 0, 0) errorStr: The DDR address of the MTE instruction is out of range. fixp_error0 info: 0x30040f9, fixp_error1 info: 0x28, fsmId:0, tslot:7, thread:0, ctxid:0, blk:3, sublk:0, subErrType:4.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:353]
(Worker_TP0_EP0 pid=30103) ERROR 02-26 20:57:24 [worker.py:320]        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1555]
(Worker_TP0_EP0 pid=30103) ERROR 02-26 20:57:24 [worker.py:320]        AICORE Kernel task happen error, retCode=0x26.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=30103) ERROR 02-26 20:57:24 [worker.py:320]        [AIC_INFO] after execute:args print end[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=30103) ERROR 02-26 20:57:24 [worker.py:320]        [AIC_INFO] after execute:mixCtx print end[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=30103) ERROR 02-26 20:57:24 [worker.py:320]        Aicore kernel execute failed, device_id=6, stream_id=1026, report_stream_id=1026, task_id=702, flip_num=0, fault kernel_name=A2e_b87f354315ec713c39e8efe0c32cabd9_21, fault kernel info ext=none, program id=22, hash=16573838931084685667.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=30103) ERROR 02-26 20:57:24 [worker.py:320]        rtStreamSynchronizeWithTimeout execute failed, reason=[aicore exception][FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
(Worker_TP0_EP0 pid=30103) ERROR 02-26 20:57:24 [worker.py:320]        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:162]
(Worker_TP0_EP0 pid=30103) ERROR 02-26 20:57:24 [worker.py:320] 
(Worker_TP0_EP0 pid=30103) Exception in thread Thread-2 (ffn_worker_loop):
(Worker_TP0_EP0 pid=30103) Traceback (most recent call last):
(Worker_TP0_EP0 pid=30103)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 170, in execute_model
(Worker_TP0_EP0 pid=30103)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP0_EP0 pid=30103)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=30103)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 410, in _ffn_forward
(Worker_TP0_EP0 pid=30103)     self.connector.update_metadata(afd_connector_data, recv_output)
(Worker_TP0_EP0 pid=30103)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 397, in update_metadata
(Worker_TP0_EP0 pid=30103)     recv_output.group_list = _pad_group_list_for_mix_placement(
(Worker_TP0_EP0 pid=30103)                              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=30103)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 572, in _pad_group_list_for_mix_placement
(Worker_TP0_EP0 pid=30103)     pad_shared_tokens = torch.full(
(Worker_TP0_EP0 pid=30103)                         ^^^^^^^^^^^
(Worker_TP0_EP0 pid=30103) RuntimeError: operator():torch_npu/csrc/aten/common/LocalScalarDenseNpu.cpp:47 NPU function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507015
(Worker_TP0_EP0 pid=30103) [ERROR] 2026-02-26-20:57:24 (PID:30103, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(Worker_TP0_EP0 pid=30103) [Error]: The aicore execution is abnormal. 
(Worker_TP0_EP0 pid=30103)         Rectify the fault based on the error information in the ascend log.
(Worker_TP0_EP0 pid=30103) EZ9999: Inner Error!
(Worker_TP0_EP0 pid=30103) EZ9999[PID: 30103] 2026-02-26-20:57:24.864.131 (EZ9999):  The error from device(chipId:3, dieId:0), serial number is 34, there is an exception of fftsplus aivector error, core id is 1, error code = 0x800000, dump info: pc start: 0x12c5e2200000, current: 0x12c5e220a444, vec error info: 0x171dd563e1, mte error info: 0x28030040f9, ifu error info: 0x1f8715793b400, ccu error info: 0x87c11f0770000d8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100010880.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:333]
(Worker_TP0_EP0 pid=30103)         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=30103)        The extend info: errcode:(0x800000, 0, 0) errorStr: The DDR address of the MTE instruction is out of range. fixp_error0 info: 0x30040f9, fixp_error1 info: 0x28, fsmId:0, tslot:7, thread:0, ctxid:0, blk:3, sublk:0, subErrType:4.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:353]
(Worker_TP0_EP0 pid=30103)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1555]
(Worker_TP0_EP0 pid=30103)        AICORE Kernel task happen error, retCode=0x26.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=30103)        [AIC_INFO] after execute:args print end[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=30103)        [AIC_INFO] after execute:mixCtx print end[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=30103)        Aicore kernel execute failed, device_id=6, stream_id=1026, report_stream_id=1026, task_id=702, flip_num=0, fault kernel_name=A2e_b87f354315ec713c39e8efe0c32cabd9_21, fault kernel info ext=none, program id=22, hash=16573838931084685667.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=30103)        rtStreamSynchronizeWithTimeout execute failed, reason=[aicore exception][FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
(Worker_TP0_EP0 pid=30103)        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:162]
(Worker_TP0_EP0 pid=30103) 
(Worker_TP0_EP0 pid=30103) 
(Worker_TP0_EP0 pid=30103) The above exception was the direct cause of the following exception:
(Worker_TP0_EP0 pid=30103) 
(Worker_TP0_EP0 pid=30103) Traceback (most recent call last):
(Worker_TP0_EP0 pid=30103)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP0_EP0 pid=30103)     self.run()
(Worker_TP0_EP0 pid=30103)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 982, in run
(Worker_TP0_EP0 pid=30103)     self._target(*self._args, **self._kwargs)
(Worker_TP0_EP0 pid=30103)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 318, in ffn_worker_loop
(Worker_TP0_EP0 pid=30103)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP0_EP0 pid=30103)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(Worker_TP0_EP0 pid=30103)     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=30103)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=30103)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 173, in execute_model
(Worker_TP0_EP0 pid=30103)     raise ValueError(
(Worker_TP0_EP0 pid=30103) ValueError: Error computing FFN: operator():torch_npu/csrc/aten/common/LocalScalarDenseNpu.cpp:47 NPU function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507015
(Worker_TP0_EP0 pid=30103) [ERROR] 2026-02-26-20:57:24 (PID:30103, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(Worker_TP0_EP0 pid=30103) [Error]: The aicore execution is abnormal. 
(Worker_TP0_EP0 pid=30103)         Rectify the fault based on the error information in the ascend log.
(Worker_TP0_EP0 pid=30103) EZ9999: Inner Error!
(Worker_TP0_EP0 pid=30103) EZ9999[PID: 30103] 2026-02-26-20:57:24.864.131 (EZ9999):  The error from device(chipId:3, dieId:0), serial number is 34, there is an exception of fftsplus aivector error, core id is 1, error code = 0x800000, dump info: pc start: 0x12c5e2200000, current: 0x12c5e220a444, vec error info: 0x171dd563e1, mte error info: 0x28030040f9, ifu error info: 0x1f8715793b400, ccu error info: 0x87c11f0770000d8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100010880.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:333]
(Worker_TP0_EP0 pid=30103)         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=30103)        The extend info: errcode:(0x800000, 0, 0) errorStr: The DDR address of the MTE instruction is out of range. fixp_error0 info: 0x30040f9, fixp_error1 info: 0x28, fsmId:0, tslot:7, thread:0, ctxid:0, blk:3, sublk:0, subErrType:4.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:353]
(Worker_TP0_EP0 pid=30103)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1555]
(Worker_TP0_EP0 pid=30103)        AICORE Kernel task happen error, retCode=0x26.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=30103)        [AIC_INFO] after execute:args print end[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=30103)        [AIC_INFO] after execute:mixCtx print end[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=30103)        Aicore kernel execute failed, device_id=6, stream_id=1026, report_stream_id=1026, task_id=702, flip_num=0, fault kernel_name=A2e_b87f354315ec713c39e8efe0c32cabd9_21, fault kernel info ext=none, program id=22, hash=16573838931084685667.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=30103)        rtStreamSynchronizeWithTimeout execute failed, reason=[aicore exception][FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
(Worker_TP0_EP0 pid=30103)        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:162]
(Worker_TP0_EP0 pid=30103) 
(Worker_TP1_EP1 pid=30106) ERROR 02-26 20:57:24 [worker.py:320] FFN worker loop error: Error computing FFN: operator():torch_npu/csrc/aten/common/LocalScalarDenseNpu.cpp:47 NPU function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507015
