A侧日志：
(EngineCore_DP0 pid=268415) 
(EngineCore_DP0 pid=268415) INFO 01-31 09:28:55 [default_loader.py:308] Loading weights took 0.48 seconds
(EngineCore_DP0 pid=268415) INFO 01-31 09:28:56 [model_runner_v1.py:2762] Loading model weights took 1.7700 GB
(EngineCore_DP0 pid=268415) INFO 01-31 09:28:56 [model_runner_v1.py:2525] dummy_run: should_ubatch is False, ubatch_slices: None
(EngineCore_DP0 pid=268415) INFO 01-31 09:28:56 [model_runner_v1.py:2528] afd_connector.rank in dummy_run is 1
(EngineCore_DP0 pid=268415) INFO 01-31 09:29:03 [model_runner_v1.py:2530] afd_connector.rank in dummy_run is 1, should_ubatch in dummy_run  is False
(EngineCore_DP0 pid=268415) INFO 01-31 09:29:03 [model_runner_v1.py:2651] num_tokens is 20,num_tokens_across_dp is None
(EngineCore_DP0 pid=268415) /usr/local/lib/python3.11/site-packages/torch/_ops.py:829: UserWarning: record_context_cpp is not support on non-linux non-x86_64 platforms (Triggered internally at /pytorch/torch/csrc/profiler/unwind/unwind.cpp:11.)
(EngineCore_DP0 pid=268415)   return self._op(*args, **kwargs)
(EngineCore_DP0 pid=268415) INFO 01-31 09:29:04 [backends.py:643] Using cache directory: /root/.cache/vllm/torch_compile_cache/8de36deb5b/rank_0_0/backbone for vLLM's torch.compile
(EngineCore_DP0 pid=268415) INFO 01-31 09:29:04 [backends.py:703] Dynamo bytecode transform time: 1.48 s
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0] Error while creating guard:
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0] Name: ''
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     Source: shape_env
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     Create Function: SHAPE_ENV
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     Guard Types: None
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     Code List: None
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     Object Weakref: None
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     Guarded Class Weakref: None
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0] Traceback (most recent call last):
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_guards.py", line 360, in create
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self.create_fn(builder, self)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/guards.py", line 2110, in SHAPE_ENV
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     python_code_parts, verbose_code_parts = _get_code_parts(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]                                             ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/guards.py", line 2084, in _get_code_parts
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return output_graph.shape_env.produce_guards_verbose(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 5932, in produce_guards_verbose
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     raise ConstraintViolationError(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0] torch.fx.experimental.symbolic_shapes.ConstraintViolationError: Constraints violated (L['input_ids'].size()[0])! For more information, run with TORCH_LOGS="+dynamic".
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   - You marked L['input_ids'].size()[0] as dynamic but your code specialized it to be a constant (20). If you're using mark_dynamic, either remove it or use maybe_mark_dynamic. If you're using Dim.DYNAMIC, replace it with either Dim.STATIC or Dim.AUTO.
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0] 
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0] Framework stack:
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "<string>", line 1, in <module>
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/multiprocessing/spawn.py", line 122, in spawn_main
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     exitcode = _main(fd, parent_sentinel)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/multiprocessing/spawn.py", line 135, in _main
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self._bootstrap(parent_sentinel)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.run()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 59, in run_engine_core
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     engine_core = EngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     super().__init__(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return func(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return func(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 347, in determine_available_memory
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.model_runner.profile_run()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2734, in profile_run
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     super().profile_run()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 4576, in profile_run
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return func(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2666, in _dummy_run
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2142, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/compilation/acl_graph.py", line 113, in __call__
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self.runnable(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1861, in forward
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/decorators.py", line 526, in __call__
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     output = TorchCompileWithNoGuardsWrapper.__call__(self, *args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/wrapper.py", line 218, in __call__
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self._call_with_optional_nvtx_range(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/wrapper.py", line 109, in _call_with_optional_nvtx_range
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return callable_fn(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 736, in compile_wrapper
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return fn(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 1495, in __call__
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self._torchdynamo_orig_callable(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 629, in __call__
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return _compile(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 1111, in _compile
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     guarded_code = compile_inner(code, one_graph, hooks, transform)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_utils_internal.py", line 97, in wrapper_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return function(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 793, in compile_inner
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return _compile_inner(code, one_graph, hooks, transform)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 832, in _compile_inner
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     out_code = transform_code_object(code, transform)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/bytecode_transformation.py", line 1424, in transform_code_object
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     transformations(instructions, code_options)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 267, in _fn
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return fn(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 753, in transform
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     tracer.run()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 3497, in run
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     super().run()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1363, in run
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     while self.step():
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1267, in step
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.dispatch_table[inst.opcode](self, inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 834, in wrapper
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return inner_fn(self, inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 2910, in CALL
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self._call(inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 2904, in _call
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.call_function(fn, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1193, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.push(fn.call_function(self, args, kwargs))  # type: ignore[arg-type]
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/functions.py", line 1055, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return super().call_function(tx, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/functions.py", line 529, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return super().call_function(tx, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/functions.py", line 293, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return tx.inline_user_function_return(self, [*self.self_args(), *args], kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1210, in inline_user_function_return
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return InliningInstructionTranslator.inline_call(self, fn, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 3698, in inline_call
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return tracer.inline_call_()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/decorators.py", line 475, in patched_inline_call
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return inline_call(self_)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 3901, in inline_call_
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.run()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1363, in run
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     while self.step():
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1267, in step
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.dispatch_table[inst.opcode](self, inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 834, in wrapper
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return inner_fn(self, inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 2910, in CALL
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self._call(inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site