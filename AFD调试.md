A侧日志：
turedTraceback>, bool, bool, bool, pybind11::name, pybind11::scope, pybind11::sibling, pybind11::arg_v, pybind11::arg_v, pybind11::arg_v>(std::shared_ptr<torch::CapturedTraceback> (*&)(bool, bool, bool), std::shared_ptr<torch::CapturedTraceback> (*)(bool, bool, bool), pybind11::name const&, pybind11::scope const&, pybind11::sibling const&, pybind11::arg_v const&, pybind11::arg_v const&, pybind11::arg_v const&)::{lambda(pybind11::detail::function_call&)#1}::operator()(pybind11::detail::function_call&) const
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0]   File "??", line 0, in torch::CapturedTraceback::gather(bool, bool, bool)
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0]   File "??", line 0, in torch::unwind::unwind()
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0] 
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0] 
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0] User stack:
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0]     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1624, in forward_m2n
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0]     layer.compute_attn_output(positions, hidden_states, residual)
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1424, in compute_attn_output
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0]     topk_weights, topk_ids = afd_connector.select_experts(
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 218, in select_experts
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0]     return select_experts(
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/experts_selector.py", line 76, in select_experts
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0]     topk_weights, topk_ids = _select_experts_with_fusion_ops(
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/experts_selector.py", line 242, in _select_experts_with_fusion_ops
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0]     topk_weights, topk_ids, _ = torch.ops._C_ascend.moe_gating_top_k(
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.581000 467580 site-packages/torch/_guards.py:362] [0/0] 
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.587000 467580 site-packages/torch/_guards.py:364] [0/0] Created at:
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.587000 467580 site-packages/torch/_guards.py:364] [0/0]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 730, in transform
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.587000 467580 site-packages/torch/_guards.py:364] [0/0]     tracer = InstructionTranslator(
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.587000 467580 site-packages/torch/_guards.py:364] [0/0]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 3325, in __init__
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.587000 467580 site-packages/torch/_guards.py:364] [0/0]     output=OutputGraph(
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.587000 467580 site-packages/torch/_guards.py:364] [0/0]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/output_graph.py", line 445, in __init__
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.587000 467580 site-packages/torch/_guards.py:364] [0/0]     self.init_ambient_guards()
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.587000 467580 site-packages/torch/_guards.py:364] [0/0]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/output_graph.py", line 613, in init_ambient_guards
(EngineCore_DP1 pid=467580) [rank1]:E0317 11:40:13.587000 467580 site-packages/torch/_guards.py:364] [0/0]     self.guards.add(ShapeEnvSource().make_guard(GuardBuilder.SHAPE_ENV))
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 340, in determine_available_memory
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2665, in profile_run
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     super().profile_run()
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4577, in profile_run
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2597, in _dummy_run
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2239, in _generate_dummy_run_hidden_states
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/compilation/acl_graph.py", line 114, in __call__
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     return self.runnable(*args, **kwargs)
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     return self._call_impl(*args, **kwargs)
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     return forward_call(*args, **kwargs)
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1883, in forward
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 526, in __call__
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     output = TorchCompileWithNoGuardsWrapper.__call__(self, *args, **kwargs)
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 218, in __call__
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     return self._call_with_optional_nvtx_range(
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/wrapper.py", line 109, in _call_with_optional_nvtx_range
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     return callable_fn(*args, **kwargs)
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 736, in compile_wrapper
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     return fn(*args, **kwargs)
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 1495, in __call__
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     return self._torchdynamo_orig_callable(
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 629, in __call__
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     return _compile(
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]            ^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 1111, in _compile
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     guarded_code = compile_inner(code, one_graph, hooks, transform)
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_utils_internal.py", line 97, in wrapper_function
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     return function(*args, **kwargs)
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 793, in compile_inner
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     return _compile_inner(code, one_graph, hooks, transform)
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 942, in _compile_inner
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     check_fn = CheckFunctionManager(
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]                ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/guards.py", line 2798, in __init__
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     builder, guard_manager = self.build_guards(
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]                              ^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/guards.py", line 3056, in build_guards
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     guard.create(builder)
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_guards.py", line 360, in create
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     return self.create_fn(builder, self)
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/guards.py", line 2110, in SHAPE_ENV
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     python_code_parts, verbose_code_parts = _get_code_parts(
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]                                             ^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_dynamo/guards.py", line 2084, in _get_code_parts
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     return output_graph.shape_env.produce_guards_verbose(
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 5932, in produce_guards_verbose
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]     raise ConstraintViolationError(
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68] torch.fx.experimental.symbolic_shapes.ConstraintViolationError: Constraints violated (L['input_ids'].size()[0])! For more information, run with TORCH_LOGS="+dynamic".
(EngineCore_DP1 pid=467580) ERROR 03-17 11:40:13 [patch_core.py:68]   - You marked L['input_ids'].size()[0] as dynamic but your code specialized it to be a constant (20). If you're using mark_dynamic, either remove it or use maybe_mark_dynamic. If you're using Dim.DYNAMIC, replace it with either Dim.STATIC or Dim.AUTO.