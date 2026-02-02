A侧日志：
(EngineCore_DP0 pid=36041) INFO 02-02 20:30:45 [kv_cache_utils.py:1296] Maximum concurrency for 4,096 tokens per request: 376.50x
Capturing CUDA graphs (decode, FULL):   0%|          | 0/1 [00:00<?, ?it/s](EngineCore_DP0 pid=36041) INFO 02-02 20:30:50 [model_runner_v1.py:2244] ttg _sync_batch_across_dp num_tokens_after_padding: tensor([20, 20], dtype=torch.int32), min_num_tokens: 20, max_num_tokens: 20
(EngineCore_DP1 pid=36042) INFO 02-02 20:30:50 [model_runner_v1.py:2244] ttg _sync_batch_across_dp num_tokens_after_padding: tensor([20, 20], dtype=torch.int32), min_num_tokens: 20, max_num_tokens: 20
(EngineCore_DP0 pid=36041) INFO 02-02 20:30:50 [model_runner_v1.py:3512] ttg check_enable_ubatch should_attempt_ubatching: True, moe_comm_type: MoECommType.MC2
(EngineCore_DP1 pid=36042) INFO 02-02 20:30:50 [model_runner_v1.py:3512] ttg check_enable_ubatch should_attempt_ubatching: True, moe_comm_type: MoECommType.MC2
(EngineCore_DP1 pid=36042) INFO 02-02 20:30:50 [model_runner_v1.py:2311] ttg determine_batch_execution_and_padding num_tokens_padded: 20, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=36041) INFO 02-02 20:30:50 [model_runner_v1.py:2311] ttg determine_batch_execution_and_padding num_tokens_padded: 20, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=36042) INFO 02-02 20:30:50 [model_runner_v1.py:2530] dummy_run: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=36042) INFO 02-02 20:30:50 [model_runner_v1.py:2533] afd_connector.rank in dummy_run is 3
(EngineCore_DP0 pid=36041) INFO 02-02 20:30:50 [model_runner_v1.py:2530] dummy_run: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=36041) INFO 02-02 20:30:50 [model_runner_v1.py:2533] afd_connector.rank in dummy_run is 2
(EngineCore_DP1 pid=36042) INFO 02-02 20:30:50 [model_runner_v1.py:2535] afd_connector.rank in dummy_run is 3, should_ubatch in dummy_run  is True
(EngineCore_DP0 pid=36041) INFO 02-02 20:30:50 [model_runner_v1.py:2535] afd_connector.rank in dummy_run is 2, should_ubatch in dummy_run  is True
Capturing CUDA graphs (decode, FULL):   0%|          | 0/1 [00:00<?, ?it/s]
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3563, in _torch_cuda_wrapper
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     yield
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3458, in capture_model
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     super().capture_model()
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4665, in capture_model
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     self._capture_cudagraphs(
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4743, in _capture_cudagraphs
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     self._dummy_run(
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2573, in _dummy_run
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     attn_metadata = self._build_dummy_attn_metadata(
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2122, in _build_dummy_attn_metadata
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     ).build_for_graph_capture(
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]       ^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68] TypeError: AscendMLAMetadataBuilder.build_for_graph_capture() takes from 2 to 3 positional arguments but 4 were given
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68] 
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68] During handling of the above exception, another exception occurred:
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68] 
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 260, in _initialize_kv_caches
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     self.model_executor.initialize_from_config(kv_cache_configs)
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 116, in initialize_from_config
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     self.collective_rpc("compile_or_warm_up_model")
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 490, in compile_or_warm_up_model
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     self.model_runner.capture_model()
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3456, in capture_model
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     with _torch_cuda_wrapper(), _replace_gpu_model_runner_function_wrapper(
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/contextlib.py", line 158, in __exit__
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     self.gen.throw(typ, value, traceback)
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3572, in _torch_cuda_wrapper
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68]     raise RuntimeError(f"NPUModelRunner init failed, error is {e}")
(EngineCore_DP1 pid=36042) ERROR 02-02 20:30:50 [patch_core.py:68] RuntimeError: NPUModelRunner init failed, error is AscendMLAMetadataBuilder.build_for_graph_capture() takes from 2 to 3 positional arguments but 4 were given
(EngineCore_DP1 pid=36042) Process EngineCore_DP1:
(EngineCore_DP1 pid=36042) Traceback (most recent call last):
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3563, in _torch_cuda_wrapper
(EngineCore_DP1 pid=36042)     yield
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3458, in capture_model
(EngineCore_DP1 pid=36042)     super().capture_model()
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4665, in capture_model
(EngineCore_DP1 pid=36042)     self._capture_cudagraphs(
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4743, in _capture_cudagraphs
(EngineCore_DP1 pid=36042)     self._dummy_run(
(EngineCore_DP1 pid=36042)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=36042)     return func(*args, **kwargs)
(EngineCore_DP1 pid=36042)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2573, in _dummy_run
(EngineCore_DP1 pid=36042)     attn_metadata = self._build_dummy_attn_metadata(
(EngineCore_DP1 pid=36042)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2122, in _build_dummy_attn_metadata
(EngineCore_DP1 pid=36042)     ).build_for_graph_capture(
(EngineCore_DP1 pid=36042)       ^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=36042) TypeError: AscendMLAMetadataBuilder.build_for_graph_capture() takes from 2 to 3 positional arguments but 4 were given
(EngineCore_DP1 pid=36042) 
(EngineCore_DP1 pid=36042) During handling of the above exception, another exception occurred:
(EngineCore_DP1 pid=36042) 
(EngineCore_DP1 pid=36042) Traceback (most recent call last):
(EngineCore_DP1 pid=36042)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP1 pid=36042)     self.run()
(EngineCore_DP1 pid=36042)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP1 pid=36042)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP1 pid=36042)     raise e
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=36042)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=36042)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=36042)     super().__init__(
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=36042)     super().__init__(
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP1 pid=36042)     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP1 pid=36042)                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 260, in _initialize_kv_caches
(EngineCore_DP1 pid=36042)     self.model_executor.initialize_from_config(kv_cache_configs)
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 116, in initialize_from_config
(EngineCore_DP1 pid=36042)     self.collective_rpc("compile_or_warm_up_model")
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP1 pid=36042)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP1 pid=36042)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP1 pid=36042)     return func(*args, **kwargs)
(EngineCore_DP1 pid=36042)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 490, in compile_or_warm_up_model
(EngineCore_DP1 pid=36042)     self.model_runner.capture_model()
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3456, in capture_model
(EngineCore_DP1 pid=36042)     with _torch_cuda_wrapper(), _replace_gpu_model_runner_function_wrapper(
(EngineCore_DP1 pid=36042)   File "/usr/local/python3.11.13/lib/python3.11/contextlib.py", line 158, in __exit__
(EngineCore_DP1 pid=36042)     self.gen.throw(typ, value, traceback)
(EngineCore_DP1 pid=36042)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 3572, in _torch_cuda_wrapper
(EngineCore_DP1 pid=36042)     raise RuntimeError(f"NPUModelRunner init failed, error is {e}")
(EngineCore_DP1 pid=36042) RuntimeError: NPUModelRunner init failed, error is AscendMLAMetadataBuilder.build_for_graph_capture() takes from 2 to 3 positional arguments but 4 were given



拉起脚本：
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