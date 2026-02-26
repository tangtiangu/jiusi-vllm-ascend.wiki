 received an invalid combination of arguments - got (int, Tensor, device=torch.device, dtype=torch.dtype), but expected one of:
(Worker_TP0_EP0 pid=26747) ERROR 02-26 20:47:32 [worker.py:320]  * (tuple of ints size, Number fill_value, *, tuple of names names, torch.dtype dtype = None, torch.layout layout = None, torch.device device = None, bool pin_memory = False, bool requires_grad = False)
(Worker_TP0_EP0 pid=26747) ERROR 02-26 20:47:32 [worker.py:320]  * (tuple of ints size, Number fill_value, *, Tensor out = None, torch.dtype dtype = None, torch.layout layout = None, torch.device device = None, bool pin_memory = False, bool requires_grad = False)
(Worker_TP0_EP0 pid=26747) ERROR 02-26 20:47:32 [worker.py:320] 
(Worker_TP0_EP0 pid=26747) Exception in thread Thread-2 (ffn_worker_loop):
(Worker_TP0_EP0 pid=26747) Traceback (most recent call last):
(Worker_TP0_EP0 pid=26747)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 170, in execute_model
(Worker_TP0_EP0 pid=26747)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP0_EP0 pid=26747)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=26747)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 410, in _ffn_forward
(Worker_TP0_EP0 pid=26747)     self.connector.update_metadata(afd_connector_data, recv_output)
(Worker_TP0_EP0 pid=26747)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 397, in update_metadata
(Worker_TP0_EP0 pid=26747)     recv_output.group_list = _pad_group_list_for_mix_placement(
(Worker_TP0_EP0 pid=26747)                              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=26747)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 572, in _pad_group_list_for_mix_placement
(Worker_TP0_EP0 pid=26747)     pad_shared_tokens = torch.full(
(Worker_TP0_EP0 pid=26747)                         ^^^^^^^^^^^
(Worker_TP0_EP0 pid=26747) TypeError: full() received an invalid combination of arguments - got (int, Tensor, device=torch.device, dtype=torch.dtype), but expected one of:
(Worker_TP0_EP0 pid=26747)  * (tuple of ints size, Number fill_value, *, tuple of names names, torch.dtype dtype = None, torch.layout layout = None, torch.device device = None, bool pin_memory = False, bool requires_grad = False)
(Worker_TP0_EP0 pid=26747)  * (tuple of ints size, Number fill_value, *, Tensor out = None, torch.dtype dtype = None, torch.layout layout = None, torch.device device = None, bool pin_memory = False, bool requires_grad = False)
(Worker_TP0_EP0 pid=26747) 
(Worker_TP0_EP0 pid=26747) 
(Worker_TP0_EP0 pid=26747) The above exception was the direct cause of the following exception:
(Worker_TP0_EP0 pid=26747) 
(Worker_TP0_EP0 pid=26747) Traceback (most recent call last):
(Worker_TP0_EP0 pid=26747)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP0_EP0 pid=26747)     self.run()
(Worker_TP0_EP0 pid=26747)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 982, in run
(Worker_TP0_EP0 pid=26747)     self._target(*self._args, **self._kwargs)
(Worker_TP0_EP0 pid=26747)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 318, in ffn_worker_loop
(Worker_TP0_EP0 pid=26747)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP0_EP0 pid=26747)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(Worker_TP0_EP0 pid=26747)     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=26747)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=26747)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 173, in execute_model
(Worker_TP0_EP0 pid=26747)     raise ValueError(
(Worker_TP0_EP0 pid=26747) ValueError: Error computing FFN: full() received an invalid combination of arguments - got (int, Tensor, device=torch.device, dtype=torch.dtype), but expected one of:
(Worker_TP0_EP0 pid=26747)  * (tuple of ints size, Number fill_value, *, tuple of names names, torch.dtype dtype = None, torch.layout layout = None, torch.device device = None, bool pin_memory = False, bool requires_grad = False)
(Worker_TP0_EP0 pid=26747)  * (tuple of ints size, Number fill_value, *, Tensor out = None, torch.dtype dtype = None, torch.layout layout = None, torch.device device = None, bool pin_memory = False, bool requires_grad = False)
(Worker_TP0_EP0 pid=26747) 
(Worker_TP1_EP1 pid=26750) ERROR 02-26 20:47:32 [worker.py:320] FFN worker loop error: Error computing FFN: full() received an invalid combination of arguments - got (int, Tensor, device=torch.device, dtype=torch.dtype), but expected one of:
(Worker_TP1_EP1 pid=26750) ERROR 02-26 20:47:32 [worker.py:320]  * (tuple of ints size, Number fill_value, *, tuple of names names, torch.dtype dtype = None, torch.layout layout = None, torch.device device = None, bool pin_memory = False, bool requires_grad = False)
(Worker_TP1_EP1 pid=26750) ERROR 02-26 20:47:32 [worker.py:320]  * (tuple of ints size, Number fill_value, *, Tensor out = None, torch.dtype dtype = None, torch.layout layout = None, torch.device device = None, bool pin_memory = False, bool requires_grad = False)
(Worker_TP1_EP1 pid=26750) ERROR 02-26 20:47:32 [worker.py:320] 
(Worker_TP1_EP1 pid=26750) Exception in thread Thread-2 (ffn_worker_loop):
(Worker_TP1_EP1 pid=26750) Traceback (most recent call last):
(Worker_TP1_EP1 pid=26750)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 170, in execute_model
(Worker_TP1_EP1 pid=26750)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP1_EP1 pid=26750)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=26750)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 410, in _ffn_forward
(Worker_TP1_EP1 pid=26750)     self.connector.update_metadata(afd_connector_data, recv_output)
(Worker_TP1_EP1 pid=26750)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 397, in update_metadata
(Worker_TP1_EP1 pid=26750)     recv_output.group_list = _pad_group_list_for_mix_placement(
(Worker_TP1_EP1 pid=26750)                              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=26750)   File "/home/