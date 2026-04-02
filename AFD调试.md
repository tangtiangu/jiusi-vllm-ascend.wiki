A侧：
(EngineCore_DP0 pid=112197) INFO 04-02 10:58:52 [default_loader.py:308] Loading weights took 0.66 seconds
(EngineCore_DP1 pid=112198) INFO 04-02 10:58:53 [model_runner_v1.py:2711] Loading model weights took 1.6443 GB
(EngineCore_DP0 pid=112197) INFO 04-02 10:58:53 [model_runner_v1.py:2711] Loading model weights took 1.6443 GB
(EngineCore_DP1 pid=112198) INFO 04-02 10:58:54 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=112198) INFO 04-02 10:58:54 [model_runner_v1.py:2302] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=112197) INFO 04-02 10:58:54 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=112197) INFO 04-02 10:58:54 [model_runner_v1.py:2302] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=112198) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP1 pid=112198) INFO 04-02 10:59:02 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), 1: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP0 pid=112197) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP0 pid=112197) INFO 04-02 10:59:02 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), 1: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP1 pid=112198) INFO 04-02 10:59:04 [backends.py:643] Using cache directory: /root/.cache/vllm/torch_compile_cache/279085bf14/rank_0_1/backbone for vLLM's torch.compile
(EngineCore_DP1 pid=112198) INFO 04-02 10:59:04 [backends.py:703] Dynamo bytecode transform time: 2.00 s
(EngineCore_DP0 pid=112197) INFO 04-02 10:59:04 [backends.py:643] Using cache directory: /root/.cache/vllm/torch_compile_cache/279085bf14/rank_0_0/backbone for vLLM's torch.compile
(EngineCore_DP0 pid=112197) INFO 04-02 10:59:04 [backends.py:703] Dynamo bytecode transform time: 2.08 s
(EngineCore_DP1 pid=112198) INFO 04-02 10:59:08 [backends.py:278] Compiling a graph for compile range (1, 20) takes 2.94 s
(EngineCore_DP1 pid=112198) INFO 04-02 10:59:08 [monitor.py:34] torch.compile takes 4.94 s in total
(EngineCore_DP0 pid=112197) INFO 04-02 10:59:09 [backends.py:278] Compiling a graph for compile range (1, 20) takes 3.52 s
(EngineCore_DP0 pid=112197) INFO 04-02 10:59:09 [monitor.py:34] torch.compile takes 5.60 s in total

F侧：
(EngineCore_DP0 pid=112219) rank 0 get max_num_tokens 10 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=112219) camp2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 1 recv_output:torch.Size([10, 2048])
(EngineCore_DP1 pid=112220) rank 1 get max_num_tokens 10 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=112220) camp2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 1 recv_output:torch.Size([10, 2048])
(EngineCore_DP0 pid=112219) cam send_ffn_output success ,layer id is 26,ubatch_idx is 1
(EngineCore_DP1 pid=112220) cam send_ffn_output success ,layer id is 26,ubatch_idx is 1
(EngineCore_DP1 pid=112220) ERROR 04-02 10:59:13 [worker.py:314] FFN worker loop error: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP1 pid=112220) ERROR 04-02 10:59:13 [worker.py:314] [ERROR] 2026-04-02-10:59:13 (PID:112220, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP1 pid=112220) ERROR 04-02 10:59:13 [worker.py:314] [Error]: The aicore execution is abnormal. 
(EngineCore_DP1 pid=112220) ERROR 04-02 10:59:13 [worker.py:314]         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP1 pid=112220) ERROR 04-02 10:59:13 [worker.py:314] EZ9999: Inner Error!
(EngineCore_DP1 pid=112220) ERROR 04-02 10:59:13 [worker.py:314] EZ9999[PID: 112220] 2026-04-02-10:59:13.026.634 (EZ9999):  The error from device(chipId:3, dieId:1), serial number is 5, there is an exception of fftsplus aivector error, core id is 28, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0x300394c8a0, mte error info: 0x9a07000063, ifu error info: 0x212e089ac13c0, ccu error info: 0xa7b563d41f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100001080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP1 pid=112220) ERROR 04-02 10:59:13 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP1 pid=112220) ERROR 04-02 10:59:13 [worker.py:314]        The extend info: errcode:(0, 0x4000, 0) errorStr: CCU instruction address check error. fixp_error0 info: 0x7000063, fixp_error1 info: 0x9a, fsmId:0, tslot:3, thread:0, ctxid:0, blk:2, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP1 pid=112220) ERROR 04-02 10:59:13 [worker.py:314]        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP1 pid=112220) ERROR 04-02 10:59:13 [worker.py:314]        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=112220) ERROR 04-02 10:59:13 [worker.py:314]        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=112220) ERROR 04-02 10:59:13 [worker.py:314] 
(EngineCore_DP1 pid=112220) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP1 pid=112220) Traceback (most recent call last):
(EngineCore_DP1 pid=112220)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP1 pid=112220)     self.run()
(EngineCore_DP1 pid=112220)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP1 pid=112220)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=112220)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 312, in ffn_worker_loop
(EngineCore_DP1 pid=112220)     torch.npu.synchronize()
(EngineCore_DP1 pid=112220)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/npu/utils.py", line 72, in synchronize
(EngineCore_DP1 pid=112220)     return torch_npu._C._npu_synchronize()
(EngineCore_DP1 pid=112220)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=112220) RuntimeError: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP1 pid=112220) [ERROR] 2026-04-02-10:59:13 (PID:112220, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP1 pid=112220) [Error]: The aicore execution is abnormal. 
(EngineCore_DP1 pid=112220)         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP1 pid=112220) EZ9999: Inner Error!
(EngineCore_DP1 pid=112220) EZ9999[PID: 112220] 2026-04-02-10:59:13.026.634 (EZ9999):  The error from device(chipId:3, dieId:1), serial number is 5, there is an exception of fftsplus aivector error, core id is 28, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0x300394c8a0, mte error info: 0x9a07000063, ifu error info: 0x212e089ac13c0, ccu error info: 0xa7b563d41f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100001080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP1 pid=112220)         TraceBack (most recent call last):
(EngineCore_DP1 pid=112220)        The extend info: errcode:(0, 0x4000, 0) errorStr: CCU instruction address check error. fixp_error0 info: 0x7000063, fixp_error1 info: 0x9a, fsmId:0, tslot:3, thread:0, ctxid:0, blk:2, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP1 pid=112220)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP1 pid=112220)        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=112220)        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=112220) 