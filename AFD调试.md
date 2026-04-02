A侧：
(EngineCore_DP1 pid=113564) INFO 04-02 11:49:12 [kv_cache_utils.py:1291] GPU KV cache size: 1,550,848 tokens
(EngineCore_DP1 pid=113564) INFO 04-02 11:49:12 [kv_cache_utils.py:1296] Maximum concurrency for 4,096 tokens per request: 378.62x
(EngineCore_DP0 pid=113563) INFO 04-02 11:49:12 [worker.py:370] Available memory: 47948229836, total memory: 65779269632
(EngineCore_DP0 pid=113563) INFO 04-02 11:49:12 [kv_cache_utils.py:1291] GPU KV cache size: 1,541,504 tokens
(EngineCore_DP0 pid=113563) INFO 04-02 11:49:12 [kv_cache_utils.py:1296] Maximum concurrency for 4,096 tokens per request: 376.34x
Capturing CUDA graphs (decode, FULL):   0%|          | 0/1 [00:00<?, ?it/s](EngineCore_DP0 pid=113563) INFO 04-02 11:49:17 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=113564) INFO 04-02 11:49:17 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=113563) INFO 04-02 11:49:17 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP1 pid=113564) INFO 04-02 11:49:17 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP1 pid=113564) INFO 04-02 11:49:17 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=113563) INFO 04-02 11:49:17 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=113564) INFO 04-02 11:49:17 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: True, is_warmup: False
(EngineCore_DP0 pid=113563) INFO 04-02 11:49:17 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: True, is_warmup: False
[rank1]:[W402 11:49:17.900286550 compiler_depend.ts:207] Warning: Waiting for pending NCCL work to finish before starting graph capture. (function operator())
[rank0]:[W402 11:49:17.900340040 compiler_depend.ts:207] Warning: Waiting for pending NCCL work to finish before starting graph capture. (function operator())
(EngineCore_DP1 pid=113564) INFO 04-02 11:49:18 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=113564) INFO 04-02 11:49:18 [model_runner_v1.py:2302] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=113563) INFO 04-02 11:49:18 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=113563) INFO 04-02 11:49:18 [model_runner_v1.py:2302] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))

F侧：
(EngineCore_DP0 pid=113585) camp2pconnector recv_attn_output success ,layer id is 24, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=113586) cam send_ffn_output success ,layer id is 15,ubatch_idx is 0
(EngineCore_DP1 pid=113586) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=113586) camp2pconnector recv_attn_output success ,layer id is 16, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=113585) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(EngineCore_DP0 pid=113585) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=113585) camp2pconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=113586) cam send_ffn_output success ,layer id is 16,ubatch_idx is 0
(EngineCore_DP1 pid=113586) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=113586) camp2pconnector recv_attn_output success ,layer id is 17, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=113585) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(EngineCore_DP0 pid=113585) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=113585) camp2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=113586) cam send_ffn_output success ,layer id is 17,ubatch_idx is 0
(EngineCore_DP1 pid=113586) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=113586) camp2pconnector recv_attn_output success ,layer id is 18, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=113585) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(EngineCore_DP1 pid=113586) cam send_ffn_output success ,layer id is 18,ubatch_idx is 0
(EngineCore_DP1 pid=113586) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=113586) camp2pconnector recv_attn_output success ,layer id is 19, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=113586) cam send_ffn_output success ,layer id is 19,ubatch_idx is 0
(EngineCore_DP1 pid=113586) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=113586) camp2pconnector recv_attn_output success ,layer id is 20, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=113586) cam send_ffn_output success ,layer id is 20,ubatch_idx is 0
(EngineCore_DP1 pid=113586) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=113586) camp2pconnector recv_attn_output success ,layer id is 21, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=113586) cam send_ffn_output success ,layer id is 21,ubatch_idx is 0
(EngineCore_DP1 pid=113586) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=113586) camp2pconnector recv_attn_output success ,layer id is 22, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=113586) cam send_ffn_output success ,layer id is 22,ubatch_idx is 0
(EngineCore_DP1 pid=113586) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=113586) camp2pconnector recv_attn_output success ,layer id is 23, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=113586) cam send_ffn_output success ,layer id is 23,ubatch_idx is 0
(EngineCore_DP1 pid=113586) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=113586) camp2pconnector recv_attn_output success ,layer id is 24, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=113586) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(EngineCore_DP1 pid=113586) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=113586) camp2pconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=113586) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(EngineCore_DP1 pid=113586) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=113586) camp2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=113586) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(EngineCore_DP0 pid=113585) [2026-04-02 11:49:17] INFO npu_ffn_model_runner_v1.py:319: Capturing ACL graph for dp_metadata_key=((0, (20, 20)),)
(EngineCore_DP0 pid=113585) jcz dp_metadata_list:{0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)} is_attn_graph_capturing:True is_warmup:False
(EngineCore_DP0 pid=113585) is_ubatch in _dummy_run is False
(EngineCore_DP0 pid=113585) jcz _ffn_forward max_num_tokens:20
(EngineCore_DP0 pid=113585) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=113585) camp2pconnector recv_attn_output success ,layer id is 0, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=113585) ERROR 04-02 11:49:18 [worker.py:314] FFN worker loop error: The Inner error is reported as above. The process exits for this inner error, and the current working event is 0xfffeb955ca00.
(EngineCore_DP0 pid=113585) ERROR 04-02 11:49:18 [worker.py:314] Since the operator is called asynchronously, the stacktrace may be inaccurate. If you want to get the accurate stacktrace, please set the environment variable ASCEND_LAUNCH_BLOCKING=1.
(EngineCore_DP0 pid=113585) ERROR 04-02 11:49:18 [worker.py:314] Note: ASCEND_LAUNCH_BLOCKING=1 will force ops to run in synchronous mode, resulting in performance degradation. Please unset ASCEND_LAUNCH_BLOCKING in time after debugging.
(EngineCore_DP0 pid=113585) ERROR 04-02 11:49:18 [worker.py:314] [ERROR] 2026-04-02-11:49:17 (PID:113585, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore_DP0 pid=113585) ERROR 04-02 11:49:18 [worker.py:314] EE9999: Inner Error!
(EngineCore_DP0 pid=113585) ERROR 04-02 11:49:18 [worker.py:314] EE9999[PID: 113585] 2026-04-02-11:49:17.840.505 (EE9999):  rtStreamWaitEvent execution failed, reason=in the model capture scenario, the event wait task has no corresponding event record task[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP0 pid=113585) ERROR 04-02 11:49:18 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP0 pid=113585) ERROR 04-02 11:49:18 [worker.py:314]        stream wait event failed, runtime result = 107024[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP0 pid=113585) ERROR 04-02 11:49:18 [worker.py:314] 
(EngineCore_DP0 pid=113585) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP0 pid=113585) Traceback (most recent call last):
(EngineCore_DP0 pid=113585)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=113585)     self.run()
(EngineCore_DP0 pid=113585)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=113585)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=113585)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 300, in ffn_worker_loop
(EngineCore_DP0 pid=113585)     self.model_runner.capture_model(
(EngineCore_DP0 pid=113585)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 217, in capture_model
(EngineCore_DP0 pid=113585)     self._capture_model(dp_metadata_list=dp_metadata_list)
(EngineCore_DP0 pid=113585)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 297, in _capture_model
(EngineCore_DP0 pid=113585)     self._capture_single_aclgraph(
(EngineCore_DP0 pid=113585)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 322, in _capture_single_aclgraph
(EngineCore_DP0 pid=113585)     self._dummy_run(aclgraph_runtime_mode=cudagraph_runtime_mode,
(EngineCore_DP0 pid=113585)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 357, in _dummy_run
(EngineCore_DP0 pid=113585)     output = self._ffn_forward(
(EngineCore_DP0 pid=113585)              ^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=113585)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 509, in _ffn_forward
(EngineCore_DP0 pid=113585)     self.connector.send_ffn_output(rank_ffn_output, afd_connector_data, ubatch_idx=ubatch_idx)
(EngineCore_DP0 pid=113585)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 330, in send_ffn_output
(EngineCore_DP0 pid=113585)     torch.ops.umdk_cam_op_lib.e2a(expand_x=ffn_output, atten_batch_size=handle[4],
(EngineCore_DP0 pid=113585)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(EngineCore_DP0 pid=113585)     return self._op(*args, **kwargs)
(EngineCore_DP0 pid=113585)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=113585) RuntimeError: The Inner error is reported as above. The process exits for this inner error, and the current working event is 0xfffeb955ca00.
(EngineCore_DP0 pid=113585) Since the operator is called asynchronously, the stacktrace may be inaccurate. If you want to get the accurate stacktrace, please set the environment variable ASCEND_LAUNCH_BLOCKING=1.
(EngineCore_DP0 pid=113585) Note: ASCEND_LAUNCH_BLOCKING=1 will force ops to run in synchronous mode, resulting in performance degradation. Please unset ASCEND_LAUNCH_BLOCKING in time after debugging.
(EngineCore_DP0 pid=113585) [ERROR] 2026-04-02-11:49:17 (PID:113585, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore_DP0 pid=113585) EE9999: Inner Error!
(EngineCore_DP0 pid=113585) EE9999[PID: 113585] 2026-04-02-11:49:17.840.505 (EE9999):  rtStreamWaitEvent execution failed, reason=in the model capture scenario, the event wait task has no corresponding event record task[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP0 pid=113585)         TraceBack (most recent call last):
(EngineCore_DP0 pid=113585)        stream wait event failed, runtime result = 107024[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP0 pid=113585) 
(EngineCore_DP1 pid=113586) [2026-04-02 11:49:18] INFO npu_ffn_model_runner_v1.py:319: Capturing ACL graph for dp_metadata_key=((0, (20, 20)),)
(EngineCore_DP1 pid=113586) jcz dp_metadata_list:{0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)} is_attn_graph_capturing:True is_warmup:False
(EngineCore_DP1 pid=113586) is_ubatch in _dummy_run is False
(EngineCore_DP1 pid=113586) jcz _ffn_forward max_num_tokens:20
(EngineCore_DP1 pid=113586) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=113586) camp2pconnector recv_attn_output success ,layer id is 0, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=113586) ERROR 04-02 11:49:18 [worker.py:314] FFN worker loop error: The Inner error is reported as above. The process exits for this inner error, and the current working event is 0xfffe9fbdca00.
(EngineCore_DP1 pid=113586) ERROR 04-02 11:49:18 [worker.py:314] Since the operator is called asynchronously, the stacktrace may be inaccurate. If you want to get the accurate stacktrace, please set the environment variable ASCEND_LAUNCH_BLOCKING=1.
(EngineCore_DP1 pid=113586) ERROR 04-02 11:49:18 [worker.py:314] Note: ASCEND_LAUNCH_BLOCKING=1 will force ops to run in synchronous mode, resulting in performance degradation. Please unset ASCEND_LAUNCH_BLOCKING in time after debugging.
(EngineCore_DP1 pid=113586) ERROR 04-02 11:49:18 [worker.py:314] [ERROR] 2026-04-02-11:49:18 (PID:113586, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore_DP1 pid=113586) ERROR 04-02 11:49:18 [worker.py:314] EE9999: Inner Error!
(EngineCore_DP1 pid=113586) ERROR 04-02 11:49:18 [worker.py:314] EE9999[PID: 113586] 2026-04-02-11:49:18.109.279 (EE9999):  rtStreamWaitEvent execution failed, reason=in the model capture scenario, the event wait task has no corresponding event record task[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=113586) ERROR 04-02 11:49:18 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP1 pid=113586) ERROR 04-02 11:49:18 [worker.py:314]        stream wait event failed, runtime result = 107024[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=113586) ERROR 04-02 11:49:18 [worker.py:314] 
(EngineCore_DP1 pid=113586) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP1 pid=113586) Traceback (most recent call last):
(EngineCore_DP1 pid=113586)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP1 pid=113586)     self.run()
(EngineCore_DP1 pid=113586)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP1 pid=113586)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=113586)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 300, in ffn_worker_loop
(EngineCore_DP1 pid=113586)     self.model_runner.capture_model(
(EngineCore_DP1 pid=113586)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 217, in capture_model
(EngineCore_DP1 pid=113586)     self._capture_model(dp_metadata_list=dp_metadata_list)
(EngineCore_DP1 pid=113586)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 297, in _capture_model
(EngineCore_DP1 pid=113586)     self._capture_single_aclgraph(
(EngineCore_DP1 pid=113586)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 322, in _capture_single_aclgraph
(EngineCore_DP1 pid=113586)     self._dummy_run(aclgraph_runtime_mode=cudagraph_runtime_mode,
(EngineCore_DP1 pid=113586)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 357, in _dummy_run
(EngineCore_DP1 pid=113586)     output = self._ffn_forward(
(EngineCore_DP1 pid=113586)              ^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=113586)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 496, in _ffn_forward
(EngineCore_DP1 pid=113586)     rank_ffn_output = self._run_ffn_computation(
(EngineCore_DP1 pid=113586)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=113586)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 526, in _run_ffn_computation
(EngineCore_DP1 pid=113586)     rank_ffn_output = self.model.compute_ffn_output(
(EngineCore_DP1 pid=113586)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=113586)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1972, in compute_ffn_output
(EngineCore_DP1 pid=113586)     hidden_states = self.model.compute_ffn_output(
(EngineCore_DP1 pid=113586)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=113586)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1800, in compute_ffn_output
(EngineCore_DP1 pid=113586)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(EngineCore_DP1 pid=113586)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=113586)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1573, in compute_ffn_output
(EngineCore_DP1 pid=113586)     hidden_states = self.mlp(hidden_states)
(EngineCore_DP1 pid=113586)                     ^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=113586)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP1 pid=113586)     return self._call_impl(*args, **kwargs)
(EngineCore_DP1 pid=113586)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=113586)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP1 pid=113586)     return forward_call(*args, **kwargs)
(EngineCore_DP1 pid=113586)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=113586)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 235, in forward
(EngineCore_DP1 pid=113586)     x = self.act_fn(gate_up)
(EngineCore_DP1 pid=113586)         ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=113586)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP1 pid=113586)     return self._call_impl(*args, **kwargs)
(EngineCore_DP1 pid=113586)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=113586)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP1 pid=113586)     return forward_call(*args, **kwargs)
(EngineCore_DP1 pid=113586)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=113586)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/custom_op.py", line 47, in forward
(EngineCore_DP1 pid=113586)     return self._forward_method(*args, **kwargs)
(EngineCore_DP1 pid=113586)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=113586)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/activation.py", line 42, in forward_oot
(EngineCore_DP1 pid=113586)     out = torch_npu.npu_swiglu(x)
(EngineCore_DP1 pid=113586)           ^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=113586)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(EngineCore_DP1 pid=113586)     return self._op(*args, **kwargs)
(EngineCore_DP1 pid=113586)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=113586) RuntimeError: The Inner error is reported as above. The process exits for this inner error, and the current working event is 0xfffe9fbdca00.
(EngineCore_DP1 pid=113586) Since the operator is called asynchronously, the stacktrace may be inaccurate. If you want to get the accurate stacktrace, please set the environment variable ASCEND_LAUNCH_BLOCKING=1.
(EngineCore_DP1 pid=113586) Note: ASCEND_LAUNCH_BLOCKING=1 will force ops to run in synchronous mode, resulting in performance degradation. Please unset ASCEND_LAUNCH_BLOCKING in time after debugging.
(EngineCore_DP1 pid=113586) [ERROR] 2026-04-02-11:49:18 (PID:113586, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore_DP1 pid=113586) EE9999: Inner Error!
(EngineCore_DP1 pid=113586) EE9999[PID: 113586] 2026-04-02-11:49:18.109.279 (EE9999):  rtStreamWaitEvent execution failed, reason=in the model capture scenario, the event wait task has no corresponding event record task[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=113586)         TraceBack (most recent call last):
(EngineCore_DP1 pid=113586)        stream wait event failed, runt