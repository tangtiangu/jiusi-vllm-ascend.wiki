(EngineCore_DP0 pid=181504) INFO 01-30 10:04:53 [default_loader.py:308] Loading weights took 0.48 seconds
(EngineCore_DP1 pid=181505) INFO 01-30 10:04:53 [default_loader.py:308] Loading weights took 0.47 seconds
(EngineCore_DP0 pid=181504) INFO 01-30 10:04:53 [model_runner_v1.py:2551] Loading model weights took 1.7700 GB
(EngineCore_DP1 pid=181505) INFO 01-30 10:04:53 [model_runner_v1.py:2551] Loading model weights took 1.7700 GB
(EngineCore_DP1 pid=181505) INFO 01-30 10:04:54 [model_runner_v1.py:2314] dummy_run: should_ubatch is False, ubatch_slices: None
(EngineCore_DP0 pid=181504) INFO 01-30 10:04:54 [model_runner_v1.py:2314] dummy_run: should_ubatch is False, ubatch_slices: None
(EngineCore_DP1 pid=181505) INFO 01-30 10:04:54 [model_runner_v1.py:2317] afd_connector.rank in dummy_run is 3
(EngineCore_DP0 pid=181504) INFO 01-30 10:04:54 [model_runner_v1.py:2317] afd_connector.rank in dummy_run is 2
(EngineCore_DP1 pid=181505) INFO 01-30 10:04:58 [model_runner_v1.py:2319] afd_connector.rank in dummy_run is 3, should_ubatch in dummy_run  is False
(EngineCore_DP1 pid=181505) INFO 01-30 10:04:58 [model_runner_v1.py:2440] num_tokens is 20,num_tokens_across_dp is None
(EngineCore_DP0 pid=181504) INFO 01-30 10:04:58 [model_runner_v1.py:2319] afd_connector.rank in dummy_run is 2, should_ubatch in dummy_run  is False
(EngineCore_DP0 pid=181504) INFO 01-30 10:04:58 [model_runner_v1.py:2440] num_tokens is 20,num_tokens_across_dp is None
(EngineCore_DP0 pid=181504) INFO 01-30 10:04:59 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=181505) INFO 01-30 10:04:59 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=181504) INFO 01-30 10:04:59 [deepseek_v2.py:1612] forward_m2n layer id: 1 stage_idx: 0, start exec send_attn_output
****************GetOpApiLibHandler****************
name:libcust_opapi.so
handler:0xaaaaefd0f970
****************GetOpApiLibHandler****************
name:libopapi.so
handler:0xaaaabeae03f0
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 347, in determine_available_memory
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2523, in profile_run
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     super().profile_run()
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 4576, in profile_run
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2455, in _dummy_run
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2126, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1861, in forward
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/decorators.py", line 372, in __call__
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     return self.forward(*args, **kwargs)
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1614, in forward_m2n
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     [hidden_states, send_attn_handle] = afd_connector.send_attn_output(
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 261, in send_attn_output
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     return cam_send_attn_output_impl(hidden_states, topk_weights, topk_idx,
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 465, in cam_send_attn_output_impl
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     handle_out = torch.ops.umdk_cam_op_lib.cam_a2e(expandX=hidden_states, expertIds=topk_idx,
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]     return self._op(*args, **kwargs)
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=181504) ERROR 01-30 10:04:59 [patch_core.py:68] RuntimeError: aclnnA2e or aclnnA2eGetWorkspaceSize not in libopapi.so, or libopapi.sonot found.

F侧日志：
(Worker_TP0_EP0 pid=181988) cam send_ffn_output success ,layer id is 23,ubatch_idx is 0
(Worker_TP0_EP0 pid=181988) camm2nconnector recv_attn_output success ,layer id is 24, ubatch_idx is 0
(Worker_TP1_EP1 pid=181993) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(Worker_TP1_EP1 pid=181993) camm2nconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0
(Worker_TP0_EP0 pid=181988) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(Worker_TP1_EP1 pid=181993) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(Worker_TP0_EP0 pid=181988) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(Worker_TP0_EP0 pid=181988) camm2nconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0
(Worker_TP0_EP0 pid=181988) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0

手动测试：
root@ttg_cam_v13:/home/z30071871/ttg/sources/vllm-ascend# python
Python 3.11.10 (main, Jun 27 2025, 20:51:50) [GCC 11.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import ctypes
>>> 
>>> # 尝试加载库
>>> try:
...     lib = ctypes.CDLL('libcust_opapi.so')
...     print("库加载成功")
...     
...     # 检查符号是否存在
...     try:
...         func = getattr(lib, 'aclnnA2e')
...         print("aclnnA2e 符号存在")
...     except AttributeError:
...         print("aclnnA2e 符号不存在")
...         
... except OSError as e:
...     print(f"库加载失败: {e}")
... 
库加载成功
aclnnA2e 符号存在

启动命令：
ASCEND_RT_VISIBLE_DEVICES=0,1 vllm serve /home/t00791201/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --enforce-eager \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"camm2nconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=2,3 python -m vllm.entrypoints.afd_ffn_server /home/t00791201/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
    --afd-config '{"afd_connector":"camm2nconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_ffn_eager_cam.log