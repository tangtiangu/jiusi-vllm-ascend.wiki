A侧错误日志：
EngineCore_DP0 pid=20057) INFO 01-27 20:58:14 [default_loader.py:308] Loading weights took 0.49 seconds
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]     self.model_executor = executor_class(vllm_config)
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]     self._init_executor()
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 48, in _init_executor
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]     self.driver_worker.load_model()
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 459, in load_model
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]     self.model_runner.load_model()
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2538, in load_model
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]     self.model = get_model(vllm_config=self.vllm_config)
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]     self.load_weights(model, model_config)
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/default_loader.py", line 318, in load_weights
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68]     raise ValueError(
(EngineCore_DP1 pid=20058) ERROR 01-27 20:58:15 [patch_core.py:68] ValueError: Following weights were not initialized from checkpoint: {'model.layers.0.mlp.gate_up_proj.weight', 'model.layers.0.mlp.down_proj.weight'}
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]     self.model_executor = executor_class(vllm_config)
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]     self._init_executor()
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 48, in _init_executor
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]     self.driver_worker.load_model()
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 459, in load_model
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]     self.model_runner.load_model()
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2538, in load_model
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]     self.model = get_model(vllm_config=self.vllm_config)
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]     self.load_weights(model, model_config)
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/default_loader.py", line 318, in load_weights
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68]     raise ValueError(
(EngineCore_DP0 pid=20057) ERROR 01-27 20:58:15 [patch_core.py:68] ValueError: Following weights were not initialized from checkpoint: {'model.layers.0.mlp.down_proj.weight', 'model.layers.0.mlp.gate_up_proj.weight'}
(EngineCore_DP1 pid=20058) Process EngineCore_DP1:
(EngineCore_DP1 pid=20058) Traceback (most recent call last):
(EngineCore_DP1 pid=20058)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP1 pid=20058)     self.run()
(EngineCore_DP1 pid=20058)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP1 pid=20058)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=20058)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP1 pid=20058)     raise e
(EngineCore_DP1 pid=20058)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=20058)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=20058)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=20058)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=20058)     super().__init__(
(EngineCore_DP1 pid=20058)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=20058)     super().__init__(
(EngineCore_DP1 pid=20058)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP1 pid=20058)     self.model_executor = executor_class(vllm_config)
(EngineCore_DP1 pid=20058)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=20058)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP1 pid=20058)     self._init_executor()
(EngineCore_DP1 pid=20058)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 48, in _init_executor
(EngineCore_DP1 pid=20058)     self.driver_worker.load_model()
(EngineCore_DP1 pid=20058)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 459, in load_model
(EngineCore_DP1 pid=20058)     self.model_runner.load_model()
(EngineCore_DP1 pid=20058)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2538, in load_model
(EngineCore_DP1 pid=20058)     self.model = get_model(vllm_config=self.vllm_config)
(EngineCore_DP1 pid=20058)                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=20058)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(EngineCore_DP1 pid=20058)     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(EngineCore_DP1 pid=20058)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=20058)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(EngineCore_DP1 pid=20058)     self.load_weights(model, model_config)
(EngineCore_DP1 pid=20058)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/default_loader.py", line 318, in load_weights
(EngineCore_DP1 pid=20058)     raise ValueError(
(EngineCore_DP1 pid=20058) ValueError: Following weights were not initialized from checkpoint: {'model.layers.0.mlp.gate_up_proj.weight', 'model.layers.0.mlp.down_proj.weight'}
(EngineCore_DP0 pid=20057) Process EngineCore_DP0:
(EngineCore_DP0 pid=20057) Traceback (most recent call last):
(EngineCore_DP0 pid=20057)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=20057)     self.run()
(EngineCore_DP0 pid=20057)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=20057)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=20057)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP0 pid=20057)     raise e
(EngineCore_DP0 pid=20057)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=20057)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=20057)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=20057)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=20057)     super().__init__(
(EngineCore_DP0 pid=20057)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=20057)     super().__init__(
(EngineCore_DP0 pid=20057)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP0 pid=20057)     self.model_executor = executor_class(vllm_config)
(EngineCore_DP0 pid=20057)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=20057)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP0 pid=20057)     self._init_executor()
(EngineCore_DP0 pid=20057)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 48, in _init_executor
(EngineCore_DP0 pid=20057)     self.driver_worker.load_model()
(EngineCore_DP0 pid=20057)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 459, in load_model
(EngineCore_DP0 pid=20057)     self.model_runner.load_model()
(EngineCore_DP0 pid=20057)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2538, in load_model
(EngineCore_DP0 pid=20057)     self.model = get_model(vllm_config=self.vllm_config)
(EngineCore_DP0 pid=20057)                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=20057)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(EngineCore_DP0 pid=20057)     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(EngineCore_DP0 pid=20057)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=20057)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(EngineCore_DP0 pid=20057)     self.load_weights(model, model_config)
(EngineCore_DP0 pid=20057)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/default_loader.py", line 318, in load_weights
(EngineCore_DP0 pid=20057)     raise ValueError(
(EngineCore_DP0 pid=20057) ValueError: Following weights were not initialized from checkpoint: {'model.layers.0.mlp.down_proj.weight', 'model.layers.0.mlp.gate_up_proj.weight'}

F侧错误日志：
(Worker_TP0_EP0 pid=20626) INFO 01-27 20:58:14 [layer.py:365] Disabling MoE shared_experts cuda stream
(Worker_TP0_EP0 pid=20626) INFO 01-27 20:58:14 [layer.py:494] [EP Rank 0/2] Expert parallelism is enabled. Expert placement strategy: linear. Local/global number of experts: 32/64. Experts local to global index map: 0->0, 1->1, 2->2, 3->3, 4->4, 5->5, 6->6, 7->7, 8->8, 9->9, 10->10, 11->11, 12->12, 13->13, 14->14, 15->15, 16->16, 17->17, 18->18, 19->19, 20->20, 21->21, 22->22, 23->23, 24->24, 25->25, 26->26, 27->27, 28->28, 29->29, 30->30, 31->31.
(Worker_TP0_EP0 pid=20626) INFO 01-27 20:58:14 [unquantized_fused_moe_method.py:89] FlashInfer CUTLASS MoE is available for EP but not enabled, consider setting VLLM_USE_FLASHINFER_MOE_FP16=1 to enable it.
(Worker_TP0_EP0 pid=20626) WARNING 01-27 20:58:14 [warnings.py:110] /usr/local/lib/python3.11/site-packages/torch/utils/_device.py:103: UserWarning: Creating a tensor from a list of numpy.ndarrays is extremely slow. Please consider converting the list to a single numpy.ndarray with numpy.array() before converting to a tensor. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:253.)
(Worker_TP0_EP0 pid=20626) INFO 01-27 20:58:14 [fused_moe.py:203] [EP Rank 0/2] Expert parallelism is enabled. Local/global number of experts: 32/64. Experts local to global index map: 0->0, 1->1, 2->2, 3->3, 4->4, 5->5, 6->6, 7->7, 8->8, 9->9, 10->10, 11->11, 12->12, 13->13, 14->14, 15->15, 16->16, 17->17, 18->18, 19->19, 20->20, 21->21, 22->22, 23->23, 24->24, 25->25, 26->26, 27->27, 28->28, 29->29, 30->30, 31->31.
Loading safetensors checkpoint shards:   0% Completed | 0/4 [00:00<?, ?it/s]
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757] WorkerProc failed to start.
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757] Traceback (most recent call last):
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 728, in worker_main
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]     worker = WorkerProc(*args, **kwargs)
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 565, in __init__
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]     self.worker.load_model()
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 459, in load_model
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]     self.model_runner.load_model()
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2538, in load_model
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]     self.model = get_model(vllm_config=self.vllm_config)
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]     self.load_weights(model, model_config)
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/default_loader.py", line 305, in load_weights
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]     loaded_weights = model.load_weights(self.get_all_weights(model_config, model))
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 2120, in load_weights
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]     param = params_dict[name]
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757]             ~~~~~~~~~~~^^^^^^
(Worker_TP0_EP0 pid=20626) ERROR 01-27 20:58:16 [multiproc_executor.py:757] KeyError: 'model.layers.23.mlp.gate.weight'
Loading safetensors checkpoint shards:   0% Completed | 0/4 [00:00<?, ?it/s]
(Worker_TP0_EP0 pid=20626) 
[2026-01-27 20:58:17] ERROR afd_ffn_server.py:47: Failed to start AFD FFN server: WorkerProc initialization failed due to an exception in a background process. See stack trace for root cause.
[2026-01-27 20:58:17] ERROR afd_ffn_server.py:77: Server error: WorkerProc initialization failed due to an exception in a background process. See stack trace for root cause.
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/home/z30071871/ttg_test/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 91, in <module>
    main(args)
  File "/home/z30071871/ttg_test/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 73, in main
    server.start()
  File "/home/z30071871/ttg_test/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 42, in start
    self.model_executor = executor_class(vllm_config=self.vllm_config)
                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 97, in __init__
    super().__init__(vllm_config)
  File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 101, in __init__
    self._init_executor()
  File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 172, in _init_executor
    self.workers = WorkerProc.wait_for_ready(unready_workers)
                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 666, in wait_for_ready
    raise e from None
Exception: WorkerProc initialization failed due to an exception in a background process. See stack trace for root cause.
[ERROR] 2026-01-27-20:58:17 (PID:20257, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception
/usr/local/lib/python3.11/multiprocessing/resource_tracker.py:254: UserWarning: resource_tracker: There appear to be 1 leaked shared_memory objects to clean up at shutdown
  warnings.warn('resource_tracker: There appear to be %d '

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