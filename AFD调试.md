(EngineCore_DP0 pid=110013) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(EngineCore_DP0 pid=110013) [2026-04-02 10:06:59] INFO npu_ffn_model_runner_v1.py:315: Capturing ACL graph for dp_metadata_key=((0, (20, 20)),)
(EngineCore_DP0 pid=110013) jcz dp_metadata_list:{0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)} is_attn_graph_capturing:True is_warmup:False
(EngineCore_DP0 pid=110013) is_ubatch in _dummy_run is False
(EngineCore_DP0 pid=110013) jcz _ffn_forward max_num_tokens:20
(EngineCore_DP0 pid=110013) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=110013) camp2pconnector recv_attn_output success ,layer id is 0, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=110014) [2026-04-02 10:06:59] INFO npu_ffn_model_runner_v1.py:315: Capturing ACL graph for dp_metadata_key=((0, (20, 20)),)
(EngineCore_DP1 pid=110014) jcz dp_metadata_list:{0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)} is_attn_graph_capturing:True is_warmup:False
(EngineCore_DP1 pid=110014) is_ubatch in _dummy_run is False
(EngineCore_DP1 pid=110014) jcz _ffn_forward max_num_tokens:20
(EngineCore_DP1 pid=110014) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=110014) camp2pconnector recv_attn_output success ,layer id is 0, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=110013) ERROR 04-02 10:07:00 [worker.py:314] FFN worker loop error: The Inner error is reported as above. The process exits for this inner error, and the current working event is 0xfffe11cc5580.
(EngineCore_DP0 pid=110013) ERROR 04-02 10:07:00 [worker.py:314] Since the operator is called asynchronously, the stacktrace may be inaccurate. If you want to get the accurate stacktrace, please set the environment variable ASCEND_LAUNCH_BLOCKING=1.
(EngineCore_DP0 pid=110013) ERROR 04-02 10:07:00 [worker.py:314] Note: ASCEND_LAUNCH_BLOCKING=1 will force ops to run in synchronous mode, resulting in performance degradation. Please unset ASCEND_LAUNCH_BLOCKING in time after debugging.
(EngineCore_DP0 pid=110013) ERROR 04-02 10:07:00 [worker.py:314] [ERROR] 2026-04-02-10:06:59 (PID:110013, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore_DP0 pid=110013) ERROR 04-02 10:07:00 [worker.py:314] EE9999: Inner Error!
(EngineCore_DP0 pid=110013) ERROR 04-02 10:07:00 [worker.py:314] EE9999[PID: 110013] 2026-04-02-10:06:59.801.436 (EE9999):  rtStreamWaitEvent execution failed, reason=in the model capture scenario, the event wait task has no corresponding event record task[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP0 pid=110013) ERROR 04-02 10:07:00 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP0 pid=110013) ERROR 04-02 10:07:00 [worker.py:314]        stream wait event failed, runtime result = 107024[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP0 pid=110013) ERROR 04-02 10:07:00 [worker.py:314] 
(EngineCore_DP0 pid=110013) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP0 pid=110013) Traceback (most recent call last):
(EngineCore_DP0 pid=110013)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=110013)     self.run()
(EngineCore_DP0 pid=110013)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=110013)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=110013)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 300, in ffn_worker_loop
(EngineCore_DP0 pid=110013)     self.model_runner.capture_model(
(EngineCore_DP0 pid=110013)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 213, in capture_model
(EngineCore_DP0 pid=110013)     self._capture_model(dp_metadata_list=dp_metadata_list)
(EngineCore_DP0 pid=110013)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 293, in _capture_model
(EngineCore_DP0 pid=110013)     self._capture_single_aclgraph(
(EngineCore_DP0 pid=110013)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 318, in _capture_single_aclgraph
(EngineCore_DP0 pid=110013)     self._dummy_run(aclgraph_runtime_mode=cudagraph_runtime_mode,
(EngineCore_DP0 pid=110013)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 353, in _dummy_run
(EngineCore_DP0 pid=110013)     output = self._ffn_forward(
(EngineCore_DP0 pid=110013)              ^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=110013)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _ffn_forward
(EngineCore_DP0 pid=110013)     rank_ffn_output = self._run_ffn_computation(
(EngineCore_DP0 pid=110013)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=110013)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 525, in _run_ffn_computation
(EngineCore_DP0 pid=110013)     rank_ffn_output = self.model.compute_ffn_output(
(EngineCore_DP0 pid=110013)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=110013)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1972, in compute_ffn_output
(EngineCore_DP0 pid=110013)     hidden_states = self.model.compute_ffn_output(
(EngineCore_DP0 pid=110013)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=110013)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1800, in compute_ffn_output
(EngineCore_DP0 pid=110013)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(EngineCore_DP0 pid=110013)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=110013)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1573, in compute_ffn_output
(EngineCore_DP0 pid=110013)     hidden_states = self.mlp(hidden_states)
(EngineCore_DP0 pid=110013)                     ^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=110013)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=110013)     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=110013)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=110013)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=110013)     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=110013)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=110013)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 235, in forward
(EngineCore_DP0 pid=110013)     x = self.act_fn(gate_up)
(EngineCore_DP0 pid=110013)         ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=110013)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=110013)     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=110013)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=110013)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=110013)     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=110013)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=110013)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/custom_op.py", line 47, in forward
(EngineCore_DP0 pid=110013)     return self._forward_method(*args, **kwargs)
(EngineCore_DP0 pid=110013)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=110013)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/activation.py", line 42, in forward_oot
(EngineCore_DP0 pid=110013)     out = torch_npu.npu_swiglu(x)
(EngineCore_DP0 pid=110013)           ^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=110013)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(EngineCore_DP0 pid=110013)     return self._op(*args, **kwargs)
(EngineCore_DP0 pid=110013)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=110013) RuntimeError: The Inner error is reported as above. The process exits for this inner error, and the current working event is 0xfffe11cc5580.
(EngineCore_DP0 pid=110013) Since the operator is called asynchronously, the stacktrace may be inaccurate. If you want to get the accurate stacktrace, please set the environment variable ASCEND_LAUNCH_BLOCKING=1.
(EngineCore_DP0 pid=110013) Note: ASCEND_LAUNCH_BLOCKING=1 will force ops to run in synchronous mode, resulting in performance degradation. Please unset ASCEND_LAUNCH_BLOCKING in time after debugging.
(EngineCore_DP0 pid=110013) [ERROR] 2026-04-02-10:06:59 (PID:110013, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore_DP0 pid=110013) EE9999: Inner Error!
(EngineCore_DP0 pid=110013) EE9999[PID: 110013] 2026-04-02-10:06:59.801.436 (EE9999):  rtStreamWaitEvent execution failed, reason=in the model capture scenario, the event wait task has no corresponding event record task[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP0 pid=110013)         TraceBack (most recent call last):
(EngineCore_DP0 pid=110013)        stream wait event failed, runtime result = 107024[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP0 pid=110013) 
(EngineCore_DP1 pid=110014) ERROR 04-02 10:07:00 [worker.py:314] FFN worker loop error: The Inner error is reported as above. The process exits for this inner error, and the current working event is 0xfffe196c5580.
(EngineCore_DP1 pid=110014) ERROR 04-02 10:07:00 [worker.py:314] Since the operator is called asynchronously, the stacktrace may be inaccurate. If you want to get the accurate stacktrace, please set the environment variable ASCEND_LAUNCH_BLOCKING=1.
(EngineCore_DP1 pid=110014) ERROR 04-02 10:07:00 [worker.py:314] Note: ASCEND_LAUNCH_BLOCKING=1 will force ops to run in synchronous mode, resulting in performance degradation. Please unset ASCEND_LAUNCH_BLOCKING in time after debugging.
(EngineCore_DP1 pid=110014) ERROR 04-02 10:07:00 [worker.py:314] [ERROR] 2026-04-02-10:06:59 (PID:110014, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore_DP1 pid=110014) ERROR 04-02 10:07:00 [worker.py:314] EE9999: Inner Error!
(EngineCore_DP1 pid=110014) ERROR 04-02 10:07:00 [worker.py:314] EE9999[PID: 110014] 2026-04-02-10:06:59.840.574 (EE9999):  rtStreamWaitEvent execution failed, reason=in the model capture scenario, the event wait task has no corresponding event record task[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=110014) ERROR 04-02 10:07:00 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP1 pid=110014) ERROR 04-02 10:07:00 [worker.py:314]        stream wait event failed, runtime result = 107024[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=110014) ERROR 04-02 10:07:00 [worker.py:314] 
(EngineCore_DP1 pid=110014) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP1 pid=110014) Traceback (most recent call last):
(EngineCore_DP1 pid=110014)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP1 pid=110014)     self.run()
(EngineCore_DP1 pid=110014)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP1 pid=110014)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=110014)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 300, in ffn_worker_loop
(EngineCore_DP1 pid=110014)     self.model_runner.capture_model(
(EngineCore_DP1 pid=110014)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 213, in capture_model
(EngineCore_DP1 pid=110014)     self._capture_model(dp_metadata_list=dp_metadata_list)
(EngineCore_DP1 pid=110014)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 293, in _capture_model
(EngineCore_DP1 pid=110014)     self._capture_single_aclgraph(
(EngineCore_DP1 pid=110014)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 318, in _capture_single_aclgraph
(EngineCore_DP1 pid=110014)     self._dummy_run(aclgraph_runtime_mode=cudagraph_runtime_mode,
(EngineCore_DP1 pid=110014)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 353, in _dummy_run
(EngineCore_DP1 pid=110014)     output = self._ffn_forward(
(EngineCore_DP1 pid=110014)              ^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=110014)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _ffn_forward
(EngineCore_DP1 pid=110014)     rank_ffn_output = self._run_ffn_computation(
(EngineCore_DP1 pid=110014)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=110014)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 525, in _run_ffn_computation
(EngineCore_DP1 pid=110014)     rank_ffn_output = self.model.compute_ffn_output(
(EngineCore_DP1 pid=110014)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=110014)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1972, in compute_ffn_output
(EngineCore_DP1 pid=110014)     hidden_states = self.model.compute_ffn_output(
(EngineCore_DP1 pid=110014)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=110014)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1800, in compute_ffn_output
(EngineCore_DP1 pid=110014)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(EngineCore_DP1 pid=110014)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=110014)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1573, in compute_ffn_output
(EngineCore_DP1 pid=110014)     hidden_states = self.mlp(hidden_states)
(EngineCore_DP1 pid=110014)                     ^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=110014)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP1 pid=110014)     return self._call_impl(*args, **kwargs)
(EngineCore_DP1 pid=110014)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=110014)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP1 pid=110014)     return forward_call(*args, **kwargs)
(EngineCore_DP1 pid=110014)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=110014)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 236, in forward
(EngineCore_DP1 pid=110014)     x, _ = self.down_proj(x)
(EngineCore_DP1 pid=110014)            ^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=110014)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP1 pid=110014)     return self._call_impl(*args, **kwargs)
(EngineCore_DP1 pid=110014)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=110014)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP1 pid=110014)     return forward_call(*args, **kwargs)
(EngineCore_DP1 pid=110014)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=110014)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/linear.py", line 312, in forward
(EngineCore_DP1 pid=110014)     return super().forward(input_)
(EngineCore_DP1 pid=110014)            ^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=110014)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/layers/linear.py", line 1404, in forward
(EngineCore_DP1 pid=110014)     output_parallel = self.quant_method.apply(self, input_parallel, bias_)
(EngineCore_DP1 pid=110014)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=110014)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/layers/linear.py", line 240, in apply
(EngineCore_DP1 pid=110014)     return dispatch_unquantized_gemm()(layer, x, layer.weight, bias)
(EngineCore_DP1 pid=110014)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=110014)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/layers/utils.py", line 105, in default_unquantized_gemm
(EngineCore_DP1 pid=110014)     return torch.nn.functional.linear(x, weight, bias)
(EngineCore_DP1 pid=110014)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=110014)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/parameter.py", line 126, in __torch_function__
(EngineCore_DP1 pid=110014)     return super().__torch_function__(func, types, args, kwargs)
(EngineCore_DP1 pid=110014)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=110014) RuntimeError: The Inner error is reported as above. The process exits for this inner error, and the current working event is 0xfffe196c5580.
(EngineCore_DP1 pid=110014) Since the operator is called asynchronously, the stacktrace may be inaccurate. If you want to get the accurate stacktrace, please set the environment variable ASCEND_LAUNCH_BLOCKING=1.
(EngineCore_DP1 pid=110014) Note: ASCEND_LAUNCH_BLOCKING=1 will force ops to run in synchronous mode, resulting in performance degradation. Please unset ASCEND_LAUNCH_BLOCKING in time after debugging.
(EngineCore_DP1 pid=110014) [ERROR] 2026-04-02-10:06:59 (PID:110014, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore_DP1 pid=110014) EE9999: Inner Error!
(EngineCore_DP1 pid=110014) EE9999[PID: 110014] 2026-04-02-10:06:59.840.574 (EE9999):  rtStreamWaitEvent execution failed, reason=in the model capture scenario, the event wait task has no corresponding event record task[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=110014)         TraceBack (most recent call last):
(EngineCore_DP1 pid=110014)        stream wait event failed, runtime result = 107024[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=110014) 
