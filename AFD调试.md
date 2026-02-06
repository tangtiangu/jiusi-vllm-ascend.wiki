F侧日志：
[0;36m(Worker_TP7_EP7 pid=437780)[0;0m start to ffn profile_run  
[0;36m(Worker_TP7_EP7 pid=437780)[0;0m is_ubatch in _dummy_run is True
[0;36m(Worker_TP7_EP7 pid=437780)[0;0m camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830] WorkerProc hit an exception.
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830] Traceback (most recent call last):
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     output = func(*args, **kwargs)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     self.model_runner.profile_run()
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 201, in compute_moe
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 644, in afd_m2n_ffn_compute
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     shared_out = self._shared_experts(shared_hidden_states)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     return self._call_impl(*args, **kwargs)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     return forward_call(*args, **kwargs)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 234, in forward
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     gate_up, _ = self.gate_up_proj(x)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     return self._call_impl(*args, **kwargs)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     return forward_call(*args, **kwargs)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/linear.py", line 216, in forward
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     return super().forward(input_)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/layers/linear.py", line 565, in forward
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     output_parallel = self.quant_method.apply(self, input_, bias)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/quantization/quant_config.py", line 455, in apply
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     return self.quant_method.apply(layer, x, bias, tp_rank)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/quantization/w8a8_dynamic.py", line 84, in apply
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     output = torch_npu.npu_quant_matmul(
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830] RuntimeError: npu_quant_matmul_symint:third_party/op-plugin/op_plugin/ops/opapi/QuantMatmulKernelNpuOpApi.cpp:211 NPU function error: call aclnnQuantMatmulWeightNz failed, error code is 161002
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830] [ERROR] 2026-02-06-15:16:57 (PID:437749, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830] [PID: 437749] 2026-02-06-15:16:57.199.559 AclNN_Parameter_Error(EZ1001): When scale dtype is BF16, out dtype should be BF16 or INT32, actual dtype is DT_FLOAT16
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830] 
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830] Traceback (most recent call last):
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     output = func(*args, **kwargs)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     self.model_runner.profile_run()
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 201, in compute_moe
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 644, in afd_m2n_ffn_compute
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     shared_out = self._shared_experts(shared_hidden_states)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     return self._call_impl(*args, **kwargs)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     return forward_call(*args, **kwargs)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 234, in forward
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     gate_up, _ = self.gate_up_proj(x)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     return self._call_impl(*args, **kwargs)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     return forward_call(*args, **kwargs)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/linear.py", line 216, in forward
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     return super().forward(input_)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/layers/linear.py", line 565, in forward
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     output_parallel = self.quant_method.apply(self, input_, bias)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/quantization/quant_config.py", line 455, in apply
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     return self.quant_method.apply(layer, x, bias, tp_rank)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/quantization/w8a8_dynamic.py", line 84, in apply
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     output = torch_npu.npu_quant_matmul(
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830] RuntimeError: npu_quant_matmul_symint:third_party/op-plugin/op_plugin/ops/opapi/QuantMatmulKernelNpuOpApi.cpp:211 NPU function error: call aclnnQuantMatmulWeightNz failed, error code is 161002
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830] [ERROR] 2026-02-06-15:16:57 (PID:437749, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830] [PID: 437749] 2026-02-06-15:16:57.199.559 AclNN_Parameter_Error(EZ1001): When scale dtype is BF16, out dtype should be BF16 or INT32, actual dtype is DT_FLOAT16
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830] 
[0;36m(Worker_TP0_EP0 pid=437749)[0;0m ERROR 02-06 15:16:57 [multiproc_executor.py:830] 
[2026-02-06 15:16:57] ERROR afd_ffn_server.py:65: Server error: Worker failed with error 'npu_quant_matmul_symint:third_party/op-plugin/op_plugin/ops/opapi/QuantMatmulKernelNpuOpApi.cpp:211 NPU function error: call aclnnQuantMatmulWeightNz failed, error code is 161002
[ERROR] 2026-02-06-15:16:57 (PID:437749, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
[PID: 437749] 2026-02-06-15:16:57.199.559 AclNN_Parameter_Error(EZ1001): When scale dtype is BF16, out dtype should be BF16 or INT32, actual dtype is DT_FLOAT16
', please check the stack trace above for the root cause
[2026-02-06 15:16:57] ERROR afd_ffn_server.py:47: Failed to start AFD FFN server: Worker failed with error 'npu_quant_matmul_symint:third_party/op-plugin/op_plugin/ops/opapi/QuantMatmulKernelNpuOpApi.cpp:211 NPU function error: call aclnnQuantMatmulWeightNz failed, error code is 161002
[ERROR] 2026-02-06-15:16:57 (PID:437749, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
[PID: 437749] 2026-02-06-15:16:57.199.559 AclNN_Parameter_Error(EZ1001): When scale dtype is BF16, out dtype should be BF16 or INT32, actual dtype is DT_FLOAT16
', please check the stack trace above for the root cause
[2026-02-06 15:16:57] ERROR afd_ffn_server.py:77: Server error: Worker failed with error 'npu_quant_matmul_symint:third_party/op-plugin/op_plugin/ops/opapi/QuantMatmulKernelNpuOpApi.cpp:211 NPU function error: call aclnnQuantMatmulWeightNz failed, error code is 161002
[ERROR] 2026-02-06-15:16:57 (PID:437749, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
[PID: 437749] 2026-02-06-15:16:57.199.559 AclNN_Parameter_Error(EZ1001): When scale dtype is BF16, out dtype should be BF16 or INT32, actual dtype is DT_FLOAT16
', please check the stack trace above for the root cause
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/home/ttg/sources/jiusi-vllm/vllm/entrypoints/afd_ffn_server.py", line 91, in <module>
    main(args)
  File "/home/ttg/sources/jiusi-vllm/vllm/entrypoints/afd_ffn_server.py", line 73, in main
    server.start()
  File "/home/ttg/sources/jiusi-vllm/vllm/entrypoints/afd_ffn_server.py", line 44, in start
    self._run_server_loop()
  File "/home/ttg/sources/jiusi-vllm/vllm/entrypoints/afd_ffn_server.py", line 55, in _run_server_loop
    self.model_executor.collective_rpc("start_ffn_server_loop")
  File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 362, in collective_rpc
    return aggregate(get_response())
                     ^^^^^^^^^^^^^^
  File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 345, in get_response
    raise RuntimeError(
RuntimeError: Worker failed with error 'npu_quant_matmul_symint:third_party/op-plugin/op_plugin/ops/opapi/QuantMatmulKernelNpuOpApi.cpp:211 NPU function error: call aclnnQuantMatmulWeightNz failed, error code is 161002
[ERROR] 2026-02-06-15:16:57 (PID:437749, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
[PID: 437749] 2026-02-06-15:16:57.199.559 AclNN_Parameter_Error(EZ1001): When scale dtype is BF16, out dtype should be BF16 or INT32, actual dtype is DT_FLOAT16
', please check the stack trace above for the root cause
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute


拉起命令：
export IF_NAME="enp8s0f4u1"
export LOCAL_IP="141.61.73.131"

export HCCL_IF_IP=${LOCAL_IP}
export HCCL_SOCKET_IFNAME=${IF_NAME}
export GLOO_SOCKET_IFNAME=${IF_NAME}
export TP_SOCKET_IFNAME=${IF_NAME}
export HCCL_BUFFSIZE=2048
export HCCL_EXEC_TIMEOUT=100
export ASCEND_LAUNCH_BLOCKING=0
export PYTORCH_NPU_ALLOC_CONF=max_split_size_mb:256
export ASCEND_RT_VISIBLE_DEVICES=0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15

export TORCHDYNAMO_VERBOSE=1
export OMP_PROC_BIND=false
export OMP_NUM_THREADS=100
export HCCL_BUFFSIZE=2048
export VLLM_USE_V1=1
export VLLM_VERSION="v0.13.0"
export VLLM_ENGINE_ITERATION_TIMEOUT_S=600
vllm serve /home/c00945949/weight/DeepSeek-V3.1_w8a8mix_mtp/ \
        --host 0.0.0.0 \
        --port 8008 \
        --quantization ascend \
		--data-parallel-size 16 \
        --tensor-parallel-size 1 \
        --seed 1024 \
        --enable-expert-parallel \
        --max-num-seqs 20 \
        --max-model-len 4096 \
        --max-num-batched-tokens 20 \
        --trust-remote-code \
        --no-enable-prefix-caching \
        --gpu-memory-utilization 0.9 \
        --enable-dbo \
        --dbo-prefill-token-threshold 12 \
        --dbo-decode-token-threshold 2 \
        --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
        --afd-config \
        '{
           "afd_connector": "camm2nconnector",
           "afd_role": "attention",
           "num_afd_stages": "2",
           "afd_extra_config": {
             "afd_size": "16A16F"
           },
           "compute_gate_on_attention": "True",
	         "afd_host": "141.61.73.132",
           "afd_port": "29455",
		   "quant_mode": "1"
         }' 2>&1 | tee /home/ttg/log/v13_attn_graph_cam_mode_1.log


# FFN
export IF_NAME="enp8s0f4u1"
export LOCAL_IP="141.61.73.132"

export HCCL_IF_IP=${LOCAL_IP}
export HCCL_SOCKET_IFNAME=${IF_NAME}
export GLOO_SOCKET_IFNAME=${IF_NAME}
export TP_SOCKET_IFNAME=${IF_NAME}
export HCCL_BUFFSIZE=2048
export HCCL_EXEC_TIMEOUT=100
export ASCEND_LAUNCH_BLOCKING=0
export PYTORCH_NPU_ALLOC_CONF=max_split_size_mb:256
export ASCEND_RT_VISIBLE_DEVICES=0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15

export TORCHDYNAMO_VERBOSE=1
export OMP_PROC_BIND=false
export OMP_NUM_THREADS=100
export HCCL_BUFFSIZE=2048
export VLLM_USE_V1=1
export VLLM_VERSION="v0.13.0"
export VLLM_ENGINE_ITERATION_TIMEOUT_S=600
python -m vllm.entrypoints.afd_ffn_server /home/c00945949/weight/DeepSeek-V3.1_w8a8mix_mtp/ \
	--data-parallel-size 1 \
        --tensor-parallel-size 16 \
        --seed 1024 \
        --enable-expert-parallel \
        --quantization ascend \
        --max-num-seqs 20 \
        --max-model-len 4096 \
        --max-num-batched-tokens 20 \
        --trust-remote-code \
        --no-enable-prefix-caching \
        --gpu-memory-utilization 0.9 \
        --enable-dbo \
        --dbo-prefill-token-threshold 12 \
        --dbo-decode-token-threshold 2 \
        --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
        --afd-config \
        '{
           "afd_connector": "camm2nconnector",
           "num_afd_stages": "2",
           "afd_role": "ffn",
           "afd_extra_config": {
             "afd_size": "16A16F"
           },
           "compute_gate_on_attention": "True",
	         "afd_host": "141.61.73.132",
           "afd_port": "29455",
		   "quant_mode": "1"
         }' 2>&1 | tee /home/ttg/log/v13_ffn_graph_cam_model_1.log