A侧日志：
am send_ffn_output success ,layer id is 25,ubatch_idx is 0
camm2nconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0
cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
finsh capture warm_up or prefile run
Capturing CUDA graphs (decode, FULL):   0%|          | 0/1 [00:06<?, ?it/s]
[2026-01-31 10:05:00] ERROR afd_ffn_server.py:65: Server error: NPUModelRunner init failed, error is Aclgraph runtime mode mismatch at dummy_run. Expected NONE, but got FULL.
[2026-01-31 10:05:00] ERROR afd_ffn_server.py:47: Failed to start AFD FFN server: NPUModelRunner init failed, error is Aclgraph runtime mode mismatch at dummy_run. Expected NONE, but got FULL.
[2026-01-31 10:05:00] ERROR afd_ffn_server.py:77: Server error: NPUModelRunner init failed, error is Aclgraph runtime mode mismatch at dummy_run. Expected NONE, but got FULL.
[rank0]: Traceback (most recent call last):
[rank0]:   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3593, in _torch_cuda_wrapper
[rank0]:     yield
[rank0]:   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 227, in _capture_model
[rank0]:     self._capture_ffn_model()
[rank0]:   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 258, in _capture_ffn_model
[rank0]:     self._capture_aclgraphs(
[rank0]:   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 293, in _capture_aclgraphs
[rank0]:     self._dummy_run(num_tokens,
[rank0]:   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 318, in _dummy_run
[rank0]:     assert aclgraph_runtime_mode == CUDAGraphMode.NONE or \
[rank0]:            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[rank0]: AssertionError: Aclgraph runtime mode mismatch at dummy_run. Expected NONE, but got FULL.

[rank0]: During handling of the above exception, another exception occurred:

[rank0]: Traceback (most recent call last):
[rank0]:   File "<frozen runpy>", line 198, in _run_module_as_main
[rank0]:   File "<frozen runpy>", line 88, in _run_code
[rank0]:   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 91, in <module>
[rank0]:     main(args)
[rank0]:   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 73, in main
[rank0]:     server.start()
[rank0]:   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 44, in start
[rank0]:     self._run_server_loop()
[rank0]:   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 55, in _run_server_loop
[rank0]:     self.model_executor.collective_rpc("start_ffn_server_loop")
[rank0]:   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
[rank0]:     result = run_method(self.driver_worker, method, args, kwargs)
[rank0]:              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[rank0]:   File "/home/z30071871/ttg/sources/vllm/vllm/v1/serial_utils.py", line 461, in run_method
[rank0]:     return func(*args, **kwargs)
[rank0]:            ^^^^^^^^^^^^^^^^^^^^^
[rank0]:   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 292, in start_ffn_server_loop
[rank0]:     self.model_runner.capture_model()
[rank0]:   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 211, in capture_model
[rank0]:     self._capture_model()
[rank0]:   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 225, in _capture_model
[rank0]:     with _torch_cuda_wrapper(), _replace_gpu_model_runner_function_wrapper(
[rank0]:   File "/usr/local/lib/python3.11/contextlib.py", line 158, in __exit__
[rank0]:     self.gen.throw(typ, value, traceback)
[rank0]:   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3602, in _torch_cuda_wrapper
[rank0]:     raise RuntimeError(f"NPUModelRunner init failed, error is {e}")
[rank0]: RuntimeError: NPUModelRunner init failed, error is Aclgraph runtime mode mismatch at dummy_run. Expected NONE, but got FULL.
self.dummy_run_call_cnt is 1
is_ubatch in _dummy_run is False
[ERROR] 2026-01-31-10:05:02 (PID:278548, Device:0, RankID:-1) ERR99999 UNKNOWN applicaiton exception