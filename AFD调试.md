^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]     model = initialize_model(^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]             ^^^^^^^^^^^^^^^^^^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/model_loader/utils.py", line 48, in initialize_model^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]     return model_class(vllm_config=vllm_config, prefix=prefix)^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1898, in __init__^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]     self.model = self.model_cls(^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]                  ^^^^^^^^^^^^^^^^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 291, in __init__^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]     old_init(self, **kwargs)^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1634, in __init__^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]     self.start_layer, self.end_layer, self.layers = make_layers(^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]                                                     ^^^^^^^^^^^^^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/utils.py", line 605, in make_layers^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]     + [^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]       ^^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/utils.py", line 606, in <listcomp>^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]     maybe_offload_to_cpu(layer_fn(prefix=f"{prefix}.{idx}"))^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1636, in <lambda>^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]     lambda prefix: DeepseekV2DecoderLayer(^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]                    ^^^^^^^^^^^^^^^^^^^^^^^^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1262, in __init__^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]     self.mlp = DeepseekV2MoE(^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]                ^^^^^^^^^^^^^^^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseekv3.py", line 111, in __init__^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]     self.experts = SharedFusedMoE(^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]                    ^^^^^^^^^^^^^^^^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 564, in __init__^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]     AscendFusedMoE.__init__(self, **kwargs)^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 238, in __init__^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]     self.global_expert_map, self._expert_map, self.log2phy, self.global_redundant_expert_num = init_eplb_config(^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]                                                                                                ^^^^^^^^^^^^^^^^^^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/eplb/core/eplb_utils.py", line 82, in init_eplb_config^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]     global_placement = generate_global_placement(n_experts, ep_size,^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/eplb/core/eplb_utils.py", line 56, in generate_global_placement^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]     return torch.tensor(groups, dtype=torch.int32)^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_device.py", line 103, in __torch_function__^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]     return func(*args, **kwargs)^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^M
^[[0;36m(EngineCore_DP7 pid=165630)^[[0;0m ERROR 03-31 16:06:37 [patch_core.py:68] ValueError: expected sequence of length 9 at dim 1 (got 8)