F侧日志：
 'SharedFusedMoE': 58, 'LogitsProcessor': 1})
(Worker_TP4_EP4 pid=15379) DEBUG 02-04 11:52:50 [config/compilation.py:1027] disabled custom ops: Counter()
(Worker_TP4_EP4 pid=15379) DEBUG 02-04 11:52:50 [model_executor/model_loader/base_loader.py:53] Loading weights on npu ...
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757] WorkerProc failed to start.
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757] Traceback (most recent call last):
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 728, in worker_main
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]     worker = WorkerProc(*args, **kwargs)
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 565, in __init__
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]     self.worker.load_model()
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 459, in load_model
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]     self.model_runner.load_model()
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2597, in load_model
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]     self.model = get_model(vllm_config=self.vllm_config)
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]     self.load_weights(model, model_config)
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/model_loader/default_loader.py", line 305, in load_weights
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]     loaded_weights = model.load_weights(self.get_all_weights(model_config, model))
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 2140, in load_weights
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]     param = params_dict[name]
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757]             ~~~~~~~~~~~^^^^^^
(Worker_TP5_EP5 pid=15384) ERROR 02-04 11:52:50 [v1/executor/multiproc_executor.py:757] KeyError: 'model.layers.10.mlp.gate.e_score_correction_bias'
Loading safetensors checkpoint shards:   1% Completed | 2/162 [00:00<01:19,  2.00it/s]
(Worker_TP0_EP0 pid=15363) 
[2026-02-04 11:52:51] ERROR afd_ffn_server.py:47: Failed to start AFD FFN server: WorkerProc initialization failed due to an exception in a background process. See stack trace for root cause.
[2026-02-04 11:52:51] ERROR afd_ffn_server.py:77: Server error: WorkerProc initialization failed due to an exception in a background process. See stack trace for root cause.
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/home/ttg/sources/jiusi-vllm/vllm/entrypoints/afd_ffn_server.py", line 91, in <module>
    main(args)
  File "/home/ttg/sources/jiusi-vllm/vllm/entrypoints/afd_ffn_server.py", line 73, in main
    server.start()
  File "/home/ttg/sources/jiusi-vllm/vllm/entrypoints/afd_ffn_server.py", line 42, in start
    self.model_executor = executor_class(vllm_config=self.vllm_config)
                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 97, in __init__
    super().__init__(vllm_config)
  File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 101, in __init__
    self._init_executor()
  File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 172, in _init_executor
    self.workers = WorkerProc.wait_for_ready(unready_workers)
                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 666, in wait_for_ready
    raise e from None
Exception: WorkerProc initialization failed due to an exception in a background process. See stack trace for root cause.
[ERROR] 2026-02-04-11:52:51 (PID:15223, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute
/usr/local/python3.11.13/lib/python3.11/multiprocessing/resource_tracker.py:254: UserWarning: resource_tracker: There appear to be 1 leaked shared_memory objects to clean up at shutdown
  warnings.warn('resource_tracker: There appear to be %d '
root@ttg_afd_13:/home/ttg/scripts# kill -9 $(ps aux|grep python | awk '{ print $2 }')

拉起脚本：
vllm serve /home/c00945949/weight/DeepSeek-V3.1_w8a8mix_mtp/ \
        --host 0.0.0.0 \
        --port 8008 \
        --quantization ascend \
		--data-parallel-size 16 \
        --tensor-parallel-size 1 \
        --seed 1024 \
        --enable-expert-parallel \
        --max-num-seqs 20 \
        --max-model-len 4096 \
        --max-num-batched-tokens 20 \
        --trust-remote-code \
        --no-enable-prefix-caching \
        --gpu-memory-utilization 0.9 \
        --enable-dbo \
        --dbo-prefill-token-threshold 12 \
        --dbo-decode-token-threshold 2 \
        --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
        --afd-config \
        '{
           "afd_connector": "camm2nconnector",
           "afd_role": "attention",
           "num_afd_stages": "2",
           "afd_extra_config": {
             "afd_size": "16A16F"
           },
           "compute_gate_on_attention": "True",
	         "afd_host": "141.61.73.131",
           "afd_port": "29455"
         }' 2>&1 | tee /home/t00791201/log/v13_attn_eager_cam.log
		 
python -m vllm.entrypoints.afd_ffn_server /home/c00945949/weight/DeepSeek-V3.1_w8a8mix_mtp/ \
	--data-parallel-size 1 \
        --tensor-parallel-size 16 \
        --seed 1024 \
        --enable-expert-parallel \
        --quantization ascend \
        --max-num-seqs 20 \
        --max-model-len 4096 \
        --max-num-batched-tokens 20 \
        --trust-remote-code \
        --no-enable-prefix-caching \
        --gpu-memory-utilization 0.9 \
        --enable-dbo \
        --dbo-prefill-token-threshold 12 \
        --dbo-decode-token-threshold 2 \
        --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
        --afd-config \
        '{
           "afd_connector": "camm2nconnector",
           "num_afd_stages": "2",
           "afd_role": "ffn",
           "afd_extra_config": {
             "afd_size": "16A16F"
           },
           "compute_gate_on_attention": "True",
	         "afd_host": "141.61.73.131",
           "afd_port": "29455"
         }' 2>&1 | tee /home/t00791201/log/v13_ffn_eager_cam.log