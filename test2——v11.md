(EngineCore_DP0 pid=18409) INFO 03-18 14:30:42 [model_runner_v1.py:2287] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=18410) INFO 03-18 14:30:42 [model_runner_v1.py:2564] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=18410) INFO 03-18 14:30:42 [model_runner_v1.py:2287] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=18410) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP1 pid=18410) INFO 03-18 14:30:46 [model_runner_v1.py:2594] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), 1: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP0 pid=18409) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP0 pid=18409) INFO 03-18 14:30:46 [model_runner_v1.py:2594] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), 1: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP0 pid=18409) INFO 03-18 14:30:49 [backends.py:643] Using cache directory: /root/.cache/vllm/torch_compile_cache/a4c3497544/rank_0_0/backbone for vLLM's torch.compile
(EngineCore_DP0 pid=18409) INFO 03-18 14:30:49 [backends.py:703] Dynamo bytecode transform time: 2.46 s
(EngineCore_DP1 pid=18410) INFO 03-18 14:30:49 [backends.py:643] Using cache directory: /root/.cache/vllm/torch_compile_cache/a4c3497544/rank_0_1/backbone for vLLM's torch.compile
(EngineCore_DP1 pid=18410) INFO 03-18 14:30:49 [backends.py:703] Dynamo bytecode transform time: 2.53 s
(EngineCore_DP0 pid=18409) INFO 03-18 14:30:54 [backends.py:278] Compiling a graph for compile range (1, 20) takes 4.18 s
(EngineCore_DP0 pid=18409) INFO 03-18 14:30:54 [monitor.py:34] torch.compile takes 6.64 s in total
(EngineCore_DP0 pid=18409) Exception in thread Thread-2 (_ubatch_thread):
(EngineCore_DP0 pid=18409) Traceback (most recent call last):
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=18409)     self.run()
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=18409)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=18409)     return func(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 195, in _ubatch_thread
(EngineCore_DP0 pid=18409)     model_output = model(
(EngineCore_DP0 pid=18409)                    ^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 526, in __call__
(EngineCore_DP0 pid=18409)     output = TorchCompileWithNoGuardsWrapper.__call__(self, *args, **kwargs)
(EngineCore_DP0 pid=18409)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 218, in __call__
(EngineCore_DP0 pid=18409)     return self._call_with_optional_nvtx_range(
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 109, in _call_with_optional_nvtx_range
(EngineCore_DP0 pid=18409)     return callable_fn(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 736, in compile_wrapper
(EngineCore_DP0 pid=18409)     return fn(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 11, in forward
(EngineCore_DP0 pid=18409)     def forward(
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 929, in _fn
(EngineCore_DP0 pid=18409)     return fn(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/caching.py", line 54, in __call__
(EngineCore_DP0 pid=18409)     return self.optimized_call(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/graph_module.py", line 848, in call_wrapped
(EngineCore_DP0 pid=18409)     return self._wrapped_call(self, *args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/graph_module.py", line 424, in __call__
(EngineCore_DP0 pid=18409)     raise e
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/graph_module.py", line 411, in __call__
(EngineCore_DP0 pid=18409)     return super(self.cls, obj).__call__(*args, **kwargs)  # type: ignore[misc]
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=18409)     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=18409)     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "<eval_with_key>.10", line 90, in forward
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/piecewise_backend.py", line 178, in __call__
(EngineCore_DP0 pid=18409)     return range_entry.runnable(*args)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_inductor/compile_fx.py", line 2474, in wrapper
(EngineCore_DP0 pid=18409)     return pytree.tree_unflatten(compiled_fn(*args, **kwargs), spec)
(EngineCore_DP0 pid=18409)                                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 929, in _fn
(EngineCore_DP0 pid=18409)     return fn(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_functorch/aot_autograd.py", line 1241, in forward
(EngineCore_DP0 pid=18409)     return compiled_fn(full_args)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_functorch/_aot_autograd/runtime_wrappers.py", line 384, in runtime_wrapper
(EngineCore_DP0 pid=18409) Exception in thread Thread-3 (_ubatch_thread):
    all_outs = call_func_at_runtime_with_args(
(EngineCore_DP0 pid=18409) Traceback (most recent call last):
(EngineCore_DP0 pid=18409)                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_functorch/_aot_autograd/utils.py", line 126, in call_func_at_runtime_with_args
(EngineCore_DP0 pid=18409)     out = normalize_as_list(f(args))
(EngineCore_DP0 pid=18409)                             ^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_functorch/_aot_autograd/runtime_wrappers.py", line 750, in inner_fn
(EngineCore_DP0 pid=18409)     self.run()
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=18409)     outs = compiled_fn(args)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_functorch/_aot_autograd/runtime_wrappers.py", line 556, in wrapper
(EngineCore_DP0 pid=18409)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=18409)     return compiled_fn(runtime_args)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_functorch/_aot_autograd/utils.py", line 100, in g
(EngineCore_DP0 pid=18409)     return f(*args)
(EngineCore_DP0 pid=18409)            ^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/graph_module.py", line 848, in call_wrapped
(EngineCore_DP0 pid=18409)     return func(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 195, in _ubatch_thread
(EngineCore_DP0 pid=18409)     return self._wrapped_call(self, *args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/graph_module.py", line 424, in __call__
(EngineCore_DP0 pid=18409)     model_output = model(
(EngineCore_DP0 pid=18409)                    ^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 526, in __call__
(EngineCore_DP0 pid=18409)     raise e
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/graph_module.py", line 411, in __call__
(EngineCore_DP0 pid=18409)     output = TorchCompileWithNoGuardsWrapper.__call__(self, *args, **kwargs)
(EngineCore_DP0 pid=18409)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 223, in __call__
(EngineCore_DP0 pid=18409)     return super(self.cls, obj).__call__(*args, **kwargs)  # type: ignore[misc]
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=18409)     return self._call_with_optional_nvtx_range(
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 109, in _call_with_optional_nvtx_range
(EngineCore_DP0 pid=18409)     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=18409)     return callable_fn(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 11, in forward
(EngineCore_DP0 pid=18409)     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "<eval_with_key>.13 from /usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py:1301 in wrapped", line 57, in forward
(EngineCore_DP0 pid=18409)     def forward(
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 929, in _fn
(EngineCore_DP0 pid=18409)     return fn(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/caching.py", line 54, in __call__
(EngineCore_DP0 pid=18409)     return self.optimized_call(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/graph_module.py", line 848, in call_wrapped
(EngineCore_DP0 pid=18409)     return self._wrapped_call(self, *args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/graph_module.py", line 424, in __call__
(EngineCore_DP0 pid=18409)     raise e
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/graph_module.py", line 411, in __call__
(EngineCore_DP0 pid=18409)     return super(self.cls, obj).__call__(*args, **kwargs)  # type: ignore[misc]
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=18409)     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=18409)     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "<eval_with_key>.10", line 90, in forward
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 829, in __call__
(EngineCore_DP0 pid=18409)     return self._op(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 634, in cam_send_attn_output_impl
(EngineCore_DP0 pid=18409)     handle_out = torch.ops.umdk_cam_op_lib.a2e(x=hidden_states, expert_ids=topk_idx,
(EngineCore_DP0 pid=18409)                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/piecewise_backend.py", line 178, in __call__
(EngineCore_DP0 pid=18409)     return range_entry.runnable(*args)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_inductor/compile_fx.py", line 2474, in wrapper
(EngineCore_DP0 pid=18409)     return self._op(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) RuntimeError: call aclnnA2e failed, detail:[PID: 18409] 2026-03-18-14:30:54.994.342 AclNN_Parameter_Error(EZ1001): Io input dtype or format is not supported, get io input info is x(DT_BFLOAT16, ND) expertIds(DT_INT32, ND) scales(DT_BFLOAT16, ND) expandXOut(DT_BFLOAT16, ND) simulateExpertIdsOut(DT_INT32, ND) simulateExpertScalesOut(DT_FLOAT, ND) attenBatchSizeOut(DT_INT32, ND) xActiveMaskOut(DT_BOOL, ND) but supported list is:
(EngineCore_DP0 pid=18409)         TraceBack (most recent call last):
(EngineCore_DP0 pid=18409)         SupportInfo[0] x(DT_BFLOAT16, ND) expertIds(DT_INT32, ND) scales(DT_FLOAT, ND) expandXOut(DT_BFLOAT16, ND) simulateExpertIdsOut(DT_INT32, ND) simulateExpertScalesOut(DT_FLOAT, ND) attenBatchSizeOut(DT_INT32, ND) xActiveMaskOut(DT_BOOL, ND) 
(EngineCore_DP0 pid=18409)         SupportInfo[1] x(DT_BFLOAT16, ND) expertIds(DT_INT32, ND) scales(DT_FLOAT, ND) expandXOut(DT_INT8, ND) simulateExpertIdsOut(DT_INT32, ND) simulateExpertScalesOut(DT_FLOAT, ND) attenBatchSizeOut(DT_INT32, ND) xActiveMaskOut(DT_BOOL, ND) 
(EngineCore_DP0 pid=18409)         SupportInfo[2] x(DT_FLOAT16, ND) expertIds(DT_INT32, ND) scales(DT_FLOAT, ND) expandXOut(DT_FLOAT16, ND) simulateExpertIdsOut(DT_INT32, ND) simulateExpertScalesOut(DT_FLOAT, ND) attenBatchSizeOut(DT_INT32, ND) xActiveMaskOut(DT_BOOL, ND) 
(EngineCore_DP0 pid=18409)         SupportInfo[3] x(DT_FLOAT16, ND) expertIds(DT_INT32, ND) scales(DT_FLOAT, ND) expandXOut(DT_INT8, ND) simulateExpertIdsOut(DT_INT32, ND) simulateExpertScalesOut(DT_FLOAT, ND) attenBatchSizeOut(DT_INT32, ND) xActiveMaskOut(DT_BOOL, ND) 
(EngineCore_DP0 pid=18409)         Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(EngineCore_DP0 pid=18409)         Check NnopbaseExecutorMatchCache(executor) failed
(EngineCore_DP0 pid=18409)         Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(EngineCore_DP0 pid=18409) 
(EngineCore_DP0 pid=18409)     return pytree.tree_unflatten(compiled_fn(*args, **kwargs), spec)
(EngineCore_DP0 pid=18409)                                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 929, in _fn
(EngineCore_DP0 pid=18409)     return fn(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_functorch/aot_autograd.py", line 1241, in forward
(EngineCore_DP0 pid=18409)     return compiled_fn(full_args)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_functorch/_aot_autograd/runtime_wrappers.py", line 384, in runtime_wrapper
(EngineCore_DP0 pid=18409)     all_outs = call_func_at_runtime_with_args(
(EngineCore_DP0 pid=18409)                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_functorch/_aot_autograd/utils.py", line 126, in call_func_at_runtime_with_args
(EngineCore_DP0 pid=18409)     out = normalize_as_list(f(args))
(EngineCore_DP0 pid=18409)                             ^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_functorch/_aot_autograd/runtime_wrappers.py", line 750, in inner_fn
(EngineCore_DP0 pid=18409)     outs = compiled_fn(args)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_functorch/_aot_autograd/runtime_wrappers.py", line 556, in wrapper
(EngineCore_DP0 pid=18409)     return compiled_fn(runtime_args)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_functorch/_aot_autograd/utils.py", line 100, in g
(EngineCore_DP0 pid=18409)     return f(*args)
(EngineCore_DP0 pid=18409)            ^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/graph_module.py", line 848, in call_wrapped
(EngineCore_DP0 pid=18409)     return self._wrapped_call(self, *args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/graph_module.py", line 424, in __call__
(EngineCore_DP0 pid=18409)     raise e
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/graph_module.py", line 411, in __call__
(EngineCore_DP0 pid=18409)     return super(self.cls, obj).__call__(*args, **kwargs)  # type: ignore[misc]
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=18409)     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=18409)     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "<eval_with_key>.13 from /usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py:1301 in wrapped", line 57, in forward
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 829, in __call__
(EngineCore_DP0 pid=18409)     return self._op(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 634, in cam_send_attn_output_impl
(EngineCore_DP0 pid=18409)     handle_out = torch.ops.umdk_cam_op_lib.a2e(x=hidden_states, expert_ids=topk_idx,
(EngineCore_DP0 pid=18409)                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(EngineCore_DP0 pid=18409)     return self._op(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) RuntimeError: call aclnnA2e failed, detail:[PID: 18409] 2026-03-18-14:30:55.000.880 AclNN_Parameter_Error(EZ1001): Io input dtype or format is not supported, get io input info is x(DT_BFLOAT16, ND) expertIds(DT_INT32, ND) scales(DT_BFLOAT16, ND) expandXOut(DT_BFLOAT16, ND) simulateExpertIdsOut(DT_INT32, ND) simulateExpertScalesOut(DT_FLOAT, ND) attenBatchSizeOut(DT_INT32, ND) xActiveMaskOut(DT_BOOL, ND) but supported list is:
(EngineCore_DP0 pid=18409)         TraceBack (most recent call last):
(EngineCore_DP0 pid=18409)         SupportInfo[0] x(DT_BFLOAT16, ND) expertIds(DT_INT32, ND) scales(DT_FLOAT, ND) expandXOut(DT_BFLOAT16, ND) simulateExpertIdsOut(DT_INT32, ND) simulateExpertScalesOut(DT_FLOAT, ND) attenBatchSizeOut(DT_INT32, ND) xActiveMaskOut(DT_BOOL, ND) 
(EngineCore_DP0 pid=18409)         SupportInfo[1] x(DT_BFLOAT16, ND) expertIds(DT_INT32, ND) scales(DT_FLOAT, ND) expandXOut(DT_INT8, ND) simulateExpertIdsOut(DT_INT32, ND) simulateExpertScalesOut(DT_FLOAT, ND) attenBatchSizeOut(DT_INT32, ND) xActiveMaskOut(DT_BOOL, ND) 
(EngineCore_DP0 pid=18409)         SupportInfo[2] x(DT_FLOAT16, ND) expertIds(DT_INT32, ND) scales(DT_FLOAT, ND) expandXOut(DT_FLOAT16, ND) simulateExpertIdsOut(DT_INT32, ND) simulateExpertScalesOut(DT_FLOAT, ND) attenBatchSizeOut(DT_INT32, ND) xActiveMaskOut(DT_BOOL, ND) 
(EngineCore_DP0 pid=18409)         SupportInfo[3] x(DT_FLOAT16, ND) expertIds(DT_INT32, ND) scales(DT_FLOAT, ND) expandXOut(DT_INT8, ND) simulateExpertIdsOut(DT_INT32, ND) simulateExpertScalesOut(DT_FLOAT, ND) attenBatchSizeOut(DT_INT32, ND) xActiveMaskOut(DT_BOOL, ND) 
(EngineCore_DP0 pid=18409)         Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(EngineCore_DP0 pid=18409)         Check NnopbaseExecutorMatchCache(executor) failed
(EngineCore_DP0 pid=18409)         Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(EngineCore_DP0 pid=18409) 
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 341, in determine_available_memory
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2664, in profile_run
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     super().profile_run()
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4577, in profile_run
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2596, in _dummy_run
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2239, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     return func(*args, **kwds)
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 446, in __call__
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     return self._run_ubatches(ubatch_metadata, self.model)
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     return func(*args, **kwds)
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 226, in _run_ubatches
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]     result = torch.cat(sorted_results, dim=0)
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409) ERROR 03-18 14:30:55 [patch_core.py:68] RuntimeError: torch.cat(): expected a non-empty list of Tensors
(EngineCore_DP0 pid=18409) Process EngineCore_DP0:
(EngineCore_DP0 pid=18409) Traceback (most recent call last):
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=18409)     self.run()
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=18409)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP0 pid=18409)     raise e
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=18409)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=18409)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=18409)     super().__init__(
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=18409)     super().__init__(
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=18409)     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=18409)                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=18409)     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=18409)                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=18409)     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=18409)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=18409)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=18409)     return func(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=18409)     return func(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 341, in determine_available_memory
(EngineCore_DP0 pid=18409)     self.model_runner.profile_run()
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2664, in profile_run
(EngineCore_DP0 pid=18409)     super().profile_run()
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4577, in profile_run
(EngineCore_DP0 pid=18409)     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=18409)                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=18409)     return func(*args, **kwargs)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2596, in _dummy_run
(EngineCore_DP0 pid=18409)     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=18409)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2239, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=18409)     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=18409)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore_DP0 pid=18409)     return func(*args, **kwds)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 446, in __call__
(EngineCore_DP0 pid=18409)     return self._run_ubatches(ubatch_metadata, self.model)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/usr/local/python3.11.14/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore_DP0 pid=18409)     return func(*args, **kwds)
(EngineCore_DP0 pid=18409)            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=18409)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 226, in _run_ubatches
(EngineCore_DP0 pid=18409)     result = torch.cat(sorted_results, dim=0)
(EngineCore_DP0 pid=18409)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^