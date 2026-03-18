EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     return self.dispatch(func, types, args, kwargs)
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_subclasses/fake_tensor.py", line 2058, in dispatch
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     return self._cached_dispatch_impl(func, types, args, kwargs)
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_subclasses/fake_tensor.py", line 1487, in _cached_dispatch_impl
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     output = self._dispatch_impl(func, types, args, kwargs)
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_subclasses/fake_tensor.py", line 2717, in _dispatch_impl
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     r = func(*args, **kwargs)
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_ops.py", line 829, in __call__
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     return self._op(*args, **kwargs)
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_stats.py", line 28, in wrapper
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     return fn(*args, **kwargs)
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_subclasses/fake_tensor.py", line 827, in __torch_dispatch__
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     return handler(args)
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_subclasses/fake_tensor.py", line 3132, in <lambda>
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     torch.ops.aten.size.default: lambda args: tuple(
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_subclasses/fake_tensor.py", line 3133, in <genexpr>
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     int(s) for s in cast(Tensor, args[0]).size()
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/__init__.py", line 435, in __int__
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     return self.node.int_()
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/sym_node.py", line 468, in int_
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     return self.guard_int("", 0)  # NB: uses Python backtrace
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/sym_node.py", line 518, in guard_int
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     r = self.evaluate()
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/sym_node.py", line 512, in evaluate
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     return self.shape_env.evaluate_sym_node(self, size_oblivious)
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 7223, in evaluate_sym_node
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     return self.evaluate_expr(
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 7323, in evaluate_expr
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     return self._inner_evaluate_expr(
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/recording.py", line 272, in wrapper
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     return retlog(fn(*args, **kwargs))
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 7346, in _inner_evaluate_expr
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     return self._evaluate_expr(
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 7615, in _evaluate_expr
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     self._maybe_guard_rel(g)
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 6868, in _maybe_guard_rel
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     self._refine_ranges(expr)
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 7819, in _refine_ranges
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     self._set_replacement(
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 6768, in _set_replacement
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     CapturedTraceback.extract(cpp=True)
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_traceback.py", line 212, in extract
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     torch._C._profiler.gather_traceback(python=True, script=script, cpp=cpp),
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68] 
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68] 
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68] User stack:
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1623, in forward_m2n
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     layer.compute_attn_output(positions, hidden_states, residual)
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1424, in compute_attn_output
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     topk_weights, topk_ids = afd_connector.select_experts(
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 218, in select_experts
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     return select_experts(
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/experts_selector.py", line 76, in select_experts
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     topk_weights, topk_ids = _select_experts_with_fusion_ops(
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/experts_selector.py", line 242, in _select_experts_with_fusion_ops
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68]     topk_weights, topk_ids, _ = torch.ops._C_ascend.moe_gating_top_k(
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68] 
(EngineCore_DP1 pid=19015) ERROR 03-18 15:06:06 [patch_core.py:68] 
(EngineCore_DP1 pid=19015) Process EngineCore_DP1:
(EngineCore_DP1 pid=19015) Traceback (most recent call last):
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP1 pid=19015)     self.run()
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP1 pid=19015)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP1 pid=19015)     raise e
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=19015)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=19015)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=19015)     super().__init__(
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=19015)     super().__init__(
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP1 pid=19015)     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP1 pid=19015)                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP1 pid=19015)     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP1 pid=19015)                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP1 pid=19015)     return self.collective_rpc("determine_available_memory")
(EngineCore_DP1 pid=19015)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP1 pid=19015)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP1 pid=19015)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP1 pid=19015)     return func(*args, **kwargs)
(EngineCore_DP1 pid=19015)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=19015)     return func(*args, **kwargs)
(EngineCore_DP1 pid=19015)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 340, in determine_available_memory
(EngineCore_DP1 pid=19015)     self.model_runner.profile_run()
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2665, in profile_run
(EngineCore_DP1 pid=19015)     super().profile_run()
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4577, in profile_run
(EngineCore_DP1 pid=19015)     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP1 pid=19015)                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=19015)     return func(*args, **kwargs)
(EngineCore_DP1 pid=19015)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2597, in _dummy_run
(EngineCore_DP1 pid=19015)     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP1 pid=19015)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2239, in _generate_dummy_run_hidden_states
(EngineCore_DP1 pid=19015)     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP1 pid=19015)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/compilation/acl_graph.py", line 114, in __call__
(EngineCore_DP1 pid=19015)     return self.runnable(*args, **kwargs)
(EngineCore_DP1 pid=19015)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP1 pid=19015)     return self._call_impl(*args, **kwargs)
(EngineCore_DP1 pid=19015)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP1 pid=19015)     return forward_call(*args, **kwargs)
(EngineCore_DP1 pid=19015)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1882, in forward
(EngineCore_DP1 pid=19015)     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP1 pid=19015)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 526, in __call__
(EngineCore_DP1 pid=19015)     output = TorchCompileWithNoGuardsWrapper.__call__(self, *args, **kwargs)
(EngineCore_DP1 pid=19015)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 218, in __call__
(EngineCore_DP1 pid=19015)     return self._call_with_optional_nvtx_range(
(EngineCore_DP1 pid=19015)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 109, in _call_with_optional_nvtx_range
(EngineCore_DP1 pid=19015)     return callable_fn(*args, **kwargs)
(EngineCore_DP1 pid=19015)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 736, in compile_wrapper
(EngineCore_DP1 pid=19015)     return fn(*args, **kwargs)
(EngineCore_DP1 pid=19015)            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 1495, in __call__
(EngineCore_DP1 pid=19015)     return self._torchdynamo_orig_callable(
(EngineCore_DP1 pid=19015)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 629, in __call__
(EngineCore_DP1 pid=19015)     return _compile(
(EngineCore_DP1 pid=19015)            ^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 1111, in _compile
(EngineCore_DP1 pid=19015)     guarded_code = compile_inner(code, one_graph, hooks, transform)
(EngineCore_DP1 pid=19015)                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_utils_internal.py", line 97, in wrapper_function
(EngineCore_DP1 pid=19015)     return function(*args, **kwargs)
(EngineCore_DP1 pid=19015)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 793, in compile_inner
(EngineCore_DP1 pid=19015)     return _compile_inner(code, one_graph, hooks, transform)
(EngineCore_DP1 pid=19015)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 942, in _compile_inner
(EngineCore_DP1 pid=19015)     check_fn = CheckFunctionManager(
(EngineCore_DP1 pid=19015)                ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/guards.py", line 2798, in __init__
(EngineCore_DP1 pid=19015)     builder, guard_manager = self.build_guards(
(EngineCore_DP1 pid=19015)                              ^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/guards.py", line 3056, in build_guards
(EngineCore_DP1 pid=19015)     guard.create(builder)
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_guards.py", line 360, in create
(EngineCore_DP1 pid=19015)     return self.create_fn(builder, self)
(EngineCore_DP1 pid=19015)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/guards.py", line 2110, in SHAPE_ENV
(EngineCore_DP1 pid=19015)     python_code_parts, verbose_code_parts = _get_code_parts(
(EngineCore_DP1 pid=19015)                                             ^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_dynamo/guards.py", line 2084, in _get_code_parts
(EngineCore_DP1 pid=19015)     return output_graph.shape_env.produce_guards_verbose(
(EngineCore_DP1 pid=19015)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=19015)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 5932, in produce_guards_verbose
(EngineCore_DP1 pid=19015)     raise ConstraintViolationError(
(EngineCore_DP1 pid=19015) torch.fx.experimental.symbolic_shapes.ConstraintViolationError: Constraints violated (L['input_ids'].size()[0])! For more information, run with TORCH_LOGS="+dynamic".
(EngineCore_DP1 pid=19015)   - You marked L['input_ids'].size()[0] as dynamic but your code specialized it to be a constant (20). If you're using mark_dynamic, either remove it or use maybe_mark_dynamic. If you're using Dim.DYNAMIC, replace it with either Dim.STATIC or Dim.AUTO.

启动命令;
ASCEND_RT_VISIBLE_DEVICES=2,3 vllm serve /home/j00586476/DSV2LiteWeight \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --max-model-len 4096 \
	--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
	--additional-config '{"enable_force_load_balance": "True"}' \
    --afd-config '{"afd_connector":"camp2pconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29555"}' |& tee /home/ttg_p2p/log/attn_p2p.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=4,5 vllm serve /home/j00586476/DSV2LiteWeight \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
	--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
	--additional-config '{"enable_force_load_balance": "True"}' \
    --afd-config '{"afd_connector":"camp2pconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29555"}' |& tee /home/ttg_p2p/log/ffn_p2p.log
	
