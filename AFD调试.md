F侧日志：
(Worker_TP14_EP14 pid=222529) start to ffn profile_run  
(Worker_TP14_EP14 pid=222529) is_ubatch in _dummy_run is True
(Worker_TP14_EP14 pid=222529) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP10_EP10 pid=222508) start to ffn profile_run  
(Worker_TP10_EP10 pid=222508) is_ubatch in _dummy_run is True
(Worker_TP10_EP10 pid=222508) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP11_EP11 pid=222513) start to ffn profile_run  
(Worker_TP11_EP11 pid=222513) is_ubatch in _dummy_run is True
(Worker_TP11_EP11 pid=222513) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP8_EP8 pid=222498) start to ffn profile_run  
(Worker_TP8_EP8 pid=222498) is_ubatch in _dummy_run is True
(Worker_TP8_EP8 pid=222498) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP9_EP9 pid=222503) start to ffn profile_run  
(Worker_TP9_EP9 pid=222503) is_ubatch in _dummy_run is True
(Worker_TP9_EP9 pid=222503) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP12_EP12 pid=222518) start to ffn profile_run  
(Worker_TP12_EP12 pid=222518) is_ubatch in _dummy_run is True
(Worker_TP12_EP12 pid=222518) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP7_EP7 pid=222493) start to ffn profile_run  
(Worker_TP7_EP7 pid=222493) is_ubatch in _dummy_run is True
(Worker_TP7_EP7 pid=222493) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP2_EP2 pid=222470) start to ffn profile_run  
(Worker_TP2_EP2 pid=222470) is_ubatch in _dummy_run is True
(Worker_TP2_EP2 pid=222470) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP0_EP0 pid=222462) start to ffn profile_run  
(Worker_TP0_EP0 pid=222462) is_ubatch in _dummy_run is True
(Worker_TP0_EP0 pid=222462) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP13_EP13 pid=222523) start to ffn profile_run  
(Worker_TP13_EP13 pid=222523) is_ubatch in _dummy_run is True
(Worker_TP13_EP13 pid=222523) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP5_EP5 pid=222483) start to ffn profile_run  
(Worker_TP5_EP5 pid=222483) is_ubatch in _dummy_run is True
(Worker_TP5_EP5 pid=222483) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP3_EP3 pid=222475) start to ffn profile_run  
(Worker_TP3_EP3 pid=222475) is_ubatch in _dummy_run is True
(Worker_TP3_EP3 pid=222475) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP4_EP4 pid=222479) start to ffn profile_run  
(Worker_TP4_EP4 pid=222479) is_ubatch in _dummy_run is True
(Worker_TP4_EP4 pid=222479) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP1_EP1 pid=222465) start to ffn profile_run  
(Worker_TP1_EP1 pid=222465) is_ubatch in _dummy_run is True
(Worker_TP1_EP1 pid=222465) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP6_EP6 pid=222488) start to ffn profile_run  
(Worker_TP6_EP6 pid=222488) is_ubatch in _dummy_run is True
(Worker_TP6_EP6 pid=222488) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP15_EP15 pid=222534) start to ffn profile_run  
(Worker_TP15_EP15 pid=222534) is_ubatch in _dummy_run is True
(Worker_TP15_EP15 pid=222534) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830] WorkerProc hit an exception.
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830] Traceback (most recent call last):
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     output = func(*args, **kwargs)
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     self.model_runner.profile_run()
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 199, in compute_moe
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 673, in afd_m2n_ffn_compute
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 344, in unified_apply_mlp
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     return quant_apply_mlp(hidden_states=hidden_states,
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 174, in quant_apply_mlp
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     hidden_states = torch_npu.npu_grouped_matmul(
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830] RuntimeError: npu_grouped_matmul:third_party/op-plugin/op_plugin/ops/opapi/GroupedMatmulKernelNpuOpApi.cpp:252 NPU function error: call aclnnGroupedMatmulWeightNz failed, error code is 161002
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830] [ERROR] 2026-02-05-11:57:21 (PID:222518, Device:12, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830] [PID: 222518] 2026-02-05-11:57:21.338.508 AclNN_Parameter_Error(EZ1001): The dtypes of x[DT_BFLOAT16]-weight[DT_INT8] do not match with required dtype.Only supported x-weight: INT8-INT8,BF16-BF16,FP16-FP16,INT8-INT4, INT4-INT4,FP16/BF16-FP4_E2M1
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]         TraceBack (most recent call last):
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]         ParamsWeightNzDtype failed.
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830] Traceback (most recent call last):
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     output = func(*args, **kwargs)
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     self.model_runner.profile_run()
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 199, in compute_moe
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 673, in afd_m2n_ffn_compute
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 344, in unified_apply_mlp
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     return quant_apply_mlp(hidden_states=hidden_states,
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 174, in quant_apply_mlp
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     hidden_states = torch_npu.npu_grouped_matmul(
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830] RuntimeError: npu_grouped_matmul:third_party/op-plugin/op_plugin/ops/opapi/GroupedMatmulKernelNpuOpApi.cpp:252 NPU function error: call aclnnGroupedMatmulWeightNz failed, error code is 161002
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830] [ERROR] 2026-02-05-11:57:21 (PID:222518, Device:12, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830] [PID: 222518] 2026-02-05-11:57:21.338.508 AclNN_Parameter_Error(EZ1001): The dtypes of x[DT_BFLOAT16]-weight[DT_INT8] do not match with required dtype.Only supported x-weight: INT8-INT8,BF16-BF16,FP16-FP16,INT8-INT4, INT4-INT4,FP16/BF16-FP4_E2M1
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]         TraceBack (most recent call last):
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830]         ParamsWeightNzDtype failed.
(Worker_TP12_EP12 pid=222518) ERROR 02-05 11:57:21 [multiproc_executor.py:830] 
