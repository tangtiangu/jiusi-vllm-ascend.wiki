hts.shape: torch.Size([20, 8])
(Worker_TP1_EP1 pid=38800) ttg ffn_forward group_list.shape: torch.Size([32]), group_list: tensor([ 0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,
(Worker_TP1_EP1 pid=38800)          0,  0,  0,  0,  0, 40, 40, 40,  0,  0,  0,  0,  0,  0],
(Worker_TP1_EP1 pid=38800)        device='npu:1'), topk_ids.shape: torch.Size([20, 8]), topk_ids: tensor([[ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=38800)         [ 4, 26, 25, 56, 55, 57, 24, 13]], device='npu:1', dtype=torch.int32), topk_weights.shape: torch.Size([20, 8])
(Worker_TP0_EP0 pid=38797) ERROR 02-27 10:40:52 [worker.py:320] FFN worker loop error: Error computing FFN: call aclnnE2a failed, detail:[PID: 38797] 2026-02-27-10:40:52.329.068 AclNN_Parameter_Error(EZ1001): Io input dtype or format is not supported, get io input info is expandXOut(DT_BFLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT64, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_BFLOAT16, ND) but supported list is:
(Worker_TP0_EP0 pid=38797) ERROR 02-27 10:40:52 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=38797) ERROR 02-27 10:40:52 [worker.py:320]         SupportInfo[0] expandXOut(DT_FLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT16, ND) 
(Worker_TP0_EP0 pid=38797) ERROR 02-27 10:40:52 [worker.py:320]         SupportInfo[1] expandXOut(DT_BFLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_BFLOAT16, ND) 
(Worker_TP0_EP0 pid=38797) ERROR 02-27 10:40:52 [worker.py:320]         SupportInfo[2] expandXOut(DT_FLOAT, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT, ND) 
(Worker_TP0_EP0 pid=38797) ERROR 02-27 10:40:52 [worker.py:320]         SupportInfo[3] expandXOut(DT_INT8, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT16, ND) 
(Worker_TP0_EP0 pid=38797) ERROR 02-27 10:40:52 [worker.py:320]         Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP0_EP0 pid=38797) ERROR 02-27 10:40:52 [worker.py:320]         Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP0_EP0 pid=38797) ERROR 02-27 10:40:52 [worker.py:320]         Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP0_EP0 pid=38797) ERROR 02-27 10:40:52 [worker.py:320] 
(Worker_TP0_EP0 pid=38797) Exception in thread Thread-2 (ffn_worker_loop):
(Worker_TP0_EP0 pid=38797) Traceback (most recent call last):
(Worker_TP0_EP0 pid=38797)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 170, in execute_model
(Worker_TP0_EP0 pid=38797)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP0_EP0 pid=38797)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=38797)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 457, in _ffn_forward
(Worker_TP0_EP0 pid=38797)     self.connector.send_ffn_output(rank_ffn_output, afd_connector_data, ubatch_idx=ubatch_idx)
(Worker_TP0_EP0 pid=38797)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 277, in send_ffn_output
(Worker_TP0_EP0 pid=38797)     torch.ops.umdk_cam_op_lib.cam_e2a(expandXOut=ffn_output, simulateExpertIds=handle[0],
(Worker_TP0_EP0 pid=38797)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP0_EP0 pid=38797)     return self._op(*args, **kwargs)
(Worker_TP0_EP0 pid=38797)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=38797) RuntimeError: call aclnnE2a failed, detail:[PID: 38797] 2026-02-27-10:40:52.329.068 AclNN_Parameter_Error(EZ1001): Io input dtype or format is not supported, get io input info is expandXOut(DT_BFLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT64, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_BFLOAT16, ND) but supported list is:
(Worker_TP0_EP0 pid=38797)         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=38797)         SupportInfo[0] expandXOut(DT_FLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT16, ND) 
(Worker_TP0_EP0 pid=38797)         SupportInfo[1] expandXOut(DT_BFLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_BFLOAT16, ND) 
(Worker_TP0_EP0 pid=38797)         SupportInfo[2] expandXOut(DT_FLOAT, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT, ND) 
(Worker_TP0_EP0 pid=38797)         SupportInfo[3] expandXOut(DT_INT8, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT16, ND) 
(Worker_TP0_EP0 pid=38797)         Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP0_EP0 pid=38797)         Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP0_EP0 pid=38797)         Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP0_EP0 pid=38797) 
(Worker_TP0_EP0 pid=38797) 
(Worker_TP0_EP0 pid=38797) The above exception was the direct cause of the following exception:
(Worker_TP0_EP0 pid=38797) 
(Worker_TP0_EP0 pid=38797) Traceback (most recent call last):
(Worker_TP0_EP0 pid=38797)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP1_EP1 pid=38800) ERROR 02-27 10:40:52 [worker.py:320] FFN worker loop error: Error computing FFN: call aclnnE2a failed, detail:[PID: 38800] 2026-02-27-10:40:52.330.353 AclNN_Parameter_Error(EZ1001): Io input dtype or format is not supported, get io input info is expandXOut(DT_BFLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT64, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_BFLOAT16, ND) but supported list is:
(Worker_TP1_EP1 pid=38800) ERROR 02-27 10:40:52 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=38800) ERROR 02-27 10:40:52 [worker.py:320]         SupportInfo[0] expandXOut(DT_FLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT16, ND) 
(Worker_TP1_EP1 pid=38800) ERROR 02-27 10:40:52 [worker.py:320]         SupportInfo[1] expandXOut(DT_BFLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_BFLOAT16, ND) 
(Worker_TP1_EP1 pid=38800) ERROR 02-27 10:40:52 [worker.py:320]         SupportInfo[2] expandXOut(DT_FLOAT, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT, ND) 
(Worker_TP1_EP1 pid=38800) ERROR 02-27 10:40:52 [worker.py:320]         SupportInfo[3] expandXOut(DT_INT8, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT16, ND) 
(Worker_TP1_EP1 pid=38800) ERROR 02-27 10:40:52 [worker.py:320]         Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP1_EP1 pid=38800) ERROR 02-27 10:40:52 [worker.py:320]         Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP1_EP1 pid=38800) ERROR 02-27 10:40:52 [worker.py:320]         Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP1_EP1 pid=38800) ERROR 02-27 10:40:52 [worker.py:320] 
(Worker_TP1_EP1 pid=38800) Exception in thread Thread-2 (ffn_worker_loop):
(Worker_TP0_EP0 pid=38797)     self.run()
(Worker_TP1_EP1 pid=38800) Traceback (most recent call last):
(Worker_TP1_EP1 pid=38800)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 170, in execute_model
(Worker_TP0_EP0 pid=38797)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 982, in run
(Worker_TP0_EP0 pid=38797)     self._target(*self._args, **self._kwargs)
(Worker_TP1_EP1 pid=38800)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP0_EP0 pid=38797)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 318, in ffn_worker_loop
(Worker_TP1_EP1 pid=38800)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=38800)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 457, in _ffn_forward
(Worker_TP0_EP0 pid=38797)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP0_EP0 pid=38797)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(Worker_TP0_EP0 pid=38797)     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=38797)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=38797)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 173, in execute_model
(Worker_TP1_EP1 pid=38800)     self.connector.send_ffn_output(rank_ffn_output, afd_connector_data, ubatch_idx=ubatch_idx)
(Worker_TP1_EP1 pid=38800)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 277, in send_ffn_output
(Worker_TP0_EP0 pid=38797)     raise ValueError(
(Worker_TP0_EP0 pid=38797) ValueError: Error computing FFN: call aclnnE2a failed, detail:[PID: 38797] 2026-02-27-10:40:52.329.068 AclNN_Parameter_Error(EZ1001): Io input dtype or format is not supported, get io input info is expandXOut(DT_BFLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT64, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_BFLOAT16, ND) but supported list is:
(Worker_TP0_EP0 pid=38797)         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=38797)         SupportInfo[0] expandXOut(DT_FLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT16, ND) 
(Worker_TP0_EP0 pid=38797)         SupportInfo[1] expandXOut(DT_BFLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_BFLOAT16, ND) 
(Worker_TP0_EP0 pid=38797)         SupportInfo[2] expandXOut(DT_FLOAT, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT, ND) 
(Worker_TP0_EP0 pid=38797)         SupportInfo[3] expandXOut(DT_INT8, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT16, ND) 
(Worker_TP0_EP0 pid=38797)         Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP0_EP0 pid=38797)         Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP0_EP0 pid=38797)         Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP0_EP0 pid=38797) 
(Worker_TP1_EP1 pid=38800)     torch.ops.umdk_cam_op_lib.cam_e2a(expandXOut=ffn_output, simulateExpertIds=handle[0],
(Worker_TP1_EP1 pid=38800)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP1_EP1 pid=38800)     return self._op(*args, **kwargs)
(Worker_TP1_EP1 pid=38800)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=38800) RuntimeError: call aclnnE2a failed, detail:[PID: 38800] 2026-02-27-10:40:52.330.353 AclNN_Parameter_Error(EZ1001): Io input dtype or format is not supported, get io input info is expandXOut(DT_BFLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT64, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_BFLOAT16, ND) but supported list is:
(Worker_TP1_EP1 pid=38800)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=38800)         SupportInfo[0] expandXOut(DT_FLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT16, ND) 
(Worker_TP1_EP1 pid=38800)         SupportInfo[1] expandXOut(DT_BFLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_BFLOAT16, ND) 
(Worker_TP1_EP1 pid=38800)         SupportInfo[2] expandXOut(DT_FLOAT, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT, ND) 
(Worker_TP1_EP1 pid=38800)         SupportInfo[3] expandXOut(DT_INT8, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT16, ND) 
(Worker_TP1_EP1 pid=38800)         Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP1_EP1 pid=38800)         Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP1_EP1 pid=38800)         Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP1_EP1 pid=38800) 
(Worker_TP1_EP1 pid=38800) 
(Worker_TP1_EP1 pid=38800) The above exception was the direct cause of the following exception:
(Worker_TP1_EP1 pid=38800) 
(Worker_TP1_EP1 pid=38800) Traceback (most recent call last):
(Worker_TP1_EP1 pid=38800)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP1_EP1 pid=38800)     self.run()
(Worker_TP1_EP1 pid=38800)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 982, in run
(Worker_TP1_EP1 pid=38800)     self._target(*self._args, **self._kwargs)
(Worker_TP1_EP1 pid=38800)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 318, in ffn_worker_loop
(Worker_TP1_EP1 pid=38800)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP1_EP1 pid=38800)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(Worker_TP1_EP1 pid=38800)     return func(*args, **kwargs)
(Worker_TP1_EP1 pid=38800)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=38800)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 173, in execute_model
(Worker_TP1_EP1 pid=38800)     raise ValueError(
(Worker_TP1_EP1 pid=38800) ValueError: Error computing FFN: call aclnnE2a failed, detail:[PID: 38800] 2026-02-27-10:40:52.330.353 AclNN_Parameter_Error(EZ1001): Io input dtype or format is not supported, get io input info is expandXOut(DT_BFLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT64, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_BFLOAT16, ND) but supported list is:
(Worker_TP1_EP1 pid=38800)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=38800)         SupportInfo[0] expandXOut(DT_FLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT16, ND) 
(Worker_TP1_EP1 pid=38800)         SupportInfo[1] expandXOut(DT_BFLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_BFLOAT16, ND) 
(Worker_TP1_EP1 pid=38800)         SupportInfo[2] expandXOut(DT_FLOAT, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT, ND) 
(Worker_TP1_EP1 pid=38800)         SupportInfo[3] expandXOut(DT_INT8, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT16, ND) 
(Worker_TP1_EP1 pid=38800)         Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP1_EP1 pid=38800)         Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP1_EP1 pid=38800)         Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed

启动命令：
ASCEND_RT_VISIBLE_DEVICES=4,5 vllm serve /home/ttg/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --enforce-eager \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"camm2nconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=6,7 python -m vllm.entrypoints.afd_ffn_server /home/ttg/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
    --afd-config '{"afd_connector":"camm2nconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_ffn_eager_cam.log