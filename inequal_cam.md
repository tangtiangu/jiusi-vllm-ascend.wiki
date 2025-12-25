ERROR 12-25 19:38:38 [multiproc_executor.py:603]     self.model_runner = NPUModelRunner(self.vllm_config, device)
ERROR 12-25 19:38:38 [multiproc_executor.py:603]                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ERROR 12-25 19:38:38 [multiproc_executor.py:603]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 483, in __init__
ERROR 12-25 19:38:38 [multiproc_executor.py:603]     self.afd_connector.init_afd_connector()
ERROR 12-25 19:38:38 [multiproc_executor.py:603]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/distributed/CAMAFDConnector.py", line 98, in init_afd_connector
ERROR 12-25 19:38:38 [multiproc_executor.py:603]     torch.distributed.barrier()
ERROR 12-25 19:38:38 [multiproc_executor.py:603]   File "/usr/local/lib/python3.11/site-packages/torch/distributed/c10d_logger.py", line 81, in wrapper
ERROR 12-25 19:38:38 [multiproc_executor.py:603]     return func(*args, **kwargs)
ERROR 12-25 19:38:38 [multiproc_executor.py:603]            ^^^^^^^^^^^^^^^^^^^^^
ERROR 12-25 19:38:38 [multiproc_executor.py:603]   File "/usr/local/lib/python3.11/site-packages/torch/distributed/distributed_c10d.py", line 4635, in barrier
ERROR 12-25 19:38:38 [multiproc_executor.py:603]     work = group.barrier(opts=opts)
ERROR 12-25 19:38:38 [multiproc_executor.py:603]            ^^^^^^^^^^^^^^^^^^^^^^^^
ERROR 12-25 19:38:38 [multiproc_executor.py:603] RuntimeError: create_config:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:149 HCCL function error: hcclCommInitRootInfoConfig(numRanks, &rootInfo, rank, config, &(comm->hcclComm_)), error code is 7
ERROR 12-25 19:38:38 [multiproc_executor.py:603] [ERROR] 2025-12-25-19:38:38 (PID:60899, Device:0, RankID:-1) ERR02200 DIST call hccl api failed.
ERROR 12-25 19:38:38 [multiproc_executor.py:603] EJ0003: [PID: 60899] 2025-12-25-19:38:38.880.944 Failed to bind the IP port. Reason: The IP address and port have been bound already.  请分析该报错