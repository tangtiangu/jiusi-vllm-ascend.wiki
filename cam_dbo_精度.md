A侧日志：
(EngineCore_DP1 pid=107946) INFO 01-29 09:32:06 [parallel_state.py:1477] rank 1 in world size 2 is assigned as DP rank 1, PP rank 0, PCP rank 0, TP rank 0, EP rank 1
(EngineCore_DP0 pid=107945) INFO 01-29 09:32:06 [parallel_state.py:1477] rank 0 in world size 2 is assigned as DP rank 0, PP rank 0, PCP rank 0, TP rank 0, EP rank 0
[Gloo] Rank 1 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
(EngineCore_DP0 pid=107945) INFO 01-29 09:32:06 [factory.py:107] Loaded AFD connector plugin: ascend_afd_connector
(EngineCore_DP0 pid=107945) [2026-01-29 09:32:06] INFO NPUP2PAFDConnector.py:84: world_size = 4, world_rank = 0,backend = hccl
[rank0]:[W129 09:32:06.777725640 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W129 09:32:06.777988460 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
(EngineCore_DP1 pid=107946) INFO 01-29 09:32:06 [factory.py:107] Loaded AFD connector plugin: ascend_afd_connector
(EngineCore_DP1 pid=107946) [2026-01-29 09:32:06] INFO NPUP2PAFDConnector.py:84: world_size = 4, world_rank = 1,backend = hccl
[rank1]:[W129 09:32:06.784767410 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W129 09:32:06.784957120 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank1]:[W129 09:32:06.785346880 compiler_depend.ts:1060] Warning: The watchdog timeout 120000ms(which is set by init_process_group) is less than or equal to HCCL execution timeout 1836000ms! The plog may not be recorded. (function ProcessGroupHCCL)
[rank1]:[W129 09:32:06.785801790 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank1]:[W129 09:32:06.094069380 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank1]:[W129 09:32:07.490271860 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W129 09:32:07.865653780 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank1]:[W129 09:32:08.419455590 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[rank0]:[W129 09:32:08.744474940 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[rank0]:[W129 09:32:08.751073190 compiler_depend.ts:1060] Warning: The watchdog timeout 120000ms(which is set by init_process_group) is less than or equal to HCCL execution timeout 1836000ms! The plog may not be recorded. (function ProcessGroupHCCL)
[rank0]:[W129 09:32:08.751527850 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
(EngineCore_DP1 pid=107946) [2026-01-29 09:32:08] INFO NPUP2PAFDConnector.py:148: p2p connector initialized
(EngineCore_DP1 pid=107946) [P2p] world_rank=1, p2p_rank=3, min_size=2, dst_list=[1], cam connector initialized
(EngineCore_DP1 pid=107946) INFO 01-29 09:32:08 [gpu_model_runner.py:564] init afd_connector successfully
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
(EngineCore_DP0 pid=107945) [2026-01-29 09:32:08] INFO NPUP2PAFDConnector.py:148: p2p connector initialized
(EngineCore_DP0 pid=107945) [P2p] world_rank=0, p2p_rank=2, min_size=2, dst_list=[0], cam connector initialized
(EngineCore_DP0 pid=107945) INFO 01-29 09:32:08 [gpu_model_runner.py:564] init afd_connector successfully
(EngineCore_DP1 pid=107946) INFO 01-29 09:32:08 [model_runner_v1.py:2535] Starting to load model /home/t00791201/DeepSeek-V2-Lite...
(EngineCore_DP0 pid=107945) INFO 01-29 09:32:08 [model_runner_v1.py:2535] Starting to load model /home/t00791201/DeepSeek-V2-Lite...
Loading safetensors checkpoint shards:   0% Completed | 0/4 [00:00<?, ?it/s]
Loading safetensors checkpoint shards:  50% Completed | 2/4 [00:00<00:00, 13.71it/s]
(EngineCore_DP1 pid=107946) INFO 01-29 09:32:09 [default_loader.py:308] Loading weights took 0.48 seconds
Loading safetensors checkpoint shards: 100% Completed | 4/4 [00:00<00:00,  7.95it/s]
Loading safetensors checkpoint shards: 100% Completed | 4/4 [00:00<00:00,  8.48it/s]
(EngineCore_DP0 pid=107945) 
(EngineCore_DP0 pid=107945) INFO 01-29 09:32:09 [default_loader.py:308] Loading weights took 0.49 seconds
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]     self.model_executor = executor_class(vllm_config)
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]     self._init_executor()
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 48, in _init_executor
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]     self.driver_worker.load_model()
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 459, in load_model
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]     self.model_runner.load_model()
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2538, in load_model
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]     self.model = get_model(vllm_config=self.vllm_config)
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]     self.load_weights(model, model_config)
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/default_loader.py", line 318, in load_weights
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68]     raise ValueError(
(EngineCore_DP1 pid=107946) ERROR 01-29 09:32:09 [patch_core.py:68] ValueError: Following weights were not initialized from checkpoint: {'model.layers.1.gate.weight', 'model.layers.21.gate.weight', 'model.layers.4.gate.weight', 'model.layers.2.gate.weight', 'model.layers.12.gate.weight', 'model.layers.14.gate.weight', 'model.layers.19.gate.weight', 'model.layers.13.gate.weight', 'model.layers.5.gate.weight', 'model.layers.17.gate.weight', 'model.layers.18.gate.weight', 'model.layers.16.gate.weight', 'model.layers.20.gate.weight', 'model.layers.10.gate.weight', 'model.layers.11.gate.weight', 'model.layers.26.gate.weight', 'model.layers.6.gate.weight', 'model.layers.9.gate.weight', 'model.layers.7.gate.weight', 'model.layers.8.gate.weight', 'model.layers.22.gate.weight', 'model.layers.15.gate.weight', 'model.layers.24.gate.weight', 'model.layers.3.gate.weight', 'model.layers.25.gate.weight', 'model.layers.23.gate.weight'}
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]     self.model_executor = executor_class(vllm_config)
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]     self._init_executor()
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 48, in _init_executor
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]     self.driver_worker.load_model()
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 459, in load_model
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]     self.model_runner.load_model()
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2538, in load_model
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]     self.model = get_model(vllm_config=self.vllm_config)
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]     self.load_weights(model, model_config)
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/default_loader.py", line 318, in load_weights
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68]     raise ValueError(
(EngineCore_DP0 pid=107945) ERROR 01-29 09:32:09 [patch_core.py:68] ValueError: Following weights were not initialized from checkpoint: {'model.layers.11.gate.weight', 'model.layers.7.gate.weight', 'model.layers.20.gate.weight', 'model.layers.9.gate.weight', 'model.layers.25.gate.weight', 'model.layers.8.gate.weight', 'model.layers.17.gate.weight', 'model.layers.15.gate.weight', 'model.layers.19.gate.weight', 'model.layers.6.gate.weight', 'model.layers.1.gate.weight', 'model.layers.21.gate.weight', 'model.layers.2.gate.weight', 'model.layers.13.gate.weight', 'model.layers.5.gate.weight', 'model.layers.24.gate.weight', 'model.layers.14.gate.weight', 'model.layers.26.gate.weight', 'model.layers.3.gate.weight', 'model.layers.16.gate.weight', 'model.layers.22.gate.weight', 'model.layers.18.gate.weight', 'model.layers.23.gate.weight', 'model.layers.4.gate.weight', 'model.layers.12.gate.weight', 'model.layers.10.gate.weight'}
(EngineCore_DP1 pid=107946) Process EngineCore_DP1:
(EngineCore_DP1 pid=107946) Traceback (most recent call last):
(EngineCore_DP1 pid=107946)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP1 pid=107946)     self.run()
(EngineCore_DP1 pid=107946)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP1 pid=107946)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=107946)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP1 pid=107946)     raise e
(EngineCore_DP1 pid=107946)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=107946)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=107946)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=107946)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=107946)     super().__init__(
(EngineCore_DP1 pid=107946)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=107946)     super().__init__(
(EngineCore_DP1 pid=107946)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP1 pid=107946)     self.model_executor = executor_class(vllm_config)
(EngineCore_DP1 pid=107946)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=107946)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP1 pid=107946)     self._init_executor()
(EngineCore_DP1 pid=107946)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 48, in _init_executor
(EngineCore_DP1 pid=107946)     self.driver_worker.load_model()
(EngineCore_DP1 pid=107946)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 459, in load_model
(EngineCore_DP1 pid=107946)     self.model_runner.load_model()
(EngineCore_DP1 pid=107946)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2538, in load_model
(EngineCore_DP1 pid=107946)     self.model = get_model(vllm_config=self.vllm_config)
(EngineCore_DP1 pid=107946)                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=107946)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(EngineCore_DP1 pid=107946)     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(EngineCore_DP1 pid=107946)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=107946)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(EngineCore_DP1 pid=107946)     self.load_weights(model, model_config)
(EngineCore_DP1 pid=107946)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/default_loader.py", line 318, in load_weights
(EngineCore_DP1 pid=107946)     raise ValueError(
(EngineCore_DP1 pid=107946) ValueError: Following weights were not initialized from checkpoint: {'model.layers.1.gate.weight', 'model.layers.21.gate.weight', 'model.layers.4.gate.weight', 'model.layers.2.gate.weight', 'model.layers.12.gate.weight', 'model.layers.14.gate.weight', 'model.layers.19.gate.weight', 'model.layers.13.gate.weight', 'model.layers.5.gate.weight', 'model.layers.17.gate.weight', 'model.layers.18.gate.weight', 'model.layers.16.gate.weight', 'model.layers.20.gate.weight', 'model.layers.10.gate.weight', 'model.layers.11.gate.weight', 'model.layers.26.gate.weight', 'model.layers.6.gate.weight', 'model.layers.9.gate.weight', 'model.layers.7.gate.weight', 'model.layers.8.gate.weight', 'model.layers.22.gate.weight', 'model.layers.15.gate.weight', 'model.layers.24.gate.weight', 'model.layers.3.gate.weight', 'model.layers.25.gate.weight', 'model.layers.23.gate.weight'}
(EngineCore_DP0 pid=107945) Process EngineCore_DP0:
(EngineCore_DP0 pid=107945) Traceback (most recent call last):
(EngineCore_DP0 pid=107945)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=107945)     self.run()
(EngineCore_DP0 pid=107945)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=107945)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=107945)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP0 pid=107945)     raise e
(EngineCore_DP0 pid=107945)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=107945)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=107945)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=107945)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=107945)     super().__init__(
(EngineCore_DP0 pid=107945)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=107945)     super().__init__(
(EngineCore_DP0 pid=107945)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP0 pid=107945)     self.model_executor = executor_class(vllm_config)
(EngineCore_DP0 pid=107945)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=107945)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP0 pid=107945)     self._init_executor()
(EngineCore_DP0 pid=107945)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 48, in _init_executor
(EngineCore_DP0 pid=107945)     self.driver_worker.load_model()
(EngineCore_DP0 pid=107945)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 459, in load_model
(EngineCore_DP0 pid=107945)     self.model_runner.load_model()
(EngineCore_DP0 pid=107945)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2538, in load_model
(EngineCore_DP0 pid=107945)     self.model = get_model(vllm_config=self.vllm_config)
(EngineCore_DP0 pid=107945)                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=107945)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(EngineCore_DP0 pid=107945)     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(EngineCore_DP0 pid=107945)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=107945)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(EngineCore_DP0 pid=107945)     self.load_weights(model, model_config)
(EngineCore_DP0 pid=107945)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/model_loader/default_loader.py", line 318, in load_weights
(EngineCore_DP0 pid=107945)     raise ValueError(
(EngineCore_DP0 pid=107945) ValueError: Following weights were not initialized from checkpoint: {'model.layers.11.gate.weight', 'model.layers.7.gate.weight', 'model.layers.20.gate.weight', 'model.layers.9.gate.weight', 'model.layers.25.gate.weight', 'model.layers.8.gate.weight', 'model.layers.17.gate.weight', 'model.layers.15.gate.weight', 'model.layers.19.gate.weight', 'model.layers.6.gate.weight', 'model.layers.1.gate.weight', 'model.layers.21.gate.weight', 'model.layers.2.gate.weight', 'model.layers.13.gate.weight', 'model.layers.5.gate.weight', 'model.layers.24.gate.weight', 'model.layers.14.gate.weight', 'model.layers.26.gate.weight', 'model.layers.3.gate.weight', 'model.layers.16.gate.weight', 'model.layers.22.gate.weight', 'model.layers.18.gate.weight', 'model.layers.23.gate.weight', 'model.layers.4.gate.weight', 'model.layers.12.gate.weight', 'model.layers.10.gate.weight'}


拉起脚本：
ASCEND_RT_VISIBLE_DEVICES=0,1 vllm serve /home/t00791201/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --enforce-eager \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"npup2pconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "False", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=2,3 python -m vllm.entrypoints.afd_ffn_server /home/t00791201/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
    --afd-config '{"afd_connector":"npup2pconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "False", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_ffn_eager_cam.log
