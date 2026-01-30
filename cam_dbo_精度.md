F侧日志：
(Worker_TP0_EP0 pid=253871) 
(Worker_TP0_EP0 pid=253871) INFO 01-30 16:48:23 [default_loader.py:308] Loading weights took 3.99 seconds
(Worker_TP0_EP0 pid=253871) INFO 01-30 16:48:23 [model_runner_v1.py:2762] Loading model weights took 14.6993 GB
(Worker_TP1_EP1 pid=253876) INFO 01-30 16:48:24 [model_runner_v1.py:2762] Loading model weights took 14.6993 GB
[2026-01-30 16:48:24] INFO afd_ffn_server.py:52: AFD FFN Server started, workers running...
(Worker_TP1_EP1 pid=253876) start to ffn profile_run  
(Worker_TP1_EP1 pid=253876) is_ubatch in _dummy_run is False
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830] WorkerProc hit an exception.
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830] Traceback (most recent call last):
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]     output = func(*args, **kwargs)
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]     self.model_runner.profile_run()
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 127, in profile_run
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 304, in _dummy_run
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]     BatchDescriptor(num_tokens=num_tokens,
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830] TypeError: BatchDescriptor.__new__() got an unexpected keyword argument 'uniform_decode'
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830] Traceback (most recent call last):
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]     output = func(*args, **kwargs)
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]     self.model_runner.profile_run()
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 127, in profile_run
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 304, in _dummy_run
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830]     BatchDescriptor(num_tokens=num_tokens,
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830] TypeError: BatchDescriptor.__new__() got an unexpected keyword argument 'uniform_decode'
(Worker_TP1_EP1 pid=253876) ERROR 01-30 16:48:24 [multiproc_executor.py:830] 
(Worker_TP0_EP0 pid=253871) start to ffn profile_run  
(Worker_TP0_EP0 pid=253871) is_ubatch in _dummy_run is False
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830] WorkerProc hit an exception.
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830] Traceback (most recent call last):
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]     output = func(*args, **kwargs)
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]     self.model_runner.profile_run()
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 127, in profile_run
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 304, in _dummy_run
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]     BatchDescriptor(num_tokens=num_tokens,
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830] TypeError: BatchDescriptor.__new__() got an unexpected keyword argument 'uniform_decode'
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830] Traceback (most recent call last):
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]     output = func(*args, **kwargs)
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]     self.model_runner.profile_run()
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 127, in profile_run
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 304, in _dummy_run
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830]     BatchDescriptor(num_tokens=num_tokens,
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830] TypeError: BatchDescriptor.__new__() got an unexpected keyword argument 'uniform_decode'
(Worker_TP0_EP0 pid=253871) ERROR 01-30 16:48:24 [multiproc_executor.py:830] 
[2026-01-30 16:48:24] ERROR afd_ffn_server.py:65: Server error: Worker failed with error 'BatchDescriptor.__new__() got an unexpected keyword argument 'uniform_decode'', please check the stack trace above for the root cause
[2026-01-30 16:48:24] ERROR afd_ffn_server.py:47: Failed to start AFD FFN server: Worker failed with error 'BatchDescriptor.__new__() got an unexpected keyword argument 'uniform_decode'', please check the stack trace above for the root cause
[2026-01-30 16:48:24] ERROR afd_ffn_server.py:77: Server error: Worker failed with error 'BatchDescriptor.__new__() got an unexpected keyword argument 'uniform_decode'', please check the stack trace above for the root cause
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 91, in <module>
    main(args)
  File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 73, in main
    server.start()
  File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 44, in start
    self._run_server_loop()
  File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 55, in _run_server_loop
    self.model_executor.collective_rpc("start_ffn_server_loop")
  File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 362, in collective_rpc
    return aggregate(get_response())
                     ^^^^^^^^^^^^^^
  File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 345, in get_response
    raise RuntimeError(
RuntimeError: Worker failed with error 'BatchDescriptor.__new__() got an unexpected keyword argument 'uniform_decode'', please check the stack trace above for the root cause
[ERROR] 2026-01-30-16:48:24 (PID:253666, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception


启动命令：
ASCEND_RT_VISIBLE_DEVICES=0,1 vllm serve /home/t00791201/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
	--enable-dbo \
	--ubatch-size 2\
	--dbo-prefill-token-threshold 2 \
	--dbo-decode-token-threshold 2 \
    --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"camm2nconnector", "afd_role": "attention", "num_afd_stages":"2","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_attn_graph_cam_dbo.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=2,3 python -m vllm.entrypoints.afd_ffn_server /home/t00791201/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
	--ubatch-size 2\
    --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
    --afd-config '{"afd_connector":"camm2nconnector", "num_afd_stages":"2", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_ffn_graph_cam_dbo.log
