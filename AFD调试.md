F侧日志：
Worker_TP0_EP0 pid=447583) start to ffn profile_run  
(Worker_TP0_EP0 pid=447583) is_ubatch in _dummy_run is True
(Worker_TP0_EP0 pid=447583) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP0_EP0 pid=447583) WARNING 02-06 16:33:39 [vllm.py:1414] Current vLLM config is not set.
(Worker_TP0_EP0 pid=447583) INFO 02-06 16:33:39 [scheduler.py:230] Chunked prefill is enabled with max_num_batched_tokens=2048.
(Worker_TP0_EP0 pid=447583) WARNING 02-06 16:33:39 [platform.py:193] Model config is missing. This may indicate that we are running a test case
(Worker_TP0_EP0 pid=447583) INFO 02-06 16:33:39 [platform.py:256] PIECEWISE compilation enabled on NPU. use_inductor not supported - using only ACL Graph mode
(Worker_TP0_EP0 pid=447583) WARNING 02-06 16:33:39 [utils.py:507] Got empty model config. This typically occurs when an empty vllm_config is initialized (e.g., in unit tests), where config updates are intentionally skipped.
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830] WorkerProc hit an exception.
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830] Traceback (most recent call last):
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     output = func(*args, **kwargs)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     self.model_runner.profile_run()
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 201, in compute_moe
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 645, in afd_m2n_ffn_compute
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     shared_out = self._shared_experts(hidden_states)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     return self._call_impl(*args, **kwargs)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     return forward_call(*args, **kwargs)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 234, in forward
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     gate_up, _ = self.gate_up_proj(x)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     return self._call_impl(*args, **kwargs)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     return forward_call(*args, **kwargs)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/linear.py", line 216, in forward
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     return super().forward(input_)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/layers/linear.py", line 565, in forward
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     output_parallel = self.quant_method.apply(self, input_, bias)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/quantization/quant_config.py", line 455, in apply
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     return self.quant_method.apply(layer, x, bias, tp_rank)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/quantization/w8a8_dynamic.py", line 87, in apply
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     output_dtype = get_current_vllm_config().model_config.dtype
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830] AttributeError: 'NoneType' object has no attribute 'dtype'
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830] Traceback (most recent call last):
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     output = func(*args, **kwargs)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     self.model_runner.profile_run()
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 201, in compute_moe
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 645, in afd_m2n_ffn_compute
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     shared_out = self._shared_experts(hidden_states)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     return self._call_impl(*args, **kwargs)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     return forward_call(*args, **kwargs)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 234, in forward
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     gate_up, _ = self.gate_up_proj(x)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     return self._call_impl(*args, **kwargs)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     return forward_call(*args, **kwargs)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/linear.py", line 216, in forward
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     return super().forward(input_)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/layers/linear.py", line 565, in forward
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     output_parallel = self.quant_method.apply(self, input_, bias)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/quantization/quant_config.py", line 455, in apply
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     return self.quant_method.apply(layer, x, bias, tp_rank)
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/quantization/w8a8_dynamic.py", line 87, in apply
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]     output_dtype = get_current_vllm_config().model_config.dtype
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830]                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830] AttributeError: 'NoneType' object has no attribute 'dtype'
(Worker_TP0_EP0 pid=447583) ERROR 02-06 16:33:39 [multiproc_executor.py:830] 
[2026-02-06 16:33:39] ERROR afd_ffn_server.py:65: Server error: Worker failed with error ''NoneType' object has no attribute 'dtype'', please check the stack trace above for the root cause
[2026-02-06 16:33:39] ERROR afd_ffn_server.py:47: Failed to start AFD FFN server: Worker failed with error ''NoneType' object has no attribute 'dtype'', please check the stack trace above for the root cause
[2026-02-06 16:33:39] ERROR afd_ffn_server.py:77: Server error: Worker failed with error ''NoneType' object has no attribute 'dtype'', please check the stack trace above for the root cause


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