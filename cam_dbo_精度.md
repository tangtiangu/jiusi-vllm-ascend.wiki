F侧日志：
(Worker_TP0_EP0 pid=372076) self.dummy_run_call_cnt is 2
(Worker_TP0_EP0 pid=372076) finsh  capture ffn capture_model
(Worker_TP0_EP0 pid=372076) INFO 01-31 17:41:24 [worker.py:311] FFN worker loop started
(Worker_TP0_EP0 pid=372076) INFO 01-31 17:41:24 [worker.py:326] FFN server loop started in worker
(Worker_TP1_EP1 pid=372081) [2026-01-31 17:41:24] INFO npu_ffn_model_runner_v1.py:230: Graph capturing finished in 9 secs, took 3.81 GiB
(Worker_TP1_EP1 pid=372081) self.dummy_run_call_cnt is 2
(Worker_TP1_EP1 pid=372081) finsh  capture ffn capture_model
(Worker_TP1_EP1 pid=372081) INFO 01-31 17:41:24 [worker.py:311] FFN worker loop started
(Worker_TP1_EP1 pid=372081) INFO 01-31 17:41:24 [worker.py:326] FFN server loop started in worker
(Worker_TP1_EP1 pid=372081) ERROR 01-31 17:41:31 [worker.py:320] FFN worker loop error: Error computing FFN: 'NoneType' object is not subscriptable
(Worker_TP1_EP1 pid=372081) Exception in thread Thread-3 (ffn_worker_loop):
(Worker_TP1_EP1 pid=372081) Traceback (most recent call last):
(Worker_TP1_EP1 pid=372081)   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 164, in execute_model
(Worker_TP1_EP1 pid=372081)     graph = acl_graph_info['graph']
(Worker_TP1_EP1 pid=372081)             ~~~~~~~~~~~~~~^^^^^^^^^
(Worker_TP1_EP1 pid=372081) TypeError: 'NoneType' object is not subscriptable
(Worker_TP1_EP1 pid=372081) 
(Worker_TP1_EP1 pid=372081) The above exception was the direct cause of the following exception:
(Worker_TP1_EP1 pid=372081) 
(Worker_TP1_EP1 pid=372081) Traceback (most recent call last):
(Worker_TP1_EP1 pid=372081)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP1_EP1 pid=372081)     self.run()
(Worker_TP1_EP1 pid=372081)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(Worker_TP1_EP1 pid=372081)     self._target(*self._args, **self._kwargs)
(Worker_TP1_EP1 pid=372081)   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 318, in ffn_worker_loop
(Worker_TP1_EP1 pid=372081)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP1_EP1 pid=372081)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(Worker_TP1_EP1 pid=372081)     return func(*args, **kwargs)
(Worker_TP1_EP1 pid=372081)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=372081)   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 173, in execute_model
(Worker_TP1_EP1 pid=372081)     raise ValueError(
(Worker_TP1_EP1 pid=372081) ValueError: Error computing FFN: 'NoneType' object is not subscriptable
(Worker_TP0_EP0 pid=372076) ERROR 01-31 17:41:31 [worker.py:320] FFN worker loop error: Error computing FFN: 'NoneType' object is not subscriptable
(Worker_TP0_EP0 pid=372076) Exception in thread Thread-4 (ffn_worker_loop):
(Worker_TP0_EP0 pid=372076) Traceback (most recent call last):
(Worker_TP0_EP0 pid=372076)   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 164, in execute_model
(Worker_TP0_EP0 pid=372076)     graph = acl_graph_info['graph']
(Worker_TP0_EP0 pid=372076)             ~~~~~~~~~~~~~~^^^^^^^^^
(Worker_TP0_EP0 pid=372076) TypeError: 'NoneType' object is not subscriptable
(Worker_TP0_EP0 pid=372076) 
(Worker_TP0_EP0 pid=372076) The above exception was the direct cause of the following exception:
(Worker_TP0_EP0 pid=372076) 
(Worker_TP0_EP0 pid=372076) Traceback (most recent call last):
(Worker_TP0_EP0 pid=372076)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP0_EP0 pid=372076)     self.run()
(Worker_TP0_EP0 pid=372076)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(Worker_TP0_EP0 pid=372076)     self._target(*self._args, **self._kwargs)
(Worker_TP0_EP0 pid=372076)   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 318, in ffn_worker_loop
(Worker_TP0_EP0 pid=372076)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP0_EP0 pid=372076)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(Worker_TP0_EP0 pid=372076)     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=372076)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=372076)   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 173, in execute_model
(Worker_TP0_EP0 pid=372076)     raise ValueError(
(Worker_TP0_EP0 pid=372076) ValueError: Error computing FFN: 'NoneType' object is not subscriptable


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
