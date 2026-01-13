W113 19:47:13.764444070 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W113 19:47:13.764637120 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W113 19:47:13.007012200 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
[W113 19:47:13.007249890 socket.cpp:200] [c10d] The hostname of the client socket cannot be retrieved. err=-3
(EngineCore_DP1 pid=359229) INFO 01-13 19:47:13 [parallel_state.py:1270] rank 1 in world size 2 is assigned as DP rank 1, PP rank 0, TP rank 0, EP rank 1
(EngineCore_DP0 pid=359228) INFO 01-13 19:47:13 [parallel_state.py:1270] rank 0 in world size 2 is assigned as DP rank 0, PP rank 0, TP rank 0, EP rank 0
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714] EngineCore failed to start.
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714] Traceback (most recent call last):
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 701, in run_engine_core
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 989, in __init__
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]     super().__init__(vllm_config, local_client, handshake_address,
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 504, in __init__
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]     super().__init__(vllm_config, executor_class, log_stats,
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 83, in __init__
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]     self.model_executor = executor_class(vllm_config)
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/executor/executor_base.py", line 54, in __init__
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]     self._init_executor()
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/executor/uniproc_executor.py", line 54, in _init_executor
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]     self.collective_rpc("init_device")
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/executor/uniproc_executor.py", line 83, in collective_rpc
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]     return [run_method(self.driver_worker, method, args, kwargs)]
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/utils/__init__.py", line 3121, in run_method
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]     return func(*args, **kwargs)
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/worker/worker_base.py", line 259, in init_device
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]     self.worker.init_device()  # type: ignore
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]     ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 204, in init_device
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]     self.model_runner = NPUModelRunner(self.vllm_config, device)
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 481, in __init__
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]     self.afd_connector = AFDConnectorFactory.create_connector(
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/distributed/afd_transfer/afd_connector/factory.py", line 55, in create_connector
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714]     raise ValueError(f"Unsupported connector type: {connector_name}")
(EngineCore_DP0 pid=359228) ERROR 01-13 19:47:13 [core.py:714] ValueError: Unsupported connector type: camm2nconnector
(EngineCore_DP0 pid=359228) Process EngineCore_DP0:
(EngineCore_DP0 pid=359228) Traceback (most recent call last):
(EngineCore_DP0 pid=359228)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=359228)     self.run()
(EngineCore_DP0 pid=359228)   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=359228)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=359228)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 718, in run_engine_core
(EngineCore_DP0 pid=359228)     raise e
(EngineCore_DP0 pid=359228)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 701, in run_engine_core
(EngineCore_DP0 pid=359228)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=359228)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359228)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 989, in __init__
(EngineCore_DP0 pid=359228)     super().__init__(vllm_config, local_client, handshake_address,
(EngineCore_DP0 pid=359228)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 504, in __init__
(EngineCore_DP0 pid=359228)     super().__init__(vllm_config, executor_class, log_stats,
(EngineCore_DP0 pid=359228)   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 83, in __init__
(EngineCore_DP0 pid=359228)     self.model_executor = executor_class(vllm_config)
(EngineCore_DP0 pid=359228)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359228)   File "/home/z30071871/t00791201/sources/vllm/vllm/executor/executor_base.py", line 54, in __init__
(EngineCore_DP0 pid=359228)     self._init_executor()
(EngineCore_DP0 pid=359228)   File "/home/z30071871/t00791201/sources/vllm/vllm/executor/uniproc_executor.py", line 54, in _init_executor
(EngineCore_DP0 pid=359228)     self.collective_rpc("init_device")
(EngineCore_DP0 pid=359228)   File "/home/z30071871/t00791201/sources/vllm/vllm/executor/uniproc_executor.py", line 83, in collective_rpc
(EngineCore_DP0 pid=359228)     return [run_method(self.driver_worker, method, args, kwargs)]
(EngineCore_DP0 pid=359228)             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359228)   File "/home/z30071871/t00791201/sources/vllm/vllm/utils/__init__.py", line 3121, in run_method
(EngineCore_DP0 pid=359228)     return func(*args, **kwargs)
(EngineCore_DP0 pid=359228)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359228)   File "/home/z30071871/t00791201/sources/vllm/vllm/worker/worker_base.py", line 259, in init_device
(EngineCore_DP0 pid=359228)     self.worker.init_device()  # type: ignore
(EngineCore_DP0 pid=359228)     ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359228)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 204, in init_device
(EngineCore_DP0 pid=359228)     self.model_runner = NPUModelRunner(self.vllm_config, device)
(EngineCore_DP0 pid=359228)                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359228)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 481, in __init__
(EngineCore_DP0 pid=359228)     self.afd_connector = AFDConnectorFactory.create_connector(
(EngineCore_DP0 pid=359228)                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=359228)   File "/home/z30071871/t00791201/sources/vllm/vllm/distributed/afd_transfer/afd_connector/factory.py", line 55, in create_connector
(EngineCore_DP0 pid=359228)     raise ValueError(f"Unsupported connector type: {connector_name}")
(EngineCore_DP0 pid=359228) ValueError: Unsupported connector type: camm2nconnector