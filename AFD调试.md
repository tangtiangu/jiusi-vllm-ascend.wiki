Worker_TP1_EP1 pid=32539) Traceback (most recent call last):
(Worker_TP1_EP1 pid=32539)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 170, in execute_model
(Worker_TP1_EP1 pid=32539)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP1_EP1 pid=32539)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32539)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
(Worker_TP1_EP1 pid=32539)     rank_ffn_output = self._run_ffn_computation(
(Worker_TP1_EP1 pid=32539)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32539)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
(Worker_TP1_EP1 pid=32539)     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=32539)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32539)   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1877, in compute_ffn_output
(Worker_TP1_EP1 pid=32539)     hidden_states = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=32539)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32539)   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1705, in compute_ffn_output
(Worker_TP1_EP1 pid=32539)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP1_EP1 pid=32539)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32539)   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1456, in compute_ffn_output
(Worker_TP1_EP1 pid=32539)     hidden_states = self.mlp.afd_forward(
(Worker_TP1_EP1 pid=32539)                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32539)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseekv3.py", line 193, in afd_forward
(Worker_TP1_EP1 pid=32539)     fused_moe_out = afd_connector.compute_moe(
(Worker_TP1_EP1 pid=32539)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32539)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 209, in compute_moe
(Worker_TP1_EP1 pid=32539)     return experts.afd_m2n_ffn_compute(
(Worker_TP1_EP1 pid=32539)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32539)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 804, in afd_m2n_ffn_compute
(Worker_TP1_EP1 pid=32539)     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
(Worker_TP1_EP1 pid=32539)                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32539)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 361, in unified_apply_mlp
(Worker_TP1_EP1 pid=32539)     return unquant_apply_mlp(hidden_states=hidden_states,
(Worker_TP1_EP1 pid=32539)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32539)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 290, in unquant_apply_mlp
(Worker_TP1_EP1 pid=32539)     gate_up_out = torch_npu.npu_grouped_matmul(
(Worker_TP1_EP1 pid=32539)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32539)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP1_EP1 pid=32539)     return self._op(*args, **kwargs)
(Worker_TP1_EP1 pid=32539)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32539) RuntimeError: npu_grouped_matmul:third_party/op-plugin/op_plugin/ops/opapi/GroupedMatmulKernelNpuOpApi.cpp:266 NPU function error: call aclnnGroupedMatmulV5 failed, error code is 161002
(Worker_TP1_EP1 pid=32539) [ERROR] 2026-02-26-17:23:17 (PID:32539, Device:1, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP1_EP1 pid=32539) [PID: 32539] 2026-02-26-17:23:16.595.573 AclNN_Parameter_Error(EZ1001): When groupList is not null, size of groupList(tensor) 32 should be equal to weight dim 0 33 with groupType 0.
(Worker_TP1_EP1 pid=32539)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=32539)         CheckGroupListCommonTensor failed in groupType 0.
(Worker_TP1_EP1 pid=32539)         Invalid groupList.
(Worker_TP1_EP1 pid=32539)         Split m, single x, single weight, single y case failed.
(Worker_TP1_EP1 pid=32539)         Invalid inputs!
(Worker_TP1_EP1 pid=32539) 
(Worker_TP1_EP1 pid=32539) 
(Worker_TP1_EP1 pid=32539) The above exception was the direct cause of the following exception:
(Worker_TP1_EP1 pid=32539) 
(Worker_TP1_EP1 pid=32539) Traceback (most recent call last):
(Worker_TP1_EP1 pid=32539)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP1_EP1 pid=32539)     self.run()
(Worker_TP1_EP1 pid=32539)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 982, in run
(Worker_TP1_EP1 pid=32539)     self._target(*self._args, **self._kwargs)
(Worker_TP1_EP1 pid=32539)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 318, in ffn_worker_loop
(Worker_TP1_EP1 pid=32539)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP1_EP1 pid=32539)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(Worker_TP1_EP1 pid=32539)     return func(*args, **kwargs)
(Worker_TP1_EP1 pid=32539)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=32539)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 173, in execute_model
(Worker_TP1_EP1 pid=32539)     raise ValueError(
(Worker_TP1_EP1 pid=32539) ValueError: Error computing FFN: npu_grouped_matmul:third_party/op-plugin/op_plugin/ops/opapi/GroupedMatmulKernelNpuOpApi.cpp:266 NPU function error: call aclnnGroupedMatmulV5 failed, error code is 161002
(Worker_TP1_EP1 pid=32539) [ERROR] 2026-02-26-17:23:17 (PID:32539, Device:1, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP1_EP1 pid=32539) [PID: 32539] 2026-02-26-17:23:16.595.573 AclNN_Parameter_Error(EZ1001): When groupList is not null, size of groupList(tensor) 32 should be equal to weight dim 0 33 with groupType 0.
(Worker_TP1_EP1 pid=32539)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=32539)         CheckGroupListCommonTensor failed in groupType 0.
(Worker_TP1_EP1 pid=32539)         Invalid groupList.
(Worker_TP1_EP1 pid=32539)         Split m, single x, single weight, single y case failed.
(Worker_TP1_EP1 pid=32539)         Invalid inputs!

启动命令：
ASCEND_RT_VISIBLE_DEVICES=4,5 vllm serve /home/ttg/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --enforce-eager \
    --max-model-len 4096 \
	--additional-config '{"mix_placement": "True", "expert_map_path": "/home/ttg/scripts/expert_map2_mix_dsv2_lite.json"}' \
    --afd-config '{"afd_connector":"camm2nconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=6,7 python -m vllm.entrypoints.afd_ffn_server /home/ttg/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
	--additional-config '{"mix_placement": "True", "expert_map_path": "/home/ttg/scripts/expert_map2_mix_dsv2_lite.json"}' \
    --afd-config '{"afd_connector":"camm2nconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_ffn_eager_cam.log