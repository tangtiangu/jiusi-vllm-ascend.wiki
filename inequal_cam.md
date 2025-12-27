(Worker_TP1_EP1 pid=142521)        device='npu:1', dtype=torch.bfloat16)}}
(Worker_TP1_EP1 pid=142521) self.dummy_run_call_cnt is 2
(Worker_TP1_EP1 pid=142521) finsh  capture ffn capture_model
(Worker_TP1_EP1 pid=142521) INFO 12-27 09:53:25 [worker_v1.py:249] FFN worker loop started
(Worker_TP1_EP1 pid=142521) INFO 12-27 09:53:25 [worker_v1.py:262] FFN server loop started in worker
(Worker_TP1_EP1 pid=142521) ERROR 12-27 09:53:25 [worker_v1.py:256] FFN worker loop error: Error computing FFN for layer 1: 'NoneType' object is not subscriptable
(Worker_TP1_EP1 pid=142521) Exception in thread Thread-6 (ffn_worker_loop):
(Worker_TP1_EP1 pid=142521) Traceback (most recent call last):
(Worker_TP1_EP1 pid=142521)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 153, in execute_model
(Worker_TP1_EP1 pid=142521)     graph = acl_graph_info['graph']
(Worker_TP0_EP0 pid=142516)     graph = acl_graph_info['graph']
(Worker_TP1_EP1 pid=142521)             ~~~~~~~~~~~~~~^^^^^^^^^
(Worker_TP1_EP1 pid=142521) TypeError: 'NoneType' object is not subscriptable
(Worker_TP1_EP1 pid=142521) 
(Worker_TP1_EP1 pid=142521) The above exception was the direct cause of the following exception:
(Worker_TP1_EP1 pid=142521) 
(Worker_TP1_EP1 pid=142521) Traceback (most recent call last):
(Worker_TP1_EP1 pid=142521)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP0_EP0 pid=142516)             ~~~~~~~~~~~~~~^^^^^^^^^
(Worker_TP0_EP0 pid=142516) TypeError: 'NoneType' object is not subscriptable
(Worker_TP0_EP0 pid=142516) 
(Worker_TP0_EP0 pid=142516) The above exception was the direct cause of the following exception:
(Worker_TP0_EP0 pid=142516) 
(Worker_TP0_EP0 pid=142516) Traceback (most recent call last):
(Worker_TP0_EP0 pid=142516)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP1_EP1 pid=142521)     self.run()
(Worker_TP1_EP1 pid=142521)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(Worker_TP1_EP1 pid=142521)     self._target(*self._args, **self._kwargs)
(Worker_TP1_EP1 pid=142521)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 254, in ffn_worker_loop
(Worker_TP0_EP0 pid=142516)     self.run()
(Worker_TP1_EP1 pid=142521)     self.model_runner.execute_model(scheduler_output=None)
(Worker_TP1_EP1 pid=142521)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(Worker_TP1_EP1 pid=142521)     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=142516)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(Worker_TP1_EP1 pid=142521)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=142521)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 316, in execute_model
(Worker_TP1_EP1 pid=142521)     raise ValueError(
(Worker_TP1_EP1 pid=142521) ValueError: Error computing FFN for layer 1: 'NoneType' object is not subscriptable
(Worker_TP0_EP0 pid=142516)     self._target(*self._args, **self._kwargs)
(Worker_TP0_EP0 pid=142516)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 254, in ffn_worker_loop
(Worker_TP0_EP0 pid=142516)     self.model_runner.execute_model(scheduler_output=None)
(Worker_TP0_EP0 pid=142516)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(Worker_TP0_EP0 pid=142516)     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=142516)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=142516)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 316, in execute_model
(Worker_TP0_EP0 pid=142516)     raise ValueError(
(Worker_TP0_EP0 pid=142516) ValueError: Error computing FFN for layer 1: 'NoneType' object is not subscriptable