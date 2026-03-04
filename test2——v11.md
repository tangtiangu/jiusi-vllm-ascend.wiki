(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/pa
tch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181,
in __init__
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, i
n __init__
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, i
n __init__
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv
_caches(
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^
^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, i
n _initialize_kv_caches
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory
()
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line
126, in determine_available_memory
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py
", line 75, in collective_rpc
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461,
in run_method
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils
/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py"
, line 347, in determine_available_memory
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runn
er_v1.py", line 2620, in profile_run
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     super().profile_run()
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py",
 line 4576, in profile_run
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils
/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runn
er_v1.py", line 2552, in _dummy_run
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runn
er_v1.py", line 2197, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/mo
dules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/mo
dules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_
v2.py", line 1867, in forward
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     hidden_states = self.model(input_ids, positions, intermediate_tensors
,
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/compilation/decorators.py", lin
e 372, in __call__
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     return self.forward(*args, **kwargs)
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patc
h_deepseek.py", line 52, in forward
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     hidden_states, residual = self.forward_m2n(hidden_states, residual, p
ositions, afd_metadata,
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_
v2.py", line 1603, in forward_m2n
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     print(f"ttg compute_attn_output topk_weights.shape: {topk_weights.sha
pe}, "
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tens
or.py", line 1130, in __format__
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     return object.__format__(self, format_spec)
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tens
or.py", line 590, in __repr__
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     return torch._tensor_str._str(self, tensor_contents=tensor_contents)
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tens
or_str.py", line 726, in _str
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     return _str_intern(self, tensor_contents=tensor_contents)
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tens
or_str.py", line 647, in _str_intern
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     tensor_str = _tensor_str(self, indent)
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]                  ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tens
or_str.py", line 379, in _tensor_str
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     formatter = _Formatter(get_summarized_data(self) if summarize else se
lf)
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tens
or_str.py", line 142, in __init__
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     value_str = f"{value}"
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]                 ^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tens
or.py", line 1129, in __format__
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]     return self.detach().item().__format__(format_spec)
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68] RuntimeError: operator():torch_npu/csrc/aten/common/LocalScalarDenseNpu.c
pp:47 NPU function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507014
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68] [ERROR] 2026-03-04-17:02:12 (PID:2722, Device:0, RankID:-1) ERR00100 PTA
call acl api failed
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68] [Error]: The aicore execution times out.
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]         Rectify the fault based on the error information in the ascend lo
g.
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68] EZ9999: Inner Error!
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68] EZ9999[PID: 2722] 2026-03-04-17:02:12.577.859 (EZ9999):  Kernel task happ
en error, retCode=0x25, [aicore timeout].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1555]
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]         TraceBack (most recent call last):
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]        AICORE Kernel task happen error, retCode=0x25.[FUNC:GetError][FILE
:stream.cc][LINE:1191]
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]        [AIC_INFO] after execute:args print end[FUNC:GetError][FILE:stream
.cc][LINE:1191]
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]        [AIC_INFO] after execute:mixCtx print end[FUNC:GetError][FILE:stre
am.cc][LINE:1191]
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]        Aicore kernel execute failed, device_id=4, stream_id=228, report_s
tream_id=228, task_id=324, flip_num=0, fault kernel_name=E2a_9309516320f6bc47b8d4817b3055b800_21, fault kernel info ext=none, program id=52
, hash=2294346678191134382.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]        rtStreamSynchronizeWithTimeout execute failed, reason=[aicore time
out][FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]        synchronize stream with timeout failed, runtime result = 507014[FU
NC:ReportCallError][FILE:log_inner.cpp][LINE:162]
(EngineCore_DP0 pid=2722) ERROR 03-04 17:02:12 [patch_core.py:68]
(EngineCore_DP0 pid=2722) Process EngineCore_DP0:
(EngineCore_DP0 pid=2722) Traceback (most recent call last):
(EngineCore_DP0 pid=2722)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=2722)     self.run()
(EngineCore_DP0 pid=2722)   File "/usr/local/python3.11.13/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=2722)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_cor
e
(EngineCore_DP0 pid=2722)     raise e
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_cor
e
(EngineCore_DP0 pid=2722)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=2722)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=2722)     super().__init__(
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=2722)     super().__init__(
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=2722)     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=2722)                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=2722)     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=2722)                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=2722)     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=2722)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=2722)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=2722)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=2722)     return func(*args, **kwargs)
(EngineCore_DP0 pid=2722)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_
context
(EngineCore_DP0 pid=2722)     return func(*args, **kwargs)
(EngineCore_DP0 pid=2722)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 347, in determine_available_memor
y
(EngineCore_DP0 pid=2722)     self.model_runner.profile_run()
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2620, in profile_run
(EngineCore_DP0 pid=2722)     super().profile_run()
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4576, in profile_run
(EngineCore_DP0 pid=2722)     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=2722)                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_
context
(EngineCore_DP0 pid=2722)     return func(*args, **kwargs)
(EngineCore_DP0 pid=2722)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2552, in _dummy_run
(EngineCore_DP0 pid=2722)     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=2722)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2197, in _generate_dummy
_run_hidden_states
(EngineCore_DP0 pid=2722)     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=2722)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped
_call_impl
(EngineCore_DP0 pid=2722)     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=2722)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_im
pl
(EngineCore_DP0 pid=2722)     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=2722)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1867, in forward
(EngineCore_DP0 pid=2722)     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP0 pid=2722)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm/vllm/compilation/decorators.py", line 372, in __call__
(EngineCore_DP0 pid=2722)     return self.forward(*args, **kwargs)
(EngineCore_DP0 pid=2722)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP0 pid=2722)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP0 pid=2722)                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1603, in forward_m2n
(EngineCore_DP0 pid=2722)     print(f"ttg compute_attn_output topk_weights.shape: {topk_weights.shape}, "
(EngineCore_DP0 pid=2722)           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor.py", line 1130, in __format__
(EngineCore_DP0 pid=2722)     return object.__format__(self, format_spec)
(EngineCore_DP0 pid=2722)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor.py", line 590, in __repr__
(EngineCore_DP0 pid=2722)     return torch._tensor_str._str(self, tensor_contents=tensor_contents)
(EngineCore_DP0 pid=2722)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py", line 726, in _str
(EngineCore_DP0 pid=2722)     return _str_intern(self, tensor_contents=tensor_contents)
(EngineCore_DP0 pid=2722)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py", line 647, in _str_intern
(EngineCore_DP0 pid=2722)     tensor_str = _tensor_str(self, indent)
(EngineCore_DP0 pid=2722)                  ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py", line 379, in _tensor_str
(EngineCore_DP0 pid=2722)     formatter = _Formatter(get_summarized_data(self) if summarize else self)
(EngineCore_DP0 pid=2722)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py", line 142, in __init__
(EngineCore_DP0 pid=2722)     value_str = f"{value}"
(EngineCore_DP0 pid=2722)                 ^^^^^^^^^^
(EngineCore_DP0 pid=2722)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor.py", line 1129, in __format__
(EngineCore_DP0 pid=2722)     return self.detach().item().__format__(format_spec)
(EngineCore_DP0 pid=2722)            ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=2722) RuntimeError: operator():torch_npu/csrc/aten/common/LocalScalarDenseNpu.cpp:47 NPU function error: c10_npu::acl::
AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507014
(EngineCore_DP0 pid=2722) [ERROR] 2026-03-04-17:02:12 (PID:2722, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP0 pid=2722) [Error]: The aicore execution times out.
(EngineCore_DP0 pid=2722)         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP0 pid=2722) EZ9999: Inner Error!
(EngineCore_DP0 pid=2722) EZ9999[PID: 2722] 2026-03-04-17:02:12.577.859 (EZ9999):  Kernel task happen error, retCode=0x25, [aicore timeout]
.[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1555]
(EngineCore_DP0 pid=2722)         TraceBack (most recent call last):
(EngineCore_DP0 pid=2722)        AICORE Kernel task happen error, retCode=0x25.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(EngineCore_DP0 pid=2722)        [AIC_INFO] after execute:args print end[FUNC:GetError][FILE:stream.cc][LINE:1191]
(EngineCore_DP0 pid=2722)        [AIC_INFO] after execute:mixCtx print end[FUNC:GetError][FILE:stream.cc][LINE:1191]
(EngineCore_DP0 pid=2722)        Aicore kernel execute failed, device_id=4, stream_id=228, report_stream_id=228, task_id=324, flip_num=0, f
ault kernel_name=E2a_9309516320f6bc47b8d4817b3055b800_21, fault kernel info ext=none, program id=52, hash=2294346678191134382.[FUNC:GetErro
r][FILE:stream.cc][LINE:1191]
(EngineCore_DP0 pid=2722)        rtStreamSynchronizeWithTimeout execute failed, reason=[aicore timeout][FUNC:FuncErrorReason][FILE:error_me
ssage_manage.cc][LINE:53]
(EngineCore_DP0 pid=2722)        synchronize stream with timeout failed, runtime result = 507014[FUNC:ReportCallError][FILE:log_inner.cpp][
LINE:162]
(EngineCore_DP0 pid=2722)
[rank0]:[W304 17:02:12.916381575 NPUStream.cpp:545] Warning: NPU warning, error code is 507014[Error]:
[Error]: The aicore execution times out.
        Rectify the fault based on the error information in the ascend log.
EH9999: Inner Error!
        rtDeviceSynchronizeWithTimeout execute failed, reason=[aicore timeout][FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
EH9999[PID: 2722] 2026-03-04-17:02:12.887.491 (EH9999):  wait for compute device to finish failed, runtime result = 507014.[FUNC:ReportCall
Error][FILE:log_inner.cpp][LINE:162]
        TraceBack (most recent call last):
 (function npuSynchronizeUsedDevices)
[W304 17:02:13.066433446 NPUStream.cpp:527] Warning: NPU warning, error code is 507014[Error]:
[Error]: The aicore execution times out.
        Rectify the fault based on the error information in the ascend log.
EH9999: Inner Error!
        rtDeviceSynchronizeWithTimeout execute failed, reason=[aicore timeout][FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
EH9999[PID: 2722] 2026-03-04-17:02:13.037.428 (EH9999):  wait for compute device to finish failed, runtime result = 507014.[FUNC:ReportCall
Error][FILE:log_inner.cpp][LINE:162]
        TraceBack (most recent call last):
