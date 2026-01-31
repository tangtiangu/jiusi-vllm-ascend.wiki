F侧日志：
[2026-01-31 09:16:44] INFO afd_ffn_server.py:32: Start AFD FFN Server with vllm_config: model='/home/t00791201/DeepSeek-V2-Lite', speculative_config=None, tokenizer='/home/t00791201/DeepSeek-V2-Lite', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.bfloat16, max_seq_len=4096, download_dir=None, load_format=auto, tensor_parallel_size=2, pipeline_parallel_size=1, data_parallel_size=1, disable_custom_all_reduce=True, quantization=None, enforce_eager=False, kv_cache_dtype=auto, device_config=npu, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_fallback=False, disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False), seed=0, served_model_name=/home/t00791201/DeepSeek-V2-Lite, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'level': None, 'mode': <CompilationMode.VLLM_COMPILE: 3>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'vllm_ascend.compilation.compiler_interface.AscendCompiler', 'custom_ops': ['all'], 'splitting_ops': [], 'compile_mm_encoder': False, 'compile_sizes': [], 'compile_ranges_split_points': [20], 'inductor_compile_config': {'enable_auto_functionalized_v2': False}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.FULL_DECODE_ONLY: (2, 0)>, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [20], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': True, 'fuse_act_quant': True, 'fuse_attn_quant': False, 'eliminate_noops': True, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False}, 'max_cudagraph_capture_size': 20, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False}, 'local_cache_dir': None}
WARNING 01-31 09:16:44 [multiproc_executor.py:888] Reducing Torch parallelism from 640 threads to 1 to avoid unnecessary CPU contention. Set OMP_NUM_THREADS in the external environment to tune this value as needed.
ERROR 01-31 09:16:45 [multiproc_executor.py:757] WorkerProc failed to start.
ERROR 01-31 09:16:45 [multiproc_executor.py:757] Traceback (most recent call last):
ERROR 01-31 09:16:45 [multiproc_executor.py:757]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 728, in worker_main
ERROR 01-31 09:16:45 [multiproc_executor.py:757]     worker = WorkerProc(*args, **kwargs)
ERROR 01-31 09:16:45 [multiproc_executor.py:757]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^
ERROR 01-31 09:16:45 [multiproc_executor.py:757]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 541, in __init__
ERROR 01-31 09:16:45 [multiproc_executor.py:757]     wrapper.init_worker(all_kwargs)
ERROR 01-31 09:16:45 [multiproc_executor.py:757]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/worker/worker_base.py", line 255, in init_worker
ERROR 01-31 09:16:45 [multiproc_executor.py:757]     worker_class = resolve_obj_by_qualname(
ERROR 01-31 09:16:45 [multiproc_executor.py:757]                    ^^^^^^^^^^^^^^^^^^^^^^^^
ERROR 01-31 09:16:45 [multiproc_executor.py:757]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/import_utils.py", line 122, in resolve_obj_by_qualname
ERROR 01-31 09:16:45 [multiproc_executor.py:757]     module = importlib.import_module(module_name)
ERROR 01-31 09:16:45 [multiproc_executor.py:757]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ERROR 01-31 09:16:45 [multiproc_executor.py:757]   File "/usr/local/lib/python3.11/importlib/__init__.py", line 126, in import_module
ERROR 01-31 09:16:45 [multiproc_executor.py:757]     return _bootstrap._gcd_import(name[level:], package, level)
ERROR 01-31 09:16:45 [multiproc_executor.py:757]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ERROR 01-31 09:16:45 [multiproc_executor.py:757]   File "<frozen importlib._bootstrap>", line 1204, in _gcd_import
ERROR 01-31 09:16:45 [multiproc_executor.py:757]   File "<frozen importlib._bootstrap>", line 1176, in _find_and_load
ERROR 01-31 09:16:45 [multiproc_executor.py:757]   File "<frozen importlib._bootstrap>", line 1147, in _find_and_load_unlocked
ERROR 01-31 09:16:45 [multiproc_executor.py:757]   File "<frozen importlib._bootstrap>", line 690, in _load_unlocked
ERROR 01-31 09:16:45 [multiproc_executor.py:757]   File "<frozen importlib._bootstrap_external>", line 940, in exec_module
ERROR 01-31 09:16:45 [multiproc_executor.py:757]   File "<frozen importlib._bootstrap>", line 241, in _call_with_frames_removed
ERROR 01-31 09:16:45 [multiproc_executor.py:757]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 63, in <module>
ERROR 01-31 09:16:45 [multiproc_executor.py:757]     from vllm_ascend.worker.npu_ffn_model_runner_v1 import NPUFFNModelRunner
ERROR 01-31 09:16:45 [multiproc_executor.py:757]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 26
ERROR 01-31 09:16:45 [multiproc_executor.py:757]     from vllm_ascend.worker.model_runner_v1 import NPUModelRunner, graph_capture,
ERROR 01-31 09:16:45 [multiproc_executor.py:757]                                                                                  ^
ERROR 01-31 09:16:45 [multiproc_executor.py:757] SyntaxError: trailing comma not allowed without surrounding parentheses
[2026-01-31 09:16:45] ERROR afd_ffn_server.py:47: Failed to start AFD FFN server: WorkerProc initialization failed due to an exception in a background process. See stack trace for root cause.
[2026-01-31 09:16:45] ERROR afd_ffn_server.py:77: Server error: WorkerProc initialization failed due to an exception in a background process. See stack trace for root cause.
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 91, in <module>
    main(args)
  File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 73, in main
    server.start()
  File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/afd_ffn_server.py", line 42, in start
    self.model_executor = executor_class(vllm_config=self.vllm_config)
                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 97, in __init__
    super().__init__(vllm_config)
  File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/abstract.py", line 101, in __init__
    self._init_executor()
  File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 172, in _init_executor
    self.workers = WorkerProc.wait_for_ready(unready_workers)
                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 666, in wait_for_ready
    raise e from None
Exception: WorkerProc initialization failed due to an exception in a background process. See stack trace for root cause.
[ERROR] 2026-01-31-09:16:45 (PID:264084, Device:-1, RankID:-1) ERR99999 UNKNOWN applicaiton exception

拉起命令：
ASCEND_RT_VISIBLE_DEVICES=0,1 vllm serve /home/t00791201/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"camm2nconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_attn_graph_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=2,3 python -m vllm.entrypoints.afd_ffn_server /home/t00791201/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
    --afd-config '{"afd_connector":"camm2nconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_ffn_graph_cam.log