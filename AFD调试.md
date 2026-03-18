A侧：
(APIServer pid=11245) INFO 03-18 11:22:54 [api_server.py:1424] Starting vLLM API server 0 on http://0.0.0.0:8008
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:38] Available routes are:
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /openapi.json, Methods: GET, HEAD
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /docs, Methods: GET, HEAD
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /docs/oauth2-redirect, Methods: GET, HEAD
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /redoc, Methods: GET, HEAD
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /scale_elastic_ep, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /is_scaling_elastic_ep, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /tokenize, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /detokenize, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /inference/v1/generate, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /pause, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /resume, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /is_paused, Methods: GET
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /metrics, Methods: GET
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /health, Methods: GET
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /load, Methods: GET
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /v1/models, Methods: GET
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /version, Methods: GET
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /v1/responses, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /v1/responses/{response_id}, Methods: GET
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /v1/responses/{response_id}/cancel, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /v1/messages, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /v1/chat/completions, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /v1/completions, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /v1/audio/transcriptions, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /v1/audio/translations, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /ping, Methods: GET
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /ping, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /invocations, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /classify, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /v1/embeddings, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /score, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /v1/score, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /rerank, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /v1/rerank, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /v2/rerank, Methods: POST
(APIServer pid=11245) INFO 03-18 11:22:54 [launcher.py:46] Route: /pooling, Methods: POST
(APIServer pid=11245) WARNING 03-18 11:22:54 [warnings.py:110] /usr/local/python3.11.14/lib/python3.11/site-packages/websockets/legacy/__init__.py:6: DeprecationWarning: websockets.legacy is deprecated; see https://websockets.readthedocs.io/en/stable/howto/upgrade.html for upgrade instructions
(APIServer pid=11245) WARNING 03-18 11:22:54 [warnings.py:110] /usr/local/python3.11.14/lib/python3.11/site-packages/uvicorn/protocols/websockets/websockets_impl.py:17: DeprecationWarning: websockets.server.WebSocketServerProtocol is deprecated
(APIServer pid=11245) INFO:     Started server process [11245]
(APIServer pid=11245) INFO:     Waiting for application startup.
(APIServer pid=11245) INFO:     Application startup complete.
(APIServer pid=11245) `rope_scaling`'s factor field must be a float >= 1, got 40
(APIServer pid=11245) `rope_scaling`'s beta_fast field must be a float, got 32
(APIServer pid=11245) `rope_scaling`'s beta_slow field must be a float, got 1
(APIServer pid=11245) INFO 03-18 11:23:32 [chat_utils.py:590] Detected the chat template content format to be 'string'. You can set `--chat-template-content-format` to override this.
(APIServer pid=11245) WARNING 03-18 11:23:32 [warnings.py:110] /home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/serving_engine.py:1013: DeprecationWarning: max_tokens is deprecated in favor of the max_completion_tokens field
(APIServer pid=11245) WARNING 03-18 11:23:32 [warnings.py:110] /home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/utils.py:212: DeprecationWarning: max_tokens is deprecated in favor of the max_completion_tokens field
(APIServer pid=11245) INFO:     127.0.0.1:50440 - "POST /v1/chat/completions HTTP/1.1" 200 OK
(EngineCore_DP0 pid=11410) INFO 03-18 11:23:32 [model_runner_v1.py:804] Running batch with cudagraph_mode: NONE, batch_descriptor: BatchDescriptor(num_tokens=20, num_reqs=None, uniform=False, has_lora=False), should_ubatch: True, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=11411) INFO 03-18 11:23:32 [model_runner_v1.py:2564] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=11411) INFO 03-18 11:23:32 [model_runner_v1.py:2287] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=11411) INFO 03-18 11:23:32 [model_runner_v1.py:2594] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), 1: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP0 pid=11410) INFO 03-18 11:23:32 [model_runner_v1.py:2287] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 0] ubatch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=11410) INFO 03-18 11:23:32 [model_runner_v1.py:1659] execute_model ubatch_slices is [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=11410) INFO 03-18 11:23:32 [model_runner_v1.py:1720] afd_connector.rank send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), 1: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)}, is_warmup: False, ubatch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=11410) /home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/attention/mla_v1.py:968: UserWarning: To copy construct from a tensor, it is recommended to use sourceTensor.detach().clone() or sourceTensor.detach().clone().requires_grad_(True), rather than torch.tensor(sourceTensor).
(EngineCore_DP0 pid=11410)   current_seq_len = torch.tensor(prefill_metadata.query_lens,
(EngineCore_DP0 pid=11410) INFO 03-18 11:23:32 [model_runner_v1.py:804] Running batch with cudagraph_mode: FULL, batch_descriptor: BatchDescriptor(num_tokens=20, num_reqs=20, uniform=True, has_lora=False), should_ubatch: False, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=11410) INFO 03-18 11:23:32 [model_runner_v1.py:1659] execute_model ubatch_slices is None
(EngineCore_DP1 pid=11411) INFO 03-18 11:23:32 [model_runner_v1.py:2564] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=11410) INFO 03-18 11:23:32 [model_runner_v1.py:1720] afd_connector.rank send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_warmup: False, ubatch_slices: None
(EngineCore_DP1 pid=11411) INFO 03-18 11:23:32 [model_runner_v1.py:2594] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(APIServer pid=11245) INFO 03-18 11:23:34 [loggers.py:248] Engine 000: Avg prompt throughput: 1.8 tokens/s, Avg generation throughput: 0.1 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 0.0%, Prefix cache hit rate: 0.0%
(APIServer pid=11245) INFO 03-18 11:23:44 [loggers.py:248] Engine 000: Avg prompt throughput: 0.0 tokens/s, Avg generation throughput: 0.0 tokens/s, Running: 1 reqs, Waiting: 0 reqs, GPU KV cache usage: 0.0%, Prefix cache hit rate: 0.0%

F侧报错日志：
(EngineCore_DP0 pid=11428) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(EngineCore_DP1 pid=11429) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(EngineCore_DP1 pid=11429) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=11429) camp2pconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=11429) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(EngineCore_DP1 pid=11429) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=11429) camp2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=11429) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(EngineCore_DP1 pid=11429) ERROR 03-18 11:23:33 [worker.py:314] FFN worker loop error: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP1 pid=11429) ERROR 03-18 11:23:33 [worker.py:314] [ERROR] 2026-03-18-11:23:33 (PID:11429, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP1 pid=11429) ERROR 03-18 11:23:33 [worker.py:314] [Error]: The aicore execution is abnormal. 
(EngineCore_DP1 pid=11429) ERROR 03-18 11:23:33 [worker.py:314]         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP1 pid=11429) ERROR 03-18 11:23:33 [worker.py:314] EZ9999: Inner Error!
(EngineCore_DP1 pid=11429) ERROR 03-18 11:23:33 [worker.py:314] EZ9999[PID: 11429] 2026-03-18-11:23:33.815.059 (EZ9999):  The error from device(chipId:2, dieId:1), serial number is 2, there is an exception of fftsplus aivector error, core id is 32, error code = 0x800000, dump info: pc start: 0x12c08135f000, current: 0x12c08135f784, vec error info: 0xe1149300b1, mte error info: 0x7d030c17c7, ifu error info: 0x657109c301480, ccu error info: 0x3128715c0e000029, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c10008b080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP1 pid=11429) ERROR 03-18 11:23:33 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP1 pid=11429) ERROR 03-18 11:23:33 [worker.py:314]        The extend info: errcode:(0x800000, 0, 0) errorStr: The DDR address of the MTE instruction is out of range. fixp_error0 info: 0x30c17c7, fixp_error1 info: 0x7d, fsmId:1, tslot:4, thread:0, ctxid:0, blk:47, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP1 pid=11429) ERROR 03-18 11:23:33 [worker.py:314]        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP1 pid=11429) ERROR 03-18 11:23:33 [worker.py:314]        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=11429) ERROR 03-18 11:23:33 [worker.py:314]        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=11429) ERROR 03-18 11:23:33 [worker.py:314] 
(EngineCore_DP1 pid=11429) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP1 pid=11429) Traceback (most recent call last):
(EngineCore_DP1 pid=11429)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP1 pid=11429)     self.run()
(EngineCore_DP1 pid=11429)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP1 pid=11429)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=11429)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 312, in ffn_worker_loop
(EngineCore_DP1 pid=11429)     torch.npu.synchronize()
(EngineCore_DP1 pid=11429)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/npu/utils.py", line 72, in synchronize
(EngineCore_DP1 pid=11429)     return torch_npu._C._npu_synchronize()
(EngineCore_DP1 pid=11429)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=11429) RuntimeError: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:575 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP1 pid=11429) [ERROR] 2026-03-18-11:23:33 (PID:11429, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP1 pid=11429) [Error]: The aicore execution is abnormal. 
(EngineCore_DP1 pid=11429)         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP1 pid=11429) EZ9999: Inner Error!
(EngineCore_DP1 pid=11429) EZ9999[PID: 11429] 2026-03-18-11:23:33.815.059 (EZ9999):  The error from device(chipId:2, dieId:1), serial number is 2, there is an exception of fftsplus aivector error, core id is 32, error code = 0x800000, dump info: pc start: 0x12c08135f000, current: 0x12c08135f784, vec error info: 0xe1149300b1, mte error info: 0x7d030c17c7, ifu error info: 0x657109c301480, ccu error info: 0x3128715c0e000029, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c10008b080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP1 pid=11429)         TraceBack (most recent call last):
(EngineCore_DP1 pid=11429)        The extend info: errcode:(0x800000, 0, 0) errorStr: The DDR address of the MTE instruction is out of range. fixp_error0 info: 0x30c17c7, fixp_error1 info: 0x7d, fsmId:1, tslot:4, thread:0, ctxid:0, blk:47, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP1 pid=11429)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP1 pid=11429)        rtDeviceSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=11429)        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=11429) 

ASCEND_RT_VISIBLE_DEVICES=2,3 vllm serve /home/j00586476/DSV2LiteWeight \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --max-model-len 4096 \
	--enable-dbo \
	--ubatch-size 2 \
	--dbo-prefill-token-threshold 12 \
	--dbo-decode-token-threshold 2 \
	--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
	--additional-config '{"enable_force_load_balance": "True"}' \
    --afd-config '{"afd_connector":"camp2pconnector", "afd_role": "attention", "num_afd_stages":"2","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29555"}' |& tee /home/ttg_p2p/log/attn_p2p.log



$ FFN
export VLLM_LOGGING_LEVEL=DEBUG
export TORCH_LOGS="+dynamic"

ASCEND_RT_VISIBLE_DEVICES=4,5 vllm serve /home/j00586476/DSV2LiteWeight \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
	--ubatch-size 2 \
	--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
	--additional-config '{"enable_force_load_balance": "True"}' \
    --afd-config '{"afd_connector":"camp2pconnector", "num_afd_stages":"2", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29555"}' |& tee /home/ttg_p2p/log/ffn_p2p.log