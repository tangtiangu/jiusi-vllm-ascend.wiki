[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
(EngineCore_DP0 pid=14503) [2026-01-27 19:34:52] INFO NPUP2PAFDConnector.py:103: p2p connector initialized
(EngineCore_DP0 pid=14503) INFO 01-27 19:34:52 [gpu_model_runner.py:564] init afd_connector successfully
(EngineCore_DP0 pid=14503) INFO 01-27 19:34:52 [model_runner_v1.py:2535] Starting to load model /home/t00791201/DeepSeek-V2-Lite...
(EngineCore_DP1 pid=14504) INFO 01-27 19:34:52 [default_loader.py:308] Loading weights took 0.47 seconds
Loading safetensors checkpoint shards:   0% Completed | 0/4 [00:00<?, ?it/s]
Loading safetensors checkpoint shards:  50% Completed | 2/4 [00:00<00:00, 13.76it/s]
Loading safetensors checkpoint shards: 100% Completed | 4/4 [00:00<00:00,  8.05it/s]
Loading safetensors checkpoint shards: 100% Completed | 4/4 [00:00<00:00,  8.58it/s]
(EngineCore_DP0 pid=14503) 
(EngineCore_DP0 pid=14503) INFO 01-27 19:34:53 [default_loader.py:308] Loading weights took 0.49 seconds
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]     self.model_executor = executor_class(vllm_config)
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]     self._init_executor()
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 48, in _init_executor
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]     self.driver_worker.load_model()
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 459, in load_model
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]     self.model_runner.load_model()
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2538, in load_model
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]     self.model = get_model(vllm_config=self.vllm_config)
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]     self.load_weights(model, model_config)
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/default_loader.py", line 318, in load_weights
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68]     raise ValueError(
(EngineCore_DP1 pid=14504) ERROR 01-27 19:34:53 [patch_core.py:68] ValueError: Following weights were not initialized from checkpoint: {'model.layers.25.gate.weight', 'model.layers.15.gate.weight', 'model.layers.4.gate.weight', 'model.layers.7.gate.weight', 'model.layers.26.gate.weight', 'model.layers.17.gate.weight', 'model.layers.14.gate.weight', 'model.layers.9.gate.weight', 'model.layers.24.gate.weight', 'model.layers.0.mlp.gate_up_proj.weight', 'model.layers.6.gate.weight', 'model.layers.21.gate.weight', 'model.layers.11.gate.weight', 'model.layers.19.gate.weight', 'model.layers.10.gate.weight', 'model.layers.2.gate.weight', 'model.layers.13.gate.weight', 'model.layers.5.gate.weight', 'model.layers.8.gate.weight', 'model.layers.22.gate.weight', 'model.layers.18.gate.weight', 'model.layers.0.mlp.down_proj.weight', 'model.layers.20.gate.weight', 'model.layers.23.gate.weight', 'model.layers.3.gate.weight', 'model.layers.1.gate.weight', 'model.layers.12.gate.weight', 'model.layers.16.gate.weight'}
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]     self.model_executor = executor_class(vllm_config)
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]     self._init_executor()
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 48, in _init_executor
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]     self.driver_worker.load_model()
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 459, in load_model
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]     self.model_runner.load_model()
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2538, in load_model
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]     self.model = get_model(vllm_config=self.vllm_config)
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]     self.load_weights(model, model_config)
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/default_loader.py", line 318, in load_weights
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68]     raise ValueError(
(EngineCore_DP0 pid=14503) ERROR 01-27 19:34:53 [patch_core.py:68] ValueError: Following weights were not initialized from checkpoint: {'model.layers.18.gate.weight', 'model.layers.23.gate.weight', 'model.layers.15.gate.weight', 'model.layers.5.gate.weight', 'model.layers.17.gate.weight', 'model.layers.13.gate.weight', 'model.layers.9.gate.weight', 'model.layers.2.gate.weight', 'model.layers.21.gate.weight', 'model.layers.19.gate.weight', 'model.layers.20.gate.weight', 'model.layers.10.gate.weight', 'model.layers.11.gate.weight', 'model.layers.26.gate.weight', 'model.layers.8.gate.weight', 'model.layers.7.gate.weight', 'model.layers.14.gate.weight', 'model.layers.25.gate.weight', 'model.layers.4.gate.weight', 'model.layers.3.gate.weight', 'model.layers.12.gate.weight', 'model.layers.1.gate.weight', 'model.layers.0.mlp.gate_up_proj.weight', 'model.layers.24.gate.weight', 'model.layers.22.gate.weight', 'model.layers.6.gate.weight', 'model.layers.16.gate.weight', 'model.layers.0.mlp.down_proj.weight'}
(EngineCore_DP1 pid=14504) Process EngineCore_DP1:
(EngineCore_DP1 pid=14504) Traceback (most recent call last):
(EngineCore_DP1 pid=14504)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP1 pid=14504)     self.run()
(EngineCore_DP1 pid=14504)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP1 pid=14504)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=14504)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP1 pid=14504)     raise e
(EngineCore_DP1 pid=14504)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=14504)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=14504)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=14504)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=14504)     super().__init__(
(EngineCore_DP1 pid=14504)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=14504)     super().__init__(
(EngineCore_DP1 pid=14504)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP1 pid=14504)     self.model_executor = executor_class(vllm_config)
(EngineCore_DP1 pid=14504)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=14504)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP1 pid=14504)     self._init_executor()
(EngineCore_DP1 pid=14504)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 48, in _init_executor
(EngineCore_DP1 pid=14504)     self.driver_worker.load_model()
(EngineCore_DP1 pid=14504)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 459, in load_model
(EngineCore_DP1 pid=14504)     self.model_runner.load_model()
(EngineCore_DP1 pid=14504)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2538, in load_model
(EngineCore_DP1 pid=14504)     self.model = get_model(vllm_config=self.vllm_config)
(EngineCore_DP1 pid=14504)                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=14504)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(EngineCore_DP1 pid=14504)     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(EngineCore_DP1 pid=14504)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=14504)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(EngineCore_DP1 pid=14504)     self.load_weights(model, model_config)
(EngineCore_DP1 pid=14504)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/default_loader.py", line 318, in load_weights
(EngineCore_DP1 pid=14504)     raise ValueError(
(EngineCore_DP1 pid=14504) ValueError: Following weights were not initialized from checkpoint: {'model.layers.25.gate.weight', 'model.layers.15.gate.weight', 'model.layers.4.gate.weight', 'model.layers.7.gate.weight', 'model.layers.26.gate.weight', 'model.layers.17.gate.weight', 'model.layers.14.gate.weight', 'model.layers.9.gate.weight', 'model.layers.24.gate.weight', 'model.layers.0.mlp.gate_up_proj.weight', 'model.layers.6.gate.weight', 'model.layers.21.gate.weight', 'model.layers.11.gate.weight', 'model.layers.19.gate.weight', 'model.layers.10.gate.weight', 'model.layers.2.gate.weight', 'model.layers.13.gate.weight', 'model.layers.5.gate.weight', 'model.layers.8.gate.weight', 'model.layers.22.gate.weight', 'model.layers.18.gate.weight', 'model.layers.0.mlp.down_proj.weight', 'model.layers.20.gate.weight', 'model.layers.23.gate.weight', 'model.layers.3.gate.weight', 'model.layers.1.gate.weight', 'model.layers.12.gate.weight', 'model.layers.16.gate.weight'}

启动命令：
ASCEND_RT_VISIBLE_DEVICES=0,1 vllm serve /home/t00791201/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --enforce-eager \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"npup2pconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=2,3 python -m vllm.entrypoints.afd_ffn_server /home/t00791201/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
    --afd-config '{"afd_connector":"npup2pconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_ffn_eager_cam.log