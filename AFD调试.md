F侧日志：
handler:0x561030d426f0
(Worker_TP10_EP10 pid=173317) start to ffn profile_run  
(Worker_TP10_EP10 pid=173317) is_ubatch in _dummy_run is True
(Worker_TP10_EP10 pid=173317) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP15_EP15 pid=173344) start to ffn profile_run  
(Worker_TP15_EP15 pid=173344) is_ubatch in _dummy_run is True
(Worker_TP15_EP15 pid=173344) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP8_EP8 pid=173309) start to ffn profile_run  
(Worker_TP8_EP8 pid=173309) is_ubatch in _dummy_run is True
(Worker_TP8_EP8 pid=173309) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP11_EP11 pid=173324) start to ffn profile_run  
(Worker_TP11_EP11 pid=173324) is_ubatch in _dummy_run is True
(Worker_TP11_EP11 pid=173324) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP4_EP4 pid=173289) start to ffn profile_run  
(Worker_TP4_EP4 pid=173289) is_ubatch in _dummy_run is True
(Worker_TP4_EP4 pid=173289) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP13_EP13 pid=173334) start to ffn profile_run  
(Worker_TP13_EP13 pid=173334) is_ubatch in _dummy_run is True
(Worker_TP13_EP13 pid=173334) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP14_EP14 pid=173339) start to ffn profile_run  
(Worker_TP14_EP14 pid=173339) is_ubatch in _dummy_run is True
(Worker_TP14_EP14 pid=173339) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP2_EP2 pid=173281) start to ffn profile_run  
(Worker_TP2_EP2 pid=173281) is_ubatch in _dummy_run is True
(Worker_TP2_EP2 pid=173281) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP6_EP6 pid=173299) start to ffn profile_run  
(Worker_TP6_EP6 pid=173299) is_ubatch in _dummy_run is True
(Worker_TP6_EP6 pid=173299) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP1_EP1 pid=173276) start to ffn profile_run  
(Worker_TP1_EP1 pid=173276) is_ubatch in _dummy_run is True
(Worker_TP1_EP1 pid=173276) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP0_EP0 pid=173273) start to ffn profile_run  
(Worker_TP0_EP0 pid=173273) is_ubatch in _dummy_run is True
(Worker_TP0_EP0 pid=173273) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP5_EP5 pid=173294) start to ffn profile_run  
(Worker_TP5_EP5 pid=173294) is_ubatch in _dummy_run is True
(Worker_TP5_EP5 pid=173294) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP7_EP7 pid=173304) start to ffn profile_run  
(Worker_TP7_EP7 pid=173304) is_ubatch in _dummy_run is True
(Worker_TP7_EP7 pid=173304) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP9_EP9 pid=173312) start to ffn profile_run  
(Worker_TP9_EP9 pid=173312) is_ubatch in _dummy_run is True
(Worker_TP9_EP9 pid=173312) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP3_EP3 pid=173286) start to ffn profile_run  
(Worker_TP3_EP3 pid=173286) is_ubatch in _dummy_run is True
(Worker_TP3_EP3 pid=173286) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP12_EP12 pid=173329) start to ffn profile_run  
(Worker_TP12_EP12 pid=173329) is_ubatch in _dummy_run is True
(Worker_TP12_EP12 pid=173329) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830] WorkerProc hit an exception.
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830] Traceback (most recent call last):
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     output = func(*args, **kwargs)
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     self.model_runner.profile_run()
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 199, in compute_moe
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 669, in afd_m2n_ffn_compute
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 344, in unified_apply_mlp
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     return quant_apply_mlp(hidden_states=hidden_states,
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 237, in quant_apply_mlp
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     hidden_states = torch_npu.npu_grouped_matmul(
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830] RuntimeError: npu_grouped_matmul:third_party/op-plugin/op_plugin/ops/opapi/GroupedMatmulKernelNpuOpApi.cpp:252 NPU function error: call aclnnGroupedMatmulWeightNz failed, error code is 161002
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830] [ERROR] 2026-02-04-17:34:12 (PID:173289, Device:4, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830] [PID: 173289] 2026-02-04-17:34:11.470.514 AclNN_Parameter_Error(EZ1001): Tensor tensor expected dtype is DT_FLOAT but found DT_BFLOAT16.
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]         TraceBack (most recent call last):
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]         GMM: bias dtype does not match with required dtype[DT_FLOAT].
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830] 
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830] Traceback (most recent call last):
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     output = func(*args, **kwargs)
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     self.model_runner.profile_run()
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 199, in compute_moe
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 669, in afd_m2n_ffn_compute
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 344, in unified_apply_mlp
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     return quant_apply_mlp(hidden_states=hidden_states,
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 237, in quant_apply_mlp
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     hidden_states = torch_npu.npu_grouped_matmul(
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830] RuntimeError: npu_grouped_matmul:third_party/op-plugin/op_plugin/ops/opapi/GroupedMatmulKernelNpuOpApi.cpp:252 NPU function error: call aclnnGroupedMatmulWeightNz failed, error code is 161002
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830] [ERROR] 2026-02-04-17:34:12 (PID:173289, Device:4, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830] [PID: 173289] 2026-02-04-17:34:11.470.514 AclNN_Parameter_Error(EZ1001): Tensor tensor expected dtype is DT_FLOAT but found DT_BFLOAT16.
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]         TraceBack (most recent call last):
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830]         GMM: bias dtype does not match with required dtype[DT_FLOAT].
(Worker_TP4_EP4 pid=173289) ERROR 02-04 17:34:12 [multiproc_executor.py:830] 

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