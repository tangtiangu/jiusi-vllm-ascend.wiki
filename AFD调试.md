F侧日志：
[0;36m(Worker_TP11_EP11 pid=357601)[0;0m INFO 02-05 20:20:46 [fused_moe.py:650] ttg hidden_states.shape: torch.Size([2560, 7168])
[0;36m(Worker_TP11_EP11 pid=357601)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
[0;36m(Worker_TP11_EP11 pid=357601)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
[0;36m(Worker_TP11_EP11 pid=357601)[0;0m ttg unified_apply_mlp: with_quant: True
[0;36m(Worker_TP11_EP11 pid=357601)[0;0m ttg quant_apply_mlp: w1_offset is not None
[0;36m(Worker_TP11_EP11 pid=357601)[0;0m ttg quant_apply_mlp is_mc2: True
[0;36m(Worker_TP11_EP11 pid=357601)[0;0m ttg quant_apply_mlp branch C
[0;36m(Worker_TP11_EP11 pid=357601)[0;0m ttg quant_apply_mlp branch C w1_scale_bias is not None
[0;36m(Worker_TP11_EP11 pid=357601)[0;0m ttg quant_apply_mlp branch C_3
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] WorkerProc hit an exception.
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] Traceback (most recent call last):
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     output = func(*args, **kwargs)
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self.model_runner.profile_run()
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 199, in compute_moe
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 682, in afd_m2n_ffn_compute
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 361, in unified_apply_mlp
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return quant_apply_mlp(hidden_states=hidden_states,
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 259, in quant_apply_mlp
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = torch_npu.npu_grouped_matmul(
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] RuntimeError: npu_grouped_matmul:third_party/op-plugin/op_plugin/ops/opapi/GroupedMatmulKernelNpuOpApi.cpp:252 NPU function error: call aclnnGroupedMatmulWeightNz failed, error code is 161002
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] [ERROR] 2026-02-05-20:20:46 (PID:357596, Device:10, RankID:-1) ERR00100 PTA call acl api failed.
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] [PID: 357596] 2026-02-05-20:20:45.639.524 AclNN_Parameter_Error(EZ1001): Tensor tensor expected dtype is DT_INT32 but found DT_FLOAT.
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         TraceBack (most recent call last):
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         Tensor tensor expected dtype is DT_BFLOAT16 but found DT_FLOAT.
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         GMM: bias dtype does not match with required dtype int32 or bfloat16.
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         CheckFunctionQuantParams failed.
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] 
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] Traceback (most recent call last):
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     output = func(*args, **kwargs)
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self.model_runner.profile_run()
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 199, in compute_moe
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 682, in afd_m2n_ffn_compute
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 361, in unified_apply_mlp
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return quant_apply_mlp(hidden_states=hidden_states,
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 259, in quant_apply_mlp
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = torch_npu.npu_grouped_matmul(
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] RuntimeError: npu_grouped_matmul:third_party/op-plugin/op_plugin/ops/opapi/GroupedMatmulKernelNpuOpApi.cpp:252 NPU function error: call aclnnGroupedMatmulWeightNz failed, error code is 161002
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] [ERROR] 2026-02-05-20:20:46 (PID:357596, Device:10, RankID:-1) ERR00100 PTA call acl api failed.
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] [PID: 357596] 2026-02-05-20:20:45.639.524 AclNN_Parameter_Error(EZ1001): Tensor tensor expected dtype is DT_INT32 but found DT_FLOAT.
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         TraceBack (most recent call last):
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         Tensor tensor expected dtype is DT_BFLOAT16 but found DT_FLOAT.
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         GMM: bias dtype does not match with required dtype int32 or bfloat16.
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         CheckFunctionQuantParams failed.
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] 
[0;36m(Worker_TP10_EP10 pid=357596)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] 
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] WorkerProc hit an exception.
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] Traceback (most recent call last):
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     output = func(*args, **kwargs)
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self.model_runner.profile_run()
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 199, in compute_moe
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 682, in afd_m2n_ffn_compute
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 361, in unified_apply_mlp
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return quant_apply_mlp(hidden_states=hidden_states,
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 259, in quant_apply_mlp
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = torch_npu.npu_grouped_matmul(
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] RuntimeError: npu_grouped_matmul:third_party/op-plugin/op_plugin/ops/opapi/GroupedMatmulKernelNpuOpApi.cpp:252 NPU function error: call aclnnGroupedMatmulWeightNz failed, error code is 161002
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] [ERROR] 2026-02-05-20:20:46 (PID:357590, Device:9, RankID:-1) ERR00100 PTA call acl api failed.
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] [PID: 357590] 2026-02-05-20:20:45.705.943 AclNN_Parameter_Error(EZ1001): Tensor tensor expected dtype is DT_INT32 but found DT_FLOAT.
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         TraceBack (most recent call last):
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         Tensor tensor expected dtype is DT_BFLOAT16 but found DT_FLOAT.
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         GMM: bias dtype does not match with required dtype int32 or bfloat16.
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         CheckFunctionQuantParams failed.
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] 
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] Traceback (most recent call last):
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     output = func(*args, **kwargs)
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self.model_runner.profile_run()
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 199, in compute_moe
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 682, in afd_m2n_ffn_compute
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 361, in unified_apply_mlp
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return quant_apply_mlp(hidden_states=hidden_states,
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 259, in quant_apply_mlp
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = torch_npu.npu_grouped_matmul(
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] RuntimeError: npu_grouped_matmul:third_party/op-plugin/op_plugin/ops/opapi/GroupedMatmulKernelNpuOpApi.cpp:252 NPU function error: call aclnnGroupedMatmulWeightNz failed, error code is 161002
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] [ERROR] 2026-02-05-20:20:46 (PID:357590, Device:9, RankID:-1) ERR00100 PTA call acl api failed.
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] [PID: 357590] 2026-02-05-20:20:45.705.943 AclNN_Parameter_Error(EZ1001): Tensor tensor expected dtype is DT_INT32 but found DT_FLOAT.
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         TraceBack (most recent call last):
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         Tensor tensor expected dtype is DT_BFLOAT16 but found DT_FLOAT.
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         GMM: bias dtype does not match with required dtype int32 or bfloat16.
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         CheckFunctionQuantParams failed.
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] 
[0;36m(Worker_TP9_EP9 pid=357590)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] 
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] WorkerProc hit an exception.
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] Traceback (most recent call last):
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     output = func(*args, **kwargs)
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self.model_runner.profile_run()
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 199, in compute_moe
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 682, in afd_m2n_ffn_compute
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 361, in unified_apply_mlp
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return quant_apply_mlp(hidden_states=hidden_states,
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 259, in quant_apply_mlp
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = torch_npu.npu_grouped_matmul(
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] RuntimeError: npu_grouped_matmul:third_party/op-plugin/op_plugin/ops/opapi/GroupedMatmulKernelNpuOpApi.cpp:252 NPU function error: call aclnnGroupedMatmulWeightNz failed, error code is 161002
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] [ERROR] 2026-02-05-20:20:46 (PID:357563, Device:3, RankID:-1) ERR00100 PTA call acl api failed.
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] [PID: 357563] 2026-02-05-20:20:45.696.564 AclNN_Parameter_Error(EZ1001): Tensor tensor expected dtype is DT_INT32 but found DT_FLOAT.
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         TraceBack (most recent call last):
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         Tensor tensor expected dtype is DT_BFLOAT16 but found DT_FLOAT.
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         GMM: bias dtype does not match with required dtype int32 or bfloat16.
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         CheckFunctionQuantParams failed.
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] 
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] Traceback (most recent call last):
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     output = func(*args, **kwargs)
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self.model_runner.profile_run()
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 199, in compute_moe
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 682, in afd_m2n_ffn_compute
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 361, in unified_apply_mlp
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return quant_apply_mlp(hidden_states=hidden_states,
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 259, in quant_apply_mlp
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     hidden_states = torch_npu.npu_grouped_matmul(
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] RuntimeError: npu_grouped_matmul:third_party/op-plugin/op_plugin/ops/opapi/GroupedMatmulKernelNpuOpApi.cpp:252 NPU function error: call aclnnGroupedMatmulWeightNz failed, error code is 161002
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] [ERROR] 2026-02-05-20:20:46 (PID:357563, Device:3, RankID:-1) ERR00100 PTA call acl api failed.
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830] [PID: 357563] 2026-02-05-20:20:45.696.564 AclNN_Parameter_Error(EZ1001): Tensor tensor expected dtype is DT_INT32 but found DT_FLOAT.
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         TraceBack (most recent call last):
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         Tensor tensor expected dtype is DT_BFLOAT16 but found DT_FLOAT.
[0;36m(Worker_TP3_EP3 pid=357563)[0;0m ERROR 02-05 20:20:46 [multiproc_executor.py:830]         GMM: bias dtype does not match with required dtype int32 or bfloat16.