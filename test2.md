[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_higher_order_ops/auto_functionalize.py", line 401, in __call__
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return super().__call__(_mutable_op, **kwargs)
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 524, in __call__
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return wrapper()
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 520, in wrapper
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return self.dispatch(
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 380, in dispatch
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return kernel(*args, **kwargs)
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_higher_order_ops/auto_functionalize.py", line 856, in auto_functionalized_v2_dense
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     out = call_op(
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]           ^^^^^^^^
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_higher_order_ops/utils.py", line 1017, in call_op
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return op(*args, **kwargs)
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 829, in __call__
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return self._op(*args, **kwargs)
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/ops/mla.py", line 164, in mla_forward
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     self.mla_attn.impl.forward(self.mla_attn.layer_name, hidden_states,
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/attention/mla_v1.py", line 1536, in forward
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     output[...] = self.o_proj(o_proj_input,
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     ~~~~~~^^^^^
[0;36m(EngineCore_DP0 pid=353714)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70] RuntimeError: The expanded size of the tensor (20) must match the existing size (15) at non-singleton dimension 0.  Target sizes: [20, 2048].  Tensor sizes: [15, 2048]
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [async_llm.py:538] AsyncLLM output_handler failed.
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [async_llm.py:538] Traceback (most recent call last):
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [async_llm.py:538]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 490, in output_handler
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [async_llm.py:538]     outputs = await engine_core.get_output_async()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [async_llm.py:538]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [async_llm.py:538]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core_client.py", line 895, in get_output_async
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [async_llm.py:538]     raise self._format_exception(outputs) from None
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [async_llm.py:538] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] Error in completion stream generator.
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] Traceback (most recent call last):
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]                             ^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/output_processor.py", line 70, in get
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise output
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 490, in output_handler
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     outputs = await engine_core.get_output_async()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core_client.py", line 895, in get_output_async
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise self._format_exception(outputs) from None
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] Error in completion stream generator.
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] Traceback (most recent call last):
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]                             ^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/output_processor.py", line 70, in get
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise output
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]                             ^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/output_processor.py", line 70, in get
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise output
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 490, in output_handler
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     outputs = await engine_core.get_output_async()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core_client.py", line 895, in get_output_async
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise self._format_exception(outputs) from None
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70] EngineCore encountered a fatal error.
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70] Traceback (most recent call last):
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 61, in run_engine_core
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     engine_core.run_busy_loop()
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 1286, in run_busy_loop
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     executed = self._process_engine_step()
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 940, in _process_engine_step
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     outputs, model_executed = self.step_fn()
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]                               ^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 355, in step
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     model_output = future.result()
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]                    ^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/concurrent/futures/_base.py", line 449, in result
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return self.__get_result()
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/concurrent/futures/_base.py", line 401, in __get_result
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     raise self._exception
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 79, in collective_rpc
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     result = run_method(self.driver_worker, method, args, kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/serial_utils.py", line 461, in run_method
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return func(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/worker/worker_base.py", line 369, in execute_model
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return self.worker.execute_model(scheduler_output, *args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 410, in execute_model
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     output = self.model_runner.execute_model(scheduler_output,
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return func(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1632, in execute_model
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     hidden_states = self._generate_process_reqs_hidden_states(
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1212, in _generate_process_reqs_hidden_states
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     hidden_states = self.model(input_ids=input_ids,
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/compilation/acl_graph.py", line 113, in __call__
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return self.runnable(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return self._call_impl(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return forward_call(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1849, in forward
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/decorators.py", line 439, in __call__
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return TorchCompileWithNoGuardsWrapper.__call__(self, *args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/wrapper.py", line 223, in __call__
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return self._call_with_optional_nvtx_range(
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/wrapper.py", line 109, in _call_with_optional_nvtx_range
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return callable_fn(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 11, in forward
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     def forward(
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 929, in _fn
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return fn(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/caching.py", line 54, in __call__
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return self.optimized_call(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/fx/graph_module.py", line 848, in call_wrapped
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return self._wrapped_call(self, *args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/fx/graph_module.py", line 424, in __call__
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     raise e
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/fx/graph_module.py", line 411, in __call__
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return super(self.cls, obj).__call__(*args, **kwargs)  # type: ignore[misc]
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return self._call_impl(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return forward_call(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "<eval_with_key>.2", line 88, in forward
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     submod_0 = self.submod_0(l_input_ids_, s72, l_self_modules_embed_tokens_parameters_weight_, l_self_modules_layers_modules_0_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_0_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_1_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_1_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_1_modules_gate_parameters_weight_, l_self_modules_layers_modules_2_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_2_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_2_modules_gate_parameters_weight_, l_self_modules_layers_modules_3_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_3_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_3_modules_gate_parameters_weight_, l_self_modules_layers_modules_4_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_4_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_4_modules_gate_parameters_weight_, l_self_modules_layers_modules_5_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_5_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_5_modules_gate_parameters_weight_, l_self_modules_layers_modules_6_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_6_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_6_modules_gate_parameters_weight_, l_self_modules_layers_modules_7_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_7_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_7_modules_gate_parameters_weight_, l_self_modules_layers_modules_8_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_8_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_8_modules_gate_parameters_weight_, l_self_modules_layers_modules_9_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_9_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_9_modules_gate_parameters_weight_, l_self_modules_layers_modules_10_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_10_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_10_modules_gate_parameters_weight_, l_self_modules_layers_modules_11_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_11_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_11_modules_gate_parameters_weight_, l_self_modules_layers_modules_12_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_12_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_12_modules_gate_parameters_weight_, l_self_modules_layers_modules_13_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_13_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_13_modules_gate_parameters_weight_, l_self_modules_layers_modules_14_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_14_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_14_modules_gate_parameters_weight_, l_self_modules_layers_modules_15_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_15_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_15_modules_gate_parameters_weight_, l_self_modules_layers_modules_16_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_16_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_16_modules_gate_parameters_weight_, l_self_modules_layers_modules_17_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_17_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_17_modules_gate_parameters_weight_, l_self_modules_layers_modules_18_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_18_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_18_modules_gate_parameters_weight_, l_self_modules_layers_modules_19_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_19_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_19_modules_gate_parameters_weight_, l_self_modules_layers_modules_20_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_20_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_20_modules_gate_parameters_weight_, l_self_modules_layers_modules_21_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_21_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_21_modules_gate_parameters_weight_, l_self_modules_layers_modules_22_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_22_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_22_modules_gate_parameters_weight_, l_self_modules_layers_modules_23_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_23_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_23_modules_gate_parameters_weight_, l_self_modules_layers_modules_24_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_24_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_24_modules_gate_parameters_weight_, l_self_modules_layers_modules_25_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_25_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_25_modules_gate_parameters_weight_, l_self_modules_layers_modules_26_modules_input_layernorm_parameters_weight_, l_self_modules_layers_modules_26_modules_post_attention_layernorm_parameters_weight_, l_self_modules_layers_modules_26_modules_gate_parameters_weight_, l_self_modules_norm_parameters_weight_);  l_input_ids_ = l_self_modules_embed_tokens_parameters_weight_ = l_self_modules_layers_modules_0_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_0_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_1_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_1_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_1_modules_gate_parameters_weight_ = l_self_modules_layers_modules_2_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_2_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_2_modules_gate_parameters_weight_ = l_self_modules_layers_modules_3_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_3_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_3_modules_gate_parameters_weight_ = l_self_modules_layers_modules_4_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_4_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_4_modules_gate_parameters_weight_ = l_self_modules_layers_modules_5_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_5_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_5_modules_gate_parameters_weight_ = l_self_modules_layers_modules_6_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_6_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_6_modules_gate_parameters_weight_ = l_self_modules_layers_modules_7_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_7_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_7_modules_gate_parameters_weight_ = l_self_modules_layers_modules_8_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_8_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_8_modules_gate_parameters_weight_ = l_self_modules_layers_modules_9_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_9_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_9_modules_gate_parameters_weight_ = l_self_modules_layers_modules_10_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_10_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_10_modules_gate_parameters_weight_ = l_self_modules_layers_modules_11_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_11_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_11_modules_gate_parameters_weight_ = l_self_modules_layers_modules_12_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_12_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_12_modules_gate_parameters_weight_ = l_self_modules_layers_modules_13_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_13_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_13_modules_gate_parameters_weight_ = l_self_modules_layers_modules_14_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_14_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_14_modules_gate_parameters_weight_ = l_self_modules_layers_modules_15_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_15_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_15_modules_gate_parameters_weight_ = l_self_modules_layers_modules_16_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_16_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_16_modules_gate_parameters_weight_ = l_self_modules_layers_modules_17_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_17_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_17_modules_gate_parameters_weight_ = l_self_modules_layers_modules_18_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_18_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_18_modules_gate_parameters_weight_ = l_self_modules_layers_modules_19_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_19_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_19_modules_gate_parameters_weight_ = l_self_modules_layers_modules_20_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_20_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_20_modules_gate_parameters_weight_ = l_self_modules_layers_modules_21_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_21_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_21_modules_gate_parameters_weight_ = l_self_modules_layers_modules_22_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_22_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_22_modules_gate_parameters_weight_ = l_self_modules_layers_modules_23_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_23_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_23_modules_gate_parameters_weight_ = l_self_modules_layers_modules_24_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_24_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_24_modules_gate_parameters_weight_ = l_self_modules_layers_modules_25_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_25_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_25_modules_gate_parameters_weight_ = l_self_modules_layers_modules_26_modules_input_layernorm_parameters_weight_ = l_self_modules_layers_modules_26_modules_post_attention_layernorm_parameters_weight_ = l_self_modules_layers_modules_26_modules_gate_parameters_weight_ = l_self_modules_norm_parameters_weight_ = None
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/piecewise_backend.py", line 178, in __call__
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return range_entry.runnable(*args)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_inductor/compile_fx.py", line 2474, in wrapper
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return pytree.tree_unflatten(compiled_fn(*args, **kwargs), spec)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]                                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 929, in _fn
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return fn(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_functorch/aot_autograd.py", line 1241, in forward
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return compiled_fn(full_args)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_functorch/_aot_autograd/runtime_wrappers.py", line 384, in runtime_wrapper
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     all_outs = call_func_at_runtime_with_args(
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_functorch/_aot_autograd/utils.py", line 126, in call_func_at_runtime_with_args
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     out = normalize_as_list(f(args))
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]                             ^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_functorch/_aot_autograd/runtime_wrappers.py", line 750, in inner_fn
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     outs = compiled_fn(args)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_functorch/_aot_autograd/runtime_wrappers.py", line 556, in wrapper
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return compiled_fn(runtime_args)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_functorch/_aot_autograd/utils.py", line 100, in g
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return f(*args)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/fx/graph_module.py", line 848, in call_wrapped
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return self._wrapped_call(self, *args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/fx/graph_module.py", line 424, in __call__
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     raise e
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/fx/graph_module.py", line 411, in __call__
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return super(self.cls, obj).__call__(*args, **kwargs)  # type: ignore[misc]
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return self._call_impl(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return forward_call(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "<eval_with_key>.5 from /usr/local/lib/python3.11/site-packages/torch/fx/experimental/proxy_tensor.py:1301 in wrapped", line 12, in forward
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     auto_functionalized_v2 = torch.ops.higher_order.auto_functionalized_v2(torch.ops.vllm.mla_forward.default, hidden_states = getitem, need_gather_q_kv = False, layer_name = 'model.layers.0.self_attn', _output_base_index = 0, _output_alias = True, _all_bases = [empty]);  getitem = empty = None
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]                              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_higher_order_ops/auto_functionalize.py", line 401, in __call__
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return super().__call__(_mutable_op, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 524, in __call__
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return wrapper()
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 520, in wrapper
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return self.dispatch(
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 380, in dispatch
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return kernel(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_higher_order_ops/auto_functionalize.py", line 856, in auto_functionalized_v2_dense
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     out = call_op(
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]           ^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_higher_order_ops/utils.py", line 1017, in call_op
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return op(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 829, in __call__
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     return self._op(*args, **kwargs)
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/ops/mla.py", line 164, in mla_forward
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     self.mla_attn.impl.forward(self.mla_attn.layer_name, hidden_states,
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/attention/mla_v1.py", line 1536, in forward
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     output[...] = self.o_proj(o_proj_input,
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70]     ~~~~~~^^^^^
[0;36m(EngineCore_DP1 pid=353715)[0;0m ERROR 01-31 16:57:45 [patch_core.py:70] RuntimeError: The expanded size of the tensor (20) must match the existing size (15) at non-singleton dimension 0.  Target sizes: [20, 2048].  Tensor sizes: [15, 2048]
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] Error in completion stream generator.
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] Traceback (most recent call last):
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]                             ^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/output_processor.py", line 70, in get
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise output
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]                             ^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/output_processor.py", line 70, in get
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise output
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]                             ^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/output_processor.py", line 70, in get
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise output
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 490, in output_handler
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     outputs = await engine_core.get_output_async()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core_client.py", line 895, in get_output_async
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise self._format_exception(outputs) from None
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] Error in completion stream generator.
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] Traceback (most recent call last):
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]                             ^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/output_processor.py", line 70, in get
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise output
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]                             ^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/output_processor.py", line 70, in get
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise output
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]                             ^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/output_processor.py", line 70, in get
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise output
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]                             ^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/output_processor.py", line 70, in get
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise output
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 490, in output_handler
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     outputs = await engine_core.get_output_async()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core_client.py", line 895, in get_output_async
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise self._format_exception(outputs) from None
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] Error in completion stream generator.
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] Traceback (most recent call last):
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]                             ^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/output_processor.py", line 70, in get
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise output
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]                             ^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/output_processor.py", line 70, in get
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise output
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]                             ^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/output_processor.py", line 70, in get
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise output
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]                             ^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/output_processor.py", line 70, in get
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise output
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]                             ^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/output_processor.py", line 70, in get
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise output
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 490, in output_handler
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     outputs = await engine_core.get_output_async()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core_client.py", line 895, in get_output_async
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise self._format_exception(outputs) from None
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] Error in completion stream generator.
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513] Traceback (most recent call last):
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     out = q.get_nowait() or await q.get()
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]                             ^^^^^^^^^^^^^
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/output_processor.py", line 70, in get
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     raise output
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_completion.py", line 352, in completion_stream_generator
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for prompt_idx, res in result_generator:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File "/home/z30071871/ttg/sources/vllm/vllm/utils/async_utils.py", line 278, in merge_async_iterators
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]     async for item in iterators[0]:
[0;36m(APIServer pid=353507)[0;0m ERROR 01-31 16:57:45 [serving_completion.py:513]   File_cam.log