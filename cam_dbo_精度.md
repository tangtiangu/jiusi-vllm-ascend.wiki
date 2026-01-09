, local_subscribe_addr='ipc:///tmp/acdcc1e5-9d13-4fdd-80e2-610f79971410', remote_subscribe_addr=None, remote_addr_ipv6=False)
INFO 01-09 08:53:12 [parallel_state.py:1270] rank 0 in world size 2 is assigned as DP rank 0, PP rank 0, TP rank 0, EP rank 0
INFO 01-09 08:53:12 [parallel_state.py:1270] rank 1 in world size 2 is assigned as DP rank 0, PP rank 0, TP rank 1, EP rank 1
ERROR 01-09 08:53:12 [multiproc_executor.py:603] WorkerProc failed to start.
ERROR 01-09 08:53:12 [multiproc_executor.py:603] Traceback (most recent call last):
ERROR 01-09 08:53:12 [multiproc_executor.py:603]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 577, in worker_main
ERROR 01-09 08:53:12 [multiproc_executor.py:603]     worker = WorkerProc(*args, **kwargs)
ERROR 01-09 08:53:12 [multiproc_executor.py:603]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^
ERROR 01-09 08:53:12 [multiproc_executor.py:603]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 433, in __init__
ERROR 01-09 08:53:12 [multiproc_executor.py:603]     self.worker.init_device()
ERROR 01-09 08:53:12 [multiproc_executor.py:603]   File "/home/z30071871/t00791201/sources/vllm/vllm/worker/worker_base.py", line 259, in init_device
ERROR 01-09 08:53:12 [multiproc_executor.py:603]     self.worker.init_device()  # type: ignore
ERROR 01-09 08:53:12 [multiproc_executor.py:603]     ^^^^^^^^^^^^^^^^^^^^^^^^^
ERROR 01-09 08:53:12 [multiproc_executor.py:603]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 201, in init_device
ERROR 01-09 08:53:12 [multiproc_executor.py:603]     self.model_runner = NPUFFNModelRunner(self.vllm_config,
ERROR 01-09 08:53:12 [multiproc_executor.py:603]                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ERROR 01-09 08:53:12 [multiproc_executor.py:603]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 46, in __init__
ERROR 01-09 08:53:12 [multiproc_executor.py:603]     super().__init__(vllm_config=vllm_config,
ERROR 01-09 08:53:12 [multiproc_executor.py:603]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 265, in __init__
ERROR 01-09 08:53:12 [multiproc_executor.py:603]     self.lora_config = vllm_config.lora_config
ERROR 01-09 08:53:12 [multiproc_executor.py:603]     ^^^^^^^^^^^^^^^^
ERROR 01-09 08:53:12 [multiproc_executor.py:603] AttributeError: property 'lora_config' of 'NPUFFNModelRunner' object has no setter
Failed to start AFD FFN server: WorkerProc initialization failed due to an exception in a background process. See stack trace for root cause.
Server error: WorkerProc initialization failed due to an exception in a background process. See stack trace for root cause.
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/home/z30071871/t00791201/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 91, in <module>
    main(args)
  File "/home/z30071871/t00791201/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 73, in main
    server.start()
  File "/home/z30071871/t00791201/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 42, in start
    self.model_executor = executor_class(vllm_config=self.vllm_config)
                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/z30071871/t00791201/sources/vllm/vllm/executor/executor_base.py", line 54, in __init__
    self._init_executor()
  File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 106, in _init_executor
    self.workers = WorkerProc.wait_for_ready(unready_workers)
                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 515, in wait_for_ready
    raise e from None
Exception: WorkerProc initialization failed due to an exception in a background process. See stack trace for root cause.
[ERROR] 2026-01-09-08:53:13 (PID:236585, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception
/usr/local/lib/python3.11/multiprocessing/resource_tracker.py:254: UserWarning: resource_tracker: There appear to be 1 leaked shared_memory objects to clean up at shutdown
  warnings.warn('resource_tracker: There appear to be %d '