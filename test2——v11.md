(EngineCore_DP3 pid=22129)   return func(*args, **kwargs)
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     self.model_executor = executor_class(vllm_config)
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     self._init_executor()
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 48, in _init_executor
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     self.driver_worker.load_model()
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 453, in load_model
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     self.model_runner.load_model()
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2680, in load_model
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     self.model = get_model(vllm_config=self.vllm_config)
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/model_loader/base_loader.py", line 49, in load_model
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     model = initialize_model(
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]             ^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/model_loader/utils.py", line 48, in initialize_model
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     return model_class(vllm_config=vllm_config, prefix=prefix)
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1858, in __init__
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     self.model = self.model_cls(
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]                  ^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 291, in __init__
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     old_init(self, **kwargs)
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1583, in __init__
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     self.start_layer, self.end_layer, self.layers = make_layers(
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]                                                     ^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/utils.py", line 605, in make_layers
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     + [
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]       ^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/utils.py", line 606, in <listcomp>
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     maybe_offload_to_cpu(layer_fn(prefix=f"{prefix}.{idx}"))
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1585, in <lambda>
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     lambda prefix: DeepseekV2DecoderLayer(
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]                    ^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1257, in __init__
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     self.mlp = DeepseekV2MoE(
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]                ^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseekv3.py", line 111, in __init__
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     self.experts = SharedFusedMoE(
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]                    ^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 470, in __init__
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     AscendFusedMoE.__init__(self, **kwargs)
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 217, in __init__
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     self.global_expert_map, self._expert_map, self.log2phy, self.global_redundant_expert_num = init_eplb_config(
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]                                                                                                ^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/eplb/core/eplb_utils.py", line 82, in init_eplb_config
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     global_placement = generate_global_placement(n_experts, ep_size,
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/eplb/core/eplb_utils.py", line 56, in generate_global_placement
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     return torch.tensor(groups, dtype=torch.int32)
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_device.py", line 103, in __torch_function__
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ERROR 03-20 10:10:19 [patch_core.py:68] ValueError: expected sequence of length 11 at dim 1 (got 10)
(EngineCore_DP0 pid=22126) Process EngineCore_DP0:
(EngineCore_DP0 pid=22126) Traceback (most recent call last):
(EngineCore_DP0 pid=22126)   File "/usr/local/python3.11.14/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=22126)     self.run()
(EngineCore_DP0 pid=22126)   File "/usr/local/python3.11.14/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=22126)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP0 pid=22126)     raise e
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=22126)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=22126)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=22126)     super().__init__(
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=22126)     super().__init__(
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP0 pid=22126)     self.model_executor = executor_class(vllm_config)
(EngineCore_DP0 pid=22126)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP0 pid=22126)     self._init_executor()
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 48, in _init_executor
(EngineCore_DP0 pid=22126)     self.driver_worker.load_model()
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 453, in load_model
(EngineCore_DP0 pid=22126)     self.model_runner.load_model()
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2680, in load_model
(EngineCore_DP0 pid=22126)     self.model = get_model(vllm_config=self.vllm_config)
(EngineCore_DP0 pid=22126)                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(EngineCore_DP0 pid=22126)     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(EngineCore_DP0 pid=22126)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/model_loader/base_loader.py", line 49, in load_model
(EngineCore_DP0 pid=22126)     model = initialize_model(
(EngineCore_DP0 pid=22126)             ^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/model_loader/utils.py", line 48, in initialize_model
(EngineCore_DP0 pid=22126)     return model_class(vllm_config=vllm_config, prefix=prefix)
(EngineCore_DP0 pid=22126)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1858, in __init__
(EngineCore_DP0 pid=22126)     self.model = self.model_cls(
(EngineCore_DP0 pid=22126)                  ^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 291, in __init__
(EngineCore_DP0 pid=22126)     old_init(self, **kwargs)
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1583, in __init__
(EngineCore_DP0 pid=22126)     self.start_layer, self.end_layer, self.layers = make_layers(
(EngineCore_DP0 pid=22126)                                                     ^^^^^^^^^^^^
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/utils.py", line 605, in make_layers
(EngineCore_DP0 pid=22126)     + [
(EngineCore_DP0 pid=22126)       ^
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/utils.py", line 606, in <listcomp>
(EngineCore_DP0 pid=22126)     maybe_offload_to_cpu(layer_fn(prefix=f"{prefix}.{idx}"))
(EngineCore_DP0 pid=22126)                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1585, in <lambda>
(EngineCore_DP0 pid=22126)     lambda prefix: DeepseekV2DecoderLayer(
(EngineCore_DP0 pid=22126)                    ^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1257, in __init__
(EngineCore_DP0 pid=22126)     self.mlp = DeepseekV2MoE(
(EngineCore_DP0 pid=22126)                ^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseekv3.py", line 111, in __init__
(EngineCore_DP0 pid=22126)     self.experts = SharedFusedMoE(
(EngineCore_DP0 pid=22126)                    ^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 470, in __init__
(EngineCore_DP0 pid=22126)     AscendFusedMoE.__init__(self, **kwargs)
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 217, in __init__
(EngineCore_DP0 pid=22126)     self.global_expert_map, self._expert_map, self.log2phy, self.global_redundant_expert_num = init_eplb_config(
(EngineCore_DP0 pid=22126)                                                                                                ^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/eplb/core/eplb_utils.py", line 82, in init_eplb_config
(EngineCore_DP0 pid=22126)     global_placement = generate_global_placement(n_experts, ep_size,
(EngineCore_DP0 pid=22126)                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/eplb/core/eplb_utils.py", line 56, in generate_global_placement
(EngineCore_DP0 pid=22126)     return torch.tensor(groups, dtype=torch.int32)
(EngineCore_DP0 pid=22126)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_device.py", line 103, in __torch_function__
(EngineCore_DP0 pid=22126)     return func(*args, **kwargs)
(EngineCore_DP0 pid=22126)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=22126) ValueError: expected sequence of length 11 at dim 1 (got 10)

启动脚本：
ASCEND_RT_VISIBLE_DEVICES=0,1,2,3,4,5 vllm serve /home/weight/DSV2LiteWeight \
	--data-parallel-size 6 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --max-model-len 4096 \
	--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
    --afd-config '{"afd_connector":"camp2pconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"6A6F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29555"}' |& tee /home/ttg_p2p/log/attn_p2p_test.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=6,7,8,9,10,11 vllm serve /home/weight/DSV2LiteWeight \
	--data-parallel-size 6 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
	--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
    --afd-config '{"afd_connector":"camp2pconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"6A6F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29555"}' |& tee /home/ttg_p2p/log/ffn_p2p_test.log