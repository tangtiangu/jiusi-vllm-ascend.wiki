(EngineCore_DP0 pid=1133) AttributeError: 'DeepseekV2ForCausalLM' object has no attribute 'num_redundant_experts'
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]     self.model_executor = executor_class(vllm_config)
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]     self._init_executor()
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 48, in _init_executor
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]     self.driver_worker.load_model()
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 459, in load_model
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]     self.model_runner.load_model()
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2636, in load_model
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]     self.model = get_model(vllm_config=self.vllm_config)
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]     self.load_weights(model, model_config)
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/model_loader/default_loader.py", line 305, in load_weights
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]     loaded_weights = model.load_weights(self.get_all_weights(model_config, model))
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseekv3.py", line 183, in load_weights
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]     num_redundant_experts=self.num_redundant_experts,
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1962, in __getattr__
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68]     raise AttributeError(
(EngineCore_DP1 pid=1134) ERROR 02-26 10:10:30 [patch_core.py:68] AttributeError: 'DeepseekV2ForCausalLM' object has no attribute 'num_redundant_experts'
(EngineCore_DP1 pid=1134) Process EngineCore_DP1:
(EngineCore_DP1 pid=1134) Traceback (most recent call last):
(EngineCore_DP1 pid=1134)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP1 pid=1134)     self.run()
(EngineCore_DP1 pid=1134)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP1 pid=1134)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=1134)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP1 pid=1134)     raise e
(EngineCore_DP1 pid=1134)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=1134)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=1134)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=1134)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=1134)     super().__init__(
(EngineCore_DP1 pid=1134)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=1134)     super().__init__(
(EngineCore_DP1 pid=1134)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP1 pid=1134)     self.model_executor = executor_class(vllm_config)
(EngineCore_DP1 pid=1134)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=1134)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP1 pid=1134)     self._init_executor()
(EngineCore_DP1 pid=1134)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 48, in _init_executor
(EngineCore_DP1 pid=1134)     self.driver_worker.load_model()
(EngineCore_DP1 pid=1134)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 459, in load_model
(EngineCore_DP1 pid=1134)     self.model_runner.load_model()
(EngineCore_DP1 pid=1134)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2636, in load_model
(EngineCore_DP1 pid=1134)     self.model = get_model(vllm_config=self.vllm_config)
(EngineCore_DP1 pid=1134)                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=1134)   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(EngineCore_DP1 pid=1134)     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(EngineCore_DP1 pid=1134)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=1134)   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(EngineCore_DP1 pid=1134)     self.load_weights(model, model_config)
(EngineCore_DP1 pid=1134)   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/model_loader/default_loader.py", line 305, in load_weights
(EngineCore_DP1 pid=1134)     loaded_weights = model.load_weights(self.get_all_weights(model_config, model))
(EngineCore_DP1 pid=1134)                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=1134)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseekv3.py", line 183, in load_weights
(EngineCore_DP1 pid=1134)     num_redundant_experts=self.num_redundant_experts,
(EngineCore_DP1 pid=1134)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=1134)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1962, in __getattr__
(EngineCore_DP1 pid=1134)     raise AttributeError(
(EngineCore_DP1 pid=1134) AttributeError: 'DeepseekV2ForCausalLM' object has no attribute 'num_redundant_experts'

启动命令：
ASCEND_RT_VISIBLE_DEVICES=12,13 vllm serve /home/ttg/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --enforce-eager \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"camm2nconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=14,15 python -m vllm.entrypoints.afd_ffn_server /home/ttg/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
    --afd-config '{"afd_connector":"camm2nconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_ffn_eager_cam.log
