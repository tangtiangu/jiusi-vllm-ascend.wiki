"/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 436, in generate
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


启动命令：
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
    --afd-config '{"afd_connector":"camm2nconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_ffn_graph