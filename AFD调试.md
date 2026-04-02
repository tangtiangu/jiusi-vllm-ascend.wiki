A侧：
(EngineCore_DP1 pid=114161) INFO 04-02 11:57:48 [default_loader.py:308] Loading weights took 0.75 seconds
(EngineCore_DP0 pid=114160) INFO 04-02 11:57:48 [default_loader.py:308] Loading weights took 0.72 seconds
(EngineCore_DP1 pid=114161) INFO 04-02 11:57:49 [model_runner_v1.py:2711] Loading model weights took 1.6443 GB
(EngineCore_DP0 pid=114160) INFO 04-02 11:57:49 [model_runner_v1.py:2711] Loading model weights took 1.6443 GB
(EngineCore_DP0 pid=114160) INFO 04-02 11:57:50 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=114160) INFO 04-02 11:57:50 [model_runner_v1.py:2302] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=114161) INFO 04-02 11:57:50 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=114161) INFO 04-02 11:57:50 [model_runner_v1.py:2302] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=114161) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP1 pid=114161) INFO 04-02 11:57:59 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), 1: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP0 pid=114160) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP0 pid=114160) INFO 04-02 11:57:59 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), 1: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP1 pid=114161) INFO 04-02 11:58:01 [backends.py:643] Using cache directory: /root/.cache/vllm/torch_compile_cache/61ef6762ef/rank_0_1/backbone for vLLM's torch.compile
(EngineCore_DP1 pid=114161) INFO 04-02 11:58:01 [backends.py:703] Dynamo bytecode transform time: 1.96 s
(EngineCore_DP0 pid=114160) INFO 04-02 11:58:01 [backends.py:643] Using cache directory: /root/.cache/vllm/torch_compile_cache/61ef6762ef/rank_0_0/backbone for vLLM's torch.compile
(EngineCore_DP0 pid=114160) INFO 04-02 11:58:01 [backends.py:703] Dynamo bytecode transform time: 2.00 s
(EngineCore_DP1 pid=114161) INFO 04-02 11:58:05 [backends.py:278] Compiling a graph for compile range (1, 20) takes 3.06 s
(EngineCore_DP1 pid=114161) INFO 04-02 11:58:05 [monitor.py:34] torch.compile takes 5.02 s in total
(EngineCore_DP0 pid=114160) INFO 04-02 11:58:05 [backends.py:278] Compiling a graph for compile range (1, 20) takes 3.04 s
(EngineCore_DP0 pid=114160) INFO 04-02 11:58:05 [monitor.py:34] torch.compile takes 5.04 s in total
(EngineCore_DP1 pid=114161) INFO 04-02 11:58:09 [model_runner_v1.py:2654] hidden_states before synchronize shape is torch.Size([20, 2048])
(EngineCore_DP0 pid=114160) INFO 04-02 11:58:09 [model_runner_v1.py:2654] hidden_states before synchronize shape is torch.Size([20, 2048])
(EngineCore_DP0 pid=114160) INFO 04-02 11:58:09 [worker.py:370] Available memory: 47947799756, total memory: 65779269632
(EngineCore_DP0 pid=114160) INFO 04-02 11:58:09 [kv_cache_utils.py:1291] GPU KV cache size: 1,541,504 tokens
(EngineCore_DP0 pid=114160) INFO 04-02 11:58:09 [kv_cache_utils.py:1296] Maximum concurrency for 4,096 tokens per request: 376.34x
(EngineCore_DP1 pid=114161) INFO 04-02 11:58:09 [worker.py:370] Available memory: 48238215168, total memory: 65787658240
(EngineCore_DP1 pid=114161) INFO 04-02 11:58:09 [kv_cache_utils.py:1291] GPU KV cache size: 1,550,848 tokens
(EngineCore_DP1 pid=114161) INFO 04-02 11:58:09 [kv_cache_utils.py:1296] Maximum concurrency for 4,096 tokens per request: 378.62x
Capturing CUDA graphs (decode, FULL):   0%|          | 0/1 [00:00<?, ?it/s](EngineCore_DP0 pid=114160) INFO 04-02 11:58:14 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=114161) INFO 04-02 11:58:14 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=114160) INFO 04-02 11:58:14 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP1 pid=114161) INFO 04-02 11:58:14 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP0 pid=114160) INFO 04-02 11:58:14 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=114161) INFO 04-02 11:58:14 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=114161) INFO 04-02 11:58:14 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: True, is_warmup: False
(EngineCore_DP0 pid=114160) INFO 04-02 11:58:14 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: True, is_warmup: False
[rank1]:[W402 11:58:14.950165960 compiler_depend.ts:207] Warning: Waiting for pending NCCL work to finish before starting graph capture. (function operator())
[rank0]:[W402 11:58:14.950171140 compiler_depend.ts:207] Warning: Waiting for pending NCCL work to finish before starting graph capture. (function operator())
(EngineCore_DP1 pid=114161) INFO 04-02 11:58:15 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=114161) INFO 04-02 11:58:15 [model_runner_v1.py:2302] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=114160) INFO 04-02 11:58:15 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=114160) INFO 04-02 11:58:15 [model_runner_v1.py:2302] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]

F侧：
(EngineCore_DP0 pid=114252) jcz dp_metadata_list:{0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)} is_attn_graph_capturing:True is_warmup:False
(EngineCore_DP0 pid=114252) is_ubatch in _dummy_run is False
(EngineCore_DP0 pid=114252) jcz _ffn_forward max_num_tokens:20
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 0, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 0,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 1,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 2, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 2,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 4,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 5, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 5,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 6, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 6,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 7, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 7,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 8, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 8,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 9, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 9,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 10, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 10,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 11, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 11,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 12, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 12,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 13, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 13,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 14, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 14,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 15, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 15,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 16, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 16,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 17, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 17,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 18, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 18,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 19, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 19,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 20, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 20,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 21, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 21,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 22, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 22,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 23, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 23,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 24, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(EngineCore_DP0 pid=114252) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=114252) camp2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=114252) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(EngineCore_DP1 pid=114253) ERROR 04-02 11:58:15 [worker.py:314] FFN worker loop error: capture_end:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:231 NPU function error: c10_npu::acl::AclmdlRICaptureEnd(capture_stream_, &model_ri), error code is 107025
(EngineCore_DP1 pid=114253) ERROR 04-02 11:58:15 [worker.py:314] [ERROR] 2026-04-02-11:58:14 (PID:114253, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore_DP1 pid=114253) ERROR 04-02 11:58:15 [worker.py:314] EE9999: Inner Error!
(EngineCore_DP1 pid=114253) ERROR 04-02 11:58:15 [worker.py:314] EE9999[PID: 114253] 2026-04-02-11:58:14.902.537 (EE9999):  rtStreamEndCapture execution failed, reason=capture model contains a stream that was not joined to the original stream[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=114253) ERROR 04-02 11:58:15 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP1 pid=114253) ERROR 04-02 11:58:15 [worker.py:314]        end capture stream failed, runtime result = 107025[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=114253) ERROR 04-02 11:58:15 [worker.py:314] 
(EngineCore_DP1 pid=114253) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP1 pid=114253) Traceback (most recent call last):
(EngineCore_DP1 pid=114253)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP1 pid=114253)     self.run()
(EngineCore_DP1 pid=114253)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP1 pid=114253)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=114253)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 300, in ffn_worker_loop
(EngineCore_DP1 pid=114253)     self.model_runner.capture_model(
(EngineCore_DP1 pid=114253)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 214, in capture_model
(EngineCore_DP1 pid=114253)     self._capture_model(dp_metadata_list=dp_metadata_list)
(EngineCore_DP1 pid=114253)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 294, in _capture_model
(EngineCore_DP1 pid=114253)     self._capture_single_aclgraph(
(EngineCore_DP1 pid=114253)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 319, in _capture_single_aclgraph
(EngineCore_DP1 pid=114253)     self._dummy_run(aclgraph_runtime_mode=cudagraph_runtime_mode,
(EngineCore_DP1 pid=114253)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 352, in _dummy_run
(EngineCore_DP1 pid=114253)     with torch.npu.graph(aclgraph, pool=self.graph_pool):
(EngineCore_DP1 pid=114253)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/npu/graphs.py", line 397, in __exit__
(EngineCore_DP1 pid=114253)     self.npu_graph.capture_end()
(EngineCore_DP1 pid=114253)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/npu/graphs.py", line 295, in capture_end
(EngineCore_DP1 pid=114253)     super().capture_end()
(EngineCore_DP1 pid=114253) RuntimeError: capture_end:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:231 NPU function error: c10_npu::acl::AclmdlRICaptureEnd(capture_stream_, &model_ri), error code is 107025
(EngineCore_DP1 pid=114253) [ERROR] 2026-04-02-11:58:14 (PID:114253, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore_DP1 pid=114253) EE9999: Inner Error!
(EngineCore_DP1 pid=114253) EE9999[PID: 114253] 2026-04-02-11:58:14.902.537 (EE9999):  rtStreamEndCapture execution failed, reason=capture model contains a stream that was not joined to the original stream[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=114253)         TraceBack (most recent call last):
(EngineCore_DP1 pid=114253)        end capture stream failed, runtime result = 107025[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=114253) 
(EngineCore_DP0 pid=114252) ERROR 04-02 11:58:15 [worker.py:314] FFN worker loop error: capture_end:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:231 NPU function error: c10_npu::acl::AclmdlRICaptureEnd(capture_stream_, &model_ri), error code is 107025
(EngineCore_DP0 pid=114252) ERROR 04-02 11:58:15 [worker.py:314] [ERROR] 2026-04-02-11:58:14 (PID:114252, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore_DP0 pid=114252) ERROR 04-02 11:58:15 [worker.py:314] EE9999: Inner Error!
(EngineCore_DP0 pid=114252) ERROR 04-02 11:58:15 [worker.py:314] EE9999[PID: 114252] 2026-04-02-11:58:14.977.979 (EE9999):  rtStreamEndCapture execution failed, reason=capture model contains a stream that was not joined to the original stream[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP0 pid=114252) ERROR 04-02 11:58:15 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP0 pid=114252) ERROR 04-02 11:58:15 [worker.py:314]        end capture stream failed, runtime result = 107025[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP0 pid=114252) ERROR 04-02 11:58:15 [worker.py:314] 
(EngineCore_DP0 pid=114252) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP0 pid=114252) Traceback (most recent call last):
(EngineCore_DP0 pid=114252)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=114252)     self.run()
(EngineCore_DP0 pid=114252)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=114252)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=114252)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 300, in ffn_worker_loop
(EngineCore_DP0 pid=114252)     self.model_runner.capture_model(
(EngineCore_DP0 pid=114252)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 214, in capture_model
(EngineCore_DP0 pid=114252)     self._capture_model(dp_metadata_list=dp_metadata_list)
(EngineCore_DP0 pid=114252)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 294, in _capture_model
(EngineCore_DP0 pid=114252)     self._capture_single_aclgraph(
(EngineCore_DP0 pid=114252)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 319, in _capture_single_aclgraph
(EngineCore_DP0 pid=114252)     self._dummy_run(aclgraph_runtime_mode=cudagraph_runtime_mode,
(EngineCore_DP0 pid=114252)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 352, in _dummy_run
(EngineCore_DP0 pid=114252)     with torch.npu.graph(aclgraph, pool=self.graph_pool):
(EngineCore_DP0 pid=114252)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/npu/graphs.py", line 397, in __exit__
(EngineCore_DP0 pid=114252)     self.npu_graph.capture_end()
(EngineCore_DP0 pid=114252)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/npu/graphs.py", line 295, in capture_end
(EngineCore_DP0 pid=114252)     super().capture_end()
(EngineCore_DP0 pid=114252) RuntimeError: capture_end:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:231 NPU function error: c10_npu::acl::AclmdlRICaptureEnd(capture_stream_, &model_ri), error code is 107025
(EngineCore_DP0 pid=114252) [ERROR] 2026-04-02-11:58:14 (PID:114252, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore_DP0 pid=114252) EE9999: Inner Error!
(EngineCore_DP0 pid=114252) EE9999[PID: 114252] 2026-04-02-11:58:14.977.979 (EE9999):  rtStreamEndCapture execution failed, reason=capture model contains a stream that was not joined to the original stream[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP0 pid=114252)         TraceBack (most recent call last):
(EngineCore_DP0 pid=114252)        end capture stream failed, runtime result = 107025[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP0 pid=114252) 
