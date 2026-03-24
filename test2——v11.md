F侧最后部分日志：
48])
(EngineCore_DP1 pid=61878) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 23
(EngineCore_DP0 pid=61877) cam send_ffn_output success ,layer id is 12,ubatch_idx is 0
(EngineCore_DP1 pid=61878) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=61877) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP0 pid=61877) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=61877) camp2pconnector recv_attn_output success ,layer id is 13, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 13
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP1 pid=61878) cam send_ffn_output success ,layer id is 23,ubatch_idx is 0
(EngineCore_DP0 pid=61877) cam send_ffn_output success ,layer id is 13,ubatch_idx is 0
(EngineCore_DP1 pid=61878) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP1 pid=61878) rank 1 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=61878) camp2pconnector recv_attn_output success ,layer id is 24, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP1 pid=61878) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 24
(EngineCore_DP1 pid=61878) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=61877) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP0 pid=61877) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=61877) camp2pconnector recv_attn_output success ,layer id is 14, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 14
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP1 pid=61878) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(EngineCore_DP0 pid=61877) cam send_ffn_output success ,layer id is 14,ubatch_idx is 0
(EngineCore_DP1 pid=61878) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP1 pid=61878) rank 1 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=61878) camp2pconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=61877) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP1 pid=61878) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 25
(EngineCore_DP0 pid=61877) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=61877) camp2pconnector recv_attn_output success ,layer id is 15, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP1 pid=61878) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 15
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP1 pid=61878) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(EngineCore_DP0 pid=61877) cam send_ffn_output success ,layer id is 15,ubatch_idx is 0
(EngineCore_DP1 pid=61878) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP0 pid=61877) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP1 pid=61878) rank 1 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=61878) camp2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=61877) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=61877) camp2pconnector recv_attn_output success ,layer id is 16, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP1 pid=61878) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 26
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 16
(EngineCore_DP1 pid=61878) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=61877) cam send_ffn_output success ,layer id is 16,ubatch_idx is 0
(EngineCore_DP1 pid=61878) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(EngineCore_DP0 pid=61877) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP0 pid=61877) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=61877) camp2pconnector recv_attn_output success ,layer id is 17, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 17
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=61877) cam send_ffn_output success ,layer id is 17,ubatch_idx is 0
(EngineCore_DP0 pid=61877) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP0 pid=61877) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=61877) camp2pconnector recv_attn_output success ,layer id is 18, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 18
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=61877) cam send_ffn_output success ,layer id is 18,ubatch_idx is 0
(EngineCore_DP0 pid=61877) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP0 pid=61877) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=61877) camp2pconnector recv_attn_output success ,layer id is 19, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 19
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=61877) cam send_ffn_output success ,layer id is 19,ubatch_idx is 0
(EngineCore_DP0 pid=61877) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP0 pid=61877) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=61877) camp2pconnector recv_attn_output success ,layer id is 20, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 20
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=61877) cam send_ffn_output success ,layer id is 20,ubatch_idx is 0
(EngineCore_DP0 pid=61877) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP0 pid=61877) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=61877) camp2pconnector recv_attn_output success ,layer id is 21, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 21
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=61877) cam send_ffn_output success ,layer id is 21,ubatch_idx is 0
(EngineCore_DP0 pid=61877) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP0 pid=61877) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=61877) camp2pconnector recv_attn_output success ,layer id is 22, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 22
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=61877) cam send_ffn_output success ,layer id is 22,ubatch_idx is 0
(EngineCore_DP0 pid=61877) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP0 pid=61877) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=61877) camp2pconnector recv_attn_output success ,layer id is 23, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 23
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=61877) cam send_ffn_output success ,layer id is 23,ubatch_idx is 0
(EngineCore_DP0 pid=61877) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP0 pid=61877) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=61877) camp2pconnector recv_attn_output success ,layer id is 24, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 24
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=61877) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(EngineCore_DP0 pid=61877) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP0 pid=61877) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=61877) camp2pconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 25
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=61877) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(EngineCore_DP0 pid=61877) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:379: recv_attn_output layer gate=1 hidden_shape=(13, 2048) topk_shape=(13, 8)
(EngineCore_DP0 pid=61877) rank 0 get max_num_tokens 13 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=61877) camp2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0 recv_output:torch.Size([13, 2048])
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 26
(EngineCore_DP0 pid=61877) INFO 03-24 16:27:48 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=61877) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(EngineCore_DP1 pid=61878) ERROR 03-24 16:27:48 [worker.py:314] FFN worker loop error: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP1 pid=61878) ERROR 03-24 16:27:48 [worker.py:314] [ERROR] 2026-03-24-16:27:48 (PID:61878, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP1 pid=61878) ERROR 03-24 16:27:48 [worker.py:314] [Error]: The aicore execution is abnormal. 
(EngineCore_DP1 pid=61878) ERROR 03-24 16:27:48 [worker.py:314]         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP1 pid=61878) ERROR 03-24 16:27:48 [worker.py:314] EZ9999: Inner Error!
(EngineCore_DP1 pid=61878) ERROR 03-24 16:27:48 [worker.py:314] EZ9999[PID: 61878] 2026-03-24-16:27:48.627.171 (EZ9999):  The error from device(chipId:3, dieId:1), serial number is 10, there is an exception of fftsplus aivector error, core id is 32, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0xf20e050530, mte error info: 0x7d030c14c7, ifu error info: 0x20000d55d4dc0, ccu error info: 0x322871031f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100086080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP1 pid=61878) ERROR 03-24 16:27:48 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP1 pid=61878) ERROR 03-24 16:27:48 [worker.py:314]        The extend info: errcode:(0, 0x200000000000000, 0) errorStr: The MPU address access is invalid. fixp_error0 info: 0x30c14c7, fixp_error1 info: 0x7d, fsmId:1, tslot:3, thread:0, ctxid:0, blk:29, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP1 pid=61878) ERROR 03-24 16:27:48 [worker.py:314]        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP1 pid=61878) ERROR 03-24 16:27:48 [worker.py:314]        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=61878) ERROR 03-24 16:27:48 [worker.py:314]        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=61878) ERROR 03-24 16:27:48 [worker.py:314] 
(EngineCore_DP1 pid=61878) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP1 pid=61878) Traceback (most recent call last):
(EngineCore_DP1 pid=61878)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP1 pid=61878)     self.run()
(EngineCore_DP1 pid=61878)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP1 pid=61878)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=61878)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 312, in ffn_worker_loop
(EngineCore_DP1 pid=61878)     torch.npu.synchronize()
(EngineCore_DP1 pid=61878)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/npu/utils.py", line 72, in synchronize
(EngineCore_DP1 pid=61878)     return torch_npu._C._npu_synchronize()
(EngineCore_DP1 pid=61878)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=61878) RuntimeError: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP1 pid=61878) [ERROR] 2026-03-24-16:27:48 (PID:61878, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP1 pid=61878) [Error]: The aicore execution is abnormal. 
(EngineCore_DP1 pid=61878)         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP1 pid=61878) EZ9999: Inner Error!
(EngineCore_DP1 pid=61878) EZ9999[PID: 61878] 2026-03-24-16:27:48.627.171 (EZ9999):  The error from device(chipId:3, dieId:1), serial number is 10, there is an exception of fftsplus aivector error, core id is 32, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0xf20e050530, mte error info: 0x7d030c14c7, ifu error info: 0x20000d55d4dc0, ccu error info: 0x322871031f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100086080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP1 pid=61878)         TraceBack (most recent call last):
(EngineCore_DP1 pid=61878)        The extend info: errcode:(0, 0x200000000000000, 0) errorStr: The MPU address access is invalid. fixp_error0 info: 0x30c14c7, fixp_error1 info: 0x7d, fsmId:1, tslot:3, thread:0, ctxid:0, blk:29, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP1 pid=61878)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP1 pid=61878)        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=61878)        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=61878) 
(EngineCore_DP0 pid=61877) ERROR 03-24 16:27:48 [worker.py:314] FFN worker loop error: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP0 pid=61877) ERROR 03-24 16:27:48 [worker.py:314] [ERROR] 2026-03-24-16:27:48 (PID:61877, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP0 pid=61877) ERROR 03-24 16:27:48 [worker.py:314] [Error]: The aicore execution is abnormal. 
(EngineCore_DP0 pid=61877) ERROR 03-24 16:27:48 [worker.py:314]         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP0 pid=61877) ERROR 03-24 16:27:48 [worker.py:314] EZ9999: Inner Error!
(EngineCore_DP0 pid=61877) ERROR 03-24 16:27:48 [worker.py:314] EZ9999[PID: 61877] 2026-03-24-16:27:48.675.580 (EZ9999):  The error from device(chipId:3, dieId:0), serial number is 10, there is an exception of fftsplus aivector error, core id is 0, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0x221d748613, mte error info: 0x7d030be4c7, ifu error info: 0x20002aab28fc0, ccu error info: 0xda6420621f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c10000b080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP0 pid=61877) ERROR 03-24 16:27:48 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP0 pid=61877) ERROR 03-24 16:27:48 [worker.py:314]        The extend info: errcode:(0, 0x200000000000000, 0) errorStr: The MPU address access is invalid. fixp_error0 info: 0x30be4c7, fixp_error1 info: 0x7d, fsmId:0, tslot:5, thread:0, ctxid:0, blk:3, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP0 pid=61877) ERROR 03-24 16:27:48 [worker.py:314]        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP0 pid=61877) ERROR 03-24 16:27:48 [worker.py:314]        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP0 pid=61877) ERROR 03-24 16:27:48 [worker.py:314]        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP0 pid=61877) ERROR 03-24 16:27:48 [worker.py:314] 
(EngineCore_DP0 pid=61877) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP0 pid=61877) Traceback (most recent call last):
(EngineCore_DP0 pid=61877)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=61877)     self.run()
(EngineCore_DP0 pid=61877)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=61877)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=61877)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 312, in ffn_worker_loop
(EngineCore_DP0 pid=61877)     torch.npu.synchronize()
(EngineCore_DP0 pid=61877)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/npu/utils.py", line 72, in synchronize
(EngineCore_DP0 pid=61877)     return torch_npu._C._npu_synchronize()
(EngineCore_DP0 pid=61877)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=61877) RuntimeError: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP0 pid=61877) [ERROR] 2026-03-24-16:27:48 (PID:61877, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP0 pid=61877) [Error]: The aicore execution is abnormal. 
(EngineCore_DP0 pid=61877)         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP0 pid=61877) EZ9999: Inner Error!
(EngineCore_DP0 pid=61877) EZ9999[PID: 61877] 2026-03-24-16:27:48.675.580 (EZ9999):  The error from device(chipId:3, dieId:0), serial number is 10, there is an exception of fftsplus aivector error, core id is 0, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0x221d748613, mte error info: 0x7d030be4c7, ifu error info: 0x20002aab28fc0, ccu error info: 0xda6420621f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c10000b080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP0 pid=61877)         TraceBack (most recent call last):
(EngineCore_DP0 pid=61877)        The extend info: errcode:(0, 0x200000000000000, 0) errorStr: The MPU address access is invalid. fixp_error0 info: 0x30be4c7, fixp_error1 info: 0x7d, fsmId:0, tslot:5, thread:0, ctxid:0, blk:3, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP0 pid=61877)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP0 pid=61877)        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP0 pid=61877)        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP0 pid=61877) 