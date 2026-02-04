F侧日志：
(Worker_TP11_EP11 pid=138724) start to ffn profile_run  
(Worker_TP11_EP11 pid=138724) is_ubatch in _dummy_run is True
(Worker_TP11_EP11 pid=138724) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP12_EP12 pid=138730) start to ffn profile_run  
(Worker_TP12_EP12 pid=138730) is_ubatch in _dummy_run is True
(Worker_TP12_EP12 pid=138730) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP0_EP0 pid=138673) start to ffn profile_run  
(Worker_TP0_EP0 pid=138673) is_ubatch in _dummy_run is True
(Worker_TP0_EP0 pid=138673) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP5_EP5 pid=138694) start to ffn profile_run  
(Worker_TP5_EP5 pid=138694) is_ubatch in _dummy_run is True
(Worker_TP5_EP5 pid=138694) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP10_EP10 pid=138719) start to ffn profile_run  
(Worker_TP10_EP10 pid=138719) is_ubatch in _dummy_run is True
(Worker_TP10_EP10 pid=138719) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP15_EP15 pid=138746) start to ffn profile_run  
(Worker_TP15_EP15 pid=138746) is_ubatch in _dummy_run is True
(Worker_TP15_EP15 pid=138746) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP6_EP6 pid=138699) start to ffn profile_run  
(Worker_TP6_EP6 pid=138699) is_ubatch in _dummy_run is True
(Worker_TP6_EP6 pid=138699) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP4_EP4 pid=138689) start to ffn profile_run  
(Worker_TP4_EP4 pid=138689) is_ubatch in _dummy_run is True
(Worker_TP4_EP4 pid=138689) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP8_EP8 pid=138709) start to ffn profile_run  
(Worker_TP8_EP8 pid=138709) is_ubatch in _dummy_run is True
(Worker_TP8_EP8 pid=138709) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP13_EP13 pid=138736) start to ffn profile_run  
(Worker_TP13_EP13 pid=138736) is_ubatch in _dummy_run is True
(Worker_TP13_EP13 pid=138736) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP1_EP1 pid=138676) start to ffn profile_run  
(Worker_TP1_EP1 pid=138676) is_ubatch in _dummy_run is True
(Worker_TP1_EP1 pid=138676) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP2_EP2 pid=138681) start to ffn profile_run  
(Worker_TP2_EP2 pid=138681) is_ubatch in _dummy_run is True
(Worker_TP2_EP2 pid=138681) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP3_EP3 pid=138686) start to ffn profile_run  
(Worker_TP3_EP3 pid=138686) is_ubatch in _dummy_run is True
(Worker_TP3_EP3 pid=138686) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP7_EP7 pid=138704) start to ffn profile_run  
(Worker_TP7_EP7 pid=138704) is_ubatch in _dummy_run is True
(Worker_TP7_EP7 pid=138704) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP9_EP9 pid=138714) start to ffn profile_run  
(Worker_TP9_EP9 pid=138714) is_ubatch in _dummy_run is True
(Worker_TP9_EP9 pid=138714) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP14_EP14 pid=138741) start to ffn profile_run  
(Worker_TP14_EP14 pid=138741) is_ubatch in _dummy_run is True
(Worker_TP14_EP14 pid=138741) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830] WorkerProc hit an exception.
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830] Traceback (most recent call last):
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     output = func(*args, **kwargs)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     self.model_runner.profile_run()
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1870, in compute_ffn_output
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1698, in compute_ffn_output
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1450, in compute_ffn_output
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 199, in compute_moe
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 643, in afd_m2n_ffn_compute
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     shared_out = self._shared_experts(hidden_states)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     return self._call_impl(*args, **kwargs)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     return forward_call(*args, **kwargs)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 234, in forward
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     gate_up, _ = self.gate_up_proj(x)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     return self._call_impl(*args, **kwargs)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     return forward_call(*args, **kwargs)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/linear.py", line 216, in forward
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     return super().forward(input_)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/layers/linear.py", line 565, in forward
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     output_parallel = self.quant_method.apply(self, input_, bias)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/quantization/quant_config.py", line 455, in apply
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     return self.quant_method.apply(layer, x, bias, tp_rank)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/quantization/w8a8_dynamic.py", line 84, in apply
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     output = torch_npu.npu_quant_matmul(
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830] RuntimeError: npu_quant_matmul_symint:third_party/op-plugin/op_plugin/ops/opapi/QuantMatmulKernelNpuOpApi.cpp:211 NPU function error: call aclnnQuantMatmulWeightNz failed, error code is 161002
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830] [ERROR] 2026-02-04-15:51:27 (PID:138673, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830] [PID: 138673] 2026-02-04-15:51:26.847.297 AclNN_Parameter_Error(EZ1001): QuantMatmul not support to process empty tensor currently.
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830] 
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830] Traceback (most recent call last):
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     output = func(*args, **kwargs)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     self.model_runner.profile_run()
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1870, in compute_ffn_output
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1698, in compute_ffn_output
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1450, in compute_ffn_output
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 199, in compute_moe
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 643, in afd_m2n_ffn_compute
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     shared_out = self._shared_experts(hidden_states)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     return self._call_impl(*args, **kwargs)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     return forward_call(*args, **kwargs)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 234, in forward
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     gate_up, _ = self.gate_up_proj(x)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     return self._call_impl(*args, **kwargs)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     return forward_call(*args, **kwargs)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/linear.py", line 216, in forward
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     return super().forward(input_)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/layers/linear.py", line 565, in forward
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     output_parallel = self.quant_method.apply(self, input_, bias)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/quantization/quant_config.py", line 455, in apply
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     return self.quant_method.apply(layer, x, bias, tp_rank)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/quantization/w8a8_dynamic.py", line 84, in apply
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     output = torch_npu.npu_quant_matmul(
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830] RuntimeError: npu_quant_matmul_symint:third_party/op-plugin/op_plugin/ops/opapi/QuantMatmulKernelNpuOpApi.cpp:211 NPU function error: call aclnnQuantMatmulWeightNz failed, error code is 161002
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830] [ERROR] 2026-02-04-15:51:27 (PID:138673, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830] [PID: 138673] 2026-02-04-15:51:26.847.297 AclNN_Parameter_Error(EZ1001): QuantMatmul not support to process empty tensor currently.
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830] 
(Worker_TP0_EP0 pid=138673) ERROR 02-04 15:51:27 [multiproc_executor.py:830] 
[2026-02-04 15:51:27] ERROR afd_ffn_server.py:65: Server error: Worker failed with error 'npu_quant_matmul_symint:third_party/op-plugin/op_plugin/ops/opapi/QuantMatmulKernelNpuOpApi.cpp:211 NPU function error: call aclnnQuantMatmulWeightNz failed, error code is 161002
[ERROR] 2026-02-04-15:51:27 (PID:138673, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
[PID: 138673] 2026-02-04-15:51:26.847.297 AclNN_Parameter_Error(EZ1001): QuantMatmul not support to process empty tensor currently.
', please check the stack trace above for the root cause
[2026-02-04 15:51:27] ERROR afd_ffn_server.py:47: Failed to start AFD FFN server: Worker failed with error 'npu_quant_matmul_symint:third_party/op-plugin/op_plugin/ops/opapi/QuantMatmulKernelNpuOpApi.cpp:211 NPU function error: call aclnnQuantMatmulWeightNz failed, error code is 161002
[ERROR] 2026-02-04-15:51:27 (PID:138673, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
[PID: 138673] 2026-02-04-15:51:26.847.297 AclNN_Parameter_Error(EZ1001): QuantMatmul not support to process empty tensor currently.
', please check the stack trace above for the root cause
[2026-02-04 15:51:27] ERROR afd_ffn_server.py:77: Server error: Worker failed with error 'npu_quant_matmul_symint:third_party/op-plugin/op_plugin/ops/opapi/QuantMatmulKernelNpuOpApi.cpp:211 NPU function error: call aclnnQuantMatmulWeightNz failed, error code is 161002
[ERROR] 2026-02-04-15:51:27 (PID:138673, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
[PID: 138673] 2026-02-04-15:51:26.847.297 AclNN_Parameter_Error(EZ1001): QuantMatmul not support to process empty tensor currently.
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
[ERROR] 2026-02-04-15:51:27 (PID:138673, Device:0, RankID:-1) ERR00100 PTA call acl api failed.

拉起脚本：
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
	         "afd_host": "141.61.73.131",
           "afd_port": "29455"
         }' 2>&1 | tee /home/t00791201/log/v13_attn_eager_cam.log
		 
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
	         "afd_host": "141.61.73.131",
           "afd_port": "29455"
         }' 2>&1 | tee /home/t00791201/log/v13_ffn_eager_cam.log