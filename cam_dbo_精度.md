[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 1 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
(EngineCore_DP0 pid=11514) INFO 01-27 17:48:40 [parallel_state.py:1477] rank 0 in world size 2 is assigned as DP rank 0, PP rank 0, PCP rank 0, TP rank 0, EP rank 0
(EngineCore_DP1 pid=11515) INFO 01-27 17:48:40 [parallel_state.py:1477] rank 1 in world size 2 is assigned as DP rank 1, PP rank 0, PCP rank 0, TP rank 0, EP rank 1
[Gloo] Rank 1 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
(EngineCore_DP1 pid=11515) INFO 01-27 17:48:40 [factory.py:107] Loaded AFD connector plugin: ascend_afd_connector
(EngineCore_DP0 pid=11514) INFO 01-27 17:48:40 [factory.py:107] Loaded AFD connector plugin: ascend_afd_connector
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3296, in _torch_cuda_wrapper
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     yield
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 205, in __init__
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     super().__init__(vllm_config, device)
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 559, in __init__
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     self.afd_connector = AFDConnectorFactory.create_connector(
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/distributed/afd_transfer/afd_connector/factory.py", line 61, in create_connector
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     connector_cls = cls._registry[connector_name]()
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/distributed/afd_transfer/afd_connector/factory.py", line 31, in loader
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     module = importlib.import_module(module_path)
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/usr/local/lib/python3.11/importlib/__init__.py", line 126, in import_module
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     return _bootstrap._gcd_import(name[level:], package, level)
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "<frozen importlib._bootstrap>", line 1204, in _gcd_import
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "<frozen importlib._bootstrap>", line 1176, in _find_and_load
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "<frozen importlib._bootstrap>", line 1140, in _find_and_load_unlocked
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68] ModuleNotFoundError: No module named 'vllm_ascend.distributed.NPUP2PAFDConnector'
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68] 
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68] During handling of the above exception, another exception occurred:
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68] 
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     self.model_executor = executor_class(vllm_config)
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     self._init_executor()
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 47, in _init_executor
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     self.driver_worker.init_device()
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/worker/worker_base.py", line 326, in init_device
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     self.worker.init_device()  # type: ignore
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 267, in init_device
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     self.model_runner = NPUModelRunner(self.vllm_config, self.device)
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 204, in __init__
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     with _torch_cuda_wrapper():
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/usr/local/lib/python3.11/contextlib.py", line 158, in __exit__
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     self.gen.throw(typ, value, traceback)
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3305, in _torch_cuda_wrapper
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68]     raise RuntimeError(f"NPUModelRunner init failed, error is {e}")
(EngineCore_DP0 pid=11514) ERROR 01-27 17:48:40 [patch_core.py:68] RuntimeError: NPUModelRunner init failed, error is No module named 'vllm_ascend.distributed.NPUP2PAFDConnector'
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3296, in _torch_cuda_wrapper
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     yield
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 205, in __init__
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     super().__init__(vllm_config, device)
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 559, in __init__
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     self.afd_connector = AFDConnectorFactory.create_connector(
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/distributed/afd_transfer/afd_connector/factory.py", line 61, in create_connector
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     connector_cls = cls._registry[connector_name]()
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/distributed/afd_transfer/afd_connector/factory.py", line 31, in loader
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     module = importlib.import_module(module_path)
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/usr/local/lib/python3.11/importlib/__init__.py", line 126, in import_module
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     return _bootstrap._gcd_import(name[level:], package, level)
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "<frozen importlib._bootstrap>", line 1204, in _gcd_import
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "<frozen importlib._bootstrap>", line 1176, in _find_and_load
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "<frozen importlib._bootstrap>", line 1140, in _find_and_load_unlocked
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68] ModuleNotFoundError: No module named 'vllm_ascend.distributed.NPUP2PAFDConnector'
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68] 
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68] During handling of the above exception, another exception occurred:
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68] 
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     self.model_executor = executor_class(vllm_config)
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     self._init_executor()
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 47, in _init_executor
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     self.driver_worker.init_device()
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/worker/worker_base.py", line 326, in init_device
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     self.worker.init_device()  # type: ignore
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 267, in init_device
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     self.model_runner = NPUModelRunner(self.vllm_config, self.device)
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 204, in __init__
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     with _torch_cuda_wrapper():
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/usr/local/lib/python3.11/contextlib.py", line 158, in __exit__
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     self.gen.throw(typ, value, traceback)
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3305, in _torch_cuda_wrapper
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68]     raise RuntimeError(f"NPUModelRunner init failed, error is {e}")
(EngineCore_DP1 pid=11515) ERROR 01-27 17:48:40 [patch_core.py:68] RuntimeError: NPUModelRunner init failed, error is No module named 'vllm_ascend.distributed.NPUP2PAFDConnector'
(EngineCore_DP0 pid=11514) Process EngineCore_DP0:
(EngineCore_DP0 pid=11514) Traceback (most recent call last):
(EngineCore_DP0 pid=11514)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3296, in _torch_cuda_wrapper
(EngineCore_DP0 pid=11514)     yield
(EngineCore_DP0 pid=11514)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 205, in __init__
(EngineCore_DP0 pid=11514)     super().__init__(vllm_config, device)
(EngineCore_DP0 pid=11514)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 559, in __init__
(EngineCore_DP0 pid=11514)     self.afd_connector = AFDConnectorFactory.create_connector(
(EngineCore_DP0 pid=11514)                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=11514)   File "/home/z30071871/ttg_test/sources/vllm/vllm/distributed/afd_transfer/afd_connector/factory.py", line 61, in create_connector
(EngineCore_DP0 pid=11514)     connector_cls = cls._registry[connector_name]()
(EngineCore_DP0 pid=11514)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=11514)   File "/home/z30071871/ttg_test/sources/vllm/vllm/distributed/afd_transfer/afd_connector/factory.py", line 31, in loader
(EngineCore_DP0 pid=11514)     module = importlib.import_module(module_path)
(EngineCore_DP0 pid=11514)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=11514)   File "/usr/local/lib/python3.11/importlib/__init__.py", line 126, in import_module
(EngineCore_DP0 pid=11514)     return _bootstrap._gcd_import(name[level:], package, level)
(EngineCore_DP0 pid=11514)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=11514)   File "<frozen importlib._bootstrap>", line 1204, in _gcd_import
(EngineCore_DP0 pid=11514)   File "<frozen importlib._bootstrap>", line 1176, in _find_and_load
(EngineCore_DP0 pid=11514)   File "<frozen importlib._bootstrap>", line 1140, in _find_and_load_unlocked
(EngineCore_DP0 pid=11514) ModuleNotFoundError: No module named 'vllm_ascend.distributed.NPUP2PAFDConnector'
(EngineCore_DP0 pid=11514) 
(EngineCore_DP0 pid=11514) During handling of the above exception, another exception occurred:
(EngineCore_DP0 pid=11514) 
(EngineCore_DP0 pid=11514) Traceback (most recent call last):
(EngineCore_DP0 pid=11514)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=11514)     self.run()
(EngineCore_DP0 pid=11514)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=11514)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=11514)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP0 pid=11514)     raise e
(EngineCore_DP0 pid=11514)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=11514)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=11514)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=11514)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=11514)     super().__init__(
(EngineCore_DP0 pid=11514)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=11514)     super().__init__(
(EngineCore_DP0 pid=11514)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/engine/core.py", line 102, in __init__
(EngineCore_DP0 pid=11514)     self.model_executor = executor_class(vllm_config)
(EngineCore_DP0 pid=11514)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=11514)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/abstract.py", line 101, in __init__
(EngineCore_DP0 pid=11514)     self._init_executor()
(EngineCore_DP0 pid=11514)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 47, in _init_executor
(EngineCore_DP0 pid=11514)     self.driver_worker.init_device()
(EngineCore_DP0 pid=11514)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/worker/worker_base.py", line 326, in init_device
(EngineCore_DP0 pid=11514)     self.worker.init_device()  # type: ignore
(EngineCore_DP0 pid=11514)     ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=11514)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 267, in init_device
(EngineCore_DP0 pid=11514)     self.model_runner = NPUModelRunner(self.vllm_config, self.device)
(EngineCore_DP0 pid=11514)                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=11514)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 204, in __init__
(EngineCore_DP0 pid=11514)     with _torch_cuda_wrapper():
(EngineCore_DP0 pid=11514)   File "/usr/local/lib/python3.11/contextlib.py", line 158, in __exit__
(EngineCore_DP0 pid=11514)     self.gen.throw(typ, value, traceback)
(EngineCore_DP0 pid=11514)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3305, in _torch_cuda_wrapper
(EngineCore_DP0 pid=11514)     raise RuntimeError(f"NPUModelRunner init failed, error is {e}")
(EngineCore_DP0 pid=11514) RuntimeError: NPUModelRunner init failed, error is No module named 'vllm_ascend.distributed.NPUP2PAFDConnector'
(EngineCore_DP1 pid=11515) Process EngineCore_DP1:
(EngineCore_DP1 pid=11515) Traceback (most recent call last):
(EngineCore_DP1 pid=11515)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3296, in _torch_cuda_wrapper
(EngineCore_DP1 pid=11515)     yield
(EngineCore_DP1 pid=11515)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 205, in __init__
(EngineCore_DP1 pid=11515)     super().__init__(vllm_config, device)
(EngineCore_DP1 pid=11515)   File "/home/z30071871/ttg_test/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 559, in __init__
(EngineCore_DP1 pid=11515)     self.afd_connector = AFDConnectorFactory.create_connector(
(EngineCore_DP1 pid=11515)                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=11515)   File "/home/z30071871/ttg_test/sources/vllm/vllm/distributed/afd_transfer/afd_connector/factory.py", line 61, in create_connector
(EngineCore_DP1 pid=11515)     connector_cls = cls._registry[connector_name]()
(EngineCore_DP1 pid=11515)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=11515)   File "/home/z30071871/ttg_test/sources/vllm/vllm/distributed/afd_transfer/afd_connector/factory.py", line 31, in loader
(EngineCore_DP1 pid=11515)     module = importlib.import_module(module_path)
(EngineCore_DP1 pid=11515)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=11515)   File "/usr/local/lib/python3.11/importlib/__init__.py", line 126, in import_module
(EngineCore_DP1 pid=11515)     return _bootstrap._gcd_import(name[level:], package, level)
(EngineCore_DP1 pid=11515)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=11515)   File "<frozen importlib._bootstrap>", line 1204, in _gcd_import
(EngineCore_DP1 pid=11515)   File "<frozen importlib._bootstrap>", line 1176, in _find_and_load
(EngineCore_DP1 pid=11515)   File "<frozen importlib._bootstrap>", line 1140, in _find_and_load_unlocked
(EngineCore_DP1 pid=11515) ModuleNotFoundError: No module named 'vllm_ascend.distributed.NPUP2PAFDConnector'