(Worker_TP1_EP1 pid=234047) WARNING 01-08 20:17:31 [cudagraph_dispatcher.py:106] cudagraph dispatching keys are not initialized. No cudagraph will be used.
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677] WorkerProc hit an exception.
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677] Traceback (most recent call last):
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 672, in worker_busy_loop
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     output = func(*args, **kwargs)
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 214, in start_ffn_server_loop
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     self.model_runner.profile_run()
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 134, in profile_run
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     self._dummy_run(self.max_num_tokens)
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 603, in _dummy_run
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     self._ffn_forward(batch_descriptor=batch_descriptor,
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 677, in _ffn_forward
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     output1, afdConnectorMetadata = self.connector.recv_attn_output(cam_afdconnector_data, cur_num_stages)
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]                                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677] TypeError: CAMM2NAFDConnector.recv_attn_output() takes from 1 to 2 positional arguments but 3 were given
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677] Traceback (most recent call last):
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 672, in worker_busy_loop
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     output = func(*args, **kwargs)
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 214, in start_ffn_server_loop
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     self.model_runner.profile_run()
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 134, in profile_run
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     self._dummy_run(self.max_num_tokens)
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 603, in _dummy_run
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     self._ffn_forward(batch_descriptor=batch_descriptor,
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 677, in _ffn_forward
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     output1, afdConnectorMetadata = self.connector.recv_attn_output(cam_afdconnector_data, cur_num_stages)
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677]                                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677] TypeError: CAMM2NAFDConnector.recv_attn_output() takes from 1 to 2 positional arguments but 3 were given
(Worker_TP1_EP1 pid=234047) ERROR 01-08 20:17:31 [multiproc_executor.py:677] 
(Worker_TP0_EP0 pid=234042) start to ffn profile_run  
(Worker_TP0_EP0 pid=234042) yxj src in _dummy_run is 0
(Worker_TP0_EP0 pid=234042) yxj is_ubatch in _dummy_run is True
(Worker_TP0_EP0 pid=234042) WARNING 01-08 20:17:31 [cudagraph_dispatcher.py:106] cudagraph dispatching keys are not initialized. No cudagraph will be used.
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677] WorkerProc hit an exception.
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677] Traceback (most recent call last):
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 672, in worker_busy_loop
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     output = func(*args, **kwargs)
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 214, in start_ffn_server_loop
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     self.model_runner.profile_run()
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 134, in profile_run
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     self._dummy_run(self.max_num_tokens)
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 603, in _dummy_run
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     self._ffn_forward(batch_descriptor=batch_descriptor,
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 677, in _ffn_forward
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     output1, afdConnectorMetadata = self.connector.recv_attn_output(cam_afdconnector_data, cur_num_stages)
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]                                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677] TypeError: CAMM2NAFDConnector.recv_attn_output() takes from 1 to 2 positional arguments but 3 were given
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677] Traceback (most recent call last):
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 672, in worker_busy_loop
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     output = func(*args, **kwargs)
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 214, in start_ffn_server_loop
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     self.model_runner.profile_run()
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 134, in profile_run
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     self._dummy_run(self.max_num_tokens)
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 603, in _dummy_run
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     self._ffn_forward(batch_descriptor=batch_descriptor,
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 677, in _ffn_forward
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]     output1, afdConnectorMetadata = self.connector.recv_attn_output(cam_afdconnector_data, cur_num_stages)
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677]                                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677] TypeError: CAMM2NAFDConnector.recv_attn_output() takes from 1 to 2 positional arguments but 3 were given
(Worker_TP0_EP0 pid=234042) ERROR 01-08 20:17:31 [multiproc_executor.py:677] 
Server error: Worker failed with error 'CAMM2NAFDConnector.recv_attn_output() takes from 1 to 2 positional arguments but 3 were given', please check the stack trace above for the root cause
Failed to start AFD FFN server: Worker failed with error 'CAMM2NAFDConnector.recv_attn_output() takes from 1 to 2 positional arguments but 3 were given', please check the stack trace above for the root cause
Server error: Worker failed with error 'CAMM2NAFDConnector.recv_attn_output() takes from 1 to 2 positional arguments but 3 were given', please check the stack trace above for the root cause
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/home/z30071871/t00791201/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 91, in <module>
    main(args)
  File "/home/z30071871/t00791201/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 73, in main
    server.start()
  File "/home/z30071871/t00791201/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 44, in start
    self._run_server_loop()
  File "/home/z30071871/t00791201/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 55, in _run_server_loop
    self.model_executor.collective_rpc("start_ffn_server_loop")
  File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 267, in collective_rpc
    result = get_response(w, dequeue_timeout,
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 251, in get_response
    raise RuntimeError(
RuntimeError: Worker failed with error 'CAMM2NAFDConnector.recv_attn_output() takes from 1 to 2 positional arguments but 3 were given', please check the stack trace above for the root cause
[ERROR] 2026-01-08-20:17:31 (PID:233643, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception