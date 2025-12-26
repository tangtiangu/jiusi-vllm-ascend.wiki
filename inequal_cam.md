(Worker_TP2_EP2 pid=91467) INFO 12-26 15:10:01 [deepseek_v2.py:985] jcz deepseekv2 layer_idx:26 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMAFDConnector.CAMAFDConnector object at 0xffff0e2f8a10>, afd_tokens_lens=[6], num_of_stages=1) hidden_states:torch.Size([6, 2048])
(Worker_TP3_EP3 pid=91468) INFO 12-26 15:10:01 [deepseek_v2.py:985] jcz deepseekv2 layer_idx:26 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMAFDConnector.CAMAFDConnector object at 0xffff1c782890>, afd_tokens_lens=[6], num_of_stages=1) hidden_states:torch.Size([6, 2048])
(Worker_TP2_EP2 pid=91467) INFO 12-26 15:10:01 [deepseek_v2.py:986] jcz deepseekv2 layer_idx:26 start_loc:[0] start_idx:0 end_idx:6 stage_idx:0
(Worker_TP3_EP3 pid=91468) INFO 12-26 15:10:01 [deepseek_v2.py:986] jcz deepseekv2 layer_idx:26 start_loc:[0] start_idx:0 end_idx:6 stage_idx:0
(Worker_TP0_EP0 pid=91465) ttg start send_attn_output
(Worker_TP1_EP1 pid=91466) ttg start send_attn_output
(Worker_TP0_EP0 pid=91465) ttg finish send_attn_output
(Worker_TP1_EP1 pid=91466) ttg finish send_attn_output
(Worker_TP0_EP0 pid=91465) ttg start recv_ffn_output
(Worker_TP1_EP1 pid=91466) ttg start recv_ffn_output
(Worker_TP1_EP1 pid=91466) ttg finish recv_ffn_output
(Worker_TP0_EP0 pid=91465) ttg finish recv_ffn_output
(Worker_TP0_EP0 pid=91465) INFO 12-26 15:10:01 [deepseek_v2.py:985] jcz deepseekv2 layer_idx:26 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMAFDConnector.CAMAFDConnector object at 0xffff0d6a8950>, afd_tokens_lens=[6], num_of_stages=1) hidden_states:torch.Size([6, 2048])
(Worker_TP1_EP1 pid=91466) INFO 12-26 15:10:01 [deepseek_v2.py:985] jcz deepseekv2 layer_idx:26 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMAFDConnector.CAMAFDConnector object at 0xffff28820e10>, afd_tokens_lens=[6], num_of_stages=1) hidden_states:torch.Size([6, 2048])
(Worker_TP0_EP0 pid=91465) INFO 12-26 15:10:01 [deepseek_v2.py:986] jcz deepseekv2 layer_idx:26 start_loc:[0] start_idx:0 end_idx:6 stage_idx:0
(Worker_TP1_EP1 pid=91466) INFO 12-26 15:10:01 [deepseek_v2.py:986] jcz deepseekv2 layer_idx:26 start_loc:[0] start_idx:0 end_idx:6 stage_idx:0
(Worker_TP3_EP3 pid=91468) ttg start send_attn_output
(Worker_TP2_EP2 pid=91467) ttg start send_attn_output
(Worker_TP3_EP3 pid=91468) ttg finish send_attn_output
(Worker_TP3_EP3 pid=91468) ttg start recv_ffn_output
(Worker_TP3_EP3 pid=91468) ttg finish recv_ffn_output
(Worker_TP2_EP2 pid=91467) ttg finish send_attn_output
(Worker_TP2_EP2 pid=91467) ttg start recv_ffn_output
(Worker_TP2_EP2 pid=91467) ttg finish recv_ffn_output
(Worker_TP0_EP0 pid=91465) ttg start send_attn_output
(Worker_TP1_EP1 pid=91466) ttg start send_attn_output
(Worker_TP1_EP1 pid=91466) ttg finish send_attn_output
(Worker_TP0_EP0 pid=91465) ttg finish send_attn_output
(Worker_TP1_EP1 pid=91466) ttg start recv_ffn_output
(Worker_TP0_EP0 pid=91465) ttg start recv_ffn_output
(Worker_TP1_EP1 pid=91466) ttg finish recv_ffn_output
(Worker_TP0_EP0 pid=91465) ttg finish recv_ffn_output
(Worker_TP2_EP2 pid=91467) INFO 12-26 15:10:01 [model_runner_v1.py:1269] enable_dbo= False
(Worker_TP0_EP0 pid=91465) INFO 12-26 15:10:01 [model_runner_v1.py:1269] enable_dbo= False
(Worker_TP1_EP1 pid=91466) INFO 12-26 15:10:01 [model_runner_v1.py:1269] enable_dbo= False
(Worker_TP3_EP3 pid=91468) INFO 12-26 15:10:01 [model_runner_v1.py:1269] enable_dbo= False
(Worker_TP3_EP3 pid=91468) ubatch_slices is None
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677] WorkerProc hit an exception.
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677] Traceback (most recent call last):
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 672, in worker_busy_loop
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     output = func(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 339, in execute_model
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     output = self.model_runner.execute_model(scheduler_output,
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return func(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2094, in execute_model
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states = self._generate_process_reqs_hidden_states(
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1625, in _generate_process_reqs_hidden_states
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states = self.model(
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                     ^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1751, in _wrapped_call_impl
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._call_impl(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1762, in _call_impl
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return forward_call(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1234, in forward
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/compilation/decorators.py", line 225, in __call__
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self.forward(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1080, in forward
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 976, in forward_m2n
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states, residual = layer(positions, hidden_states, residual)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1751, in _wrapped_call_impl
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._call_impl(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1762, in _call_impl
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return forward_call(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 785, in forward
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states = self.self_attn(
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                     ^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1751, in _wrapped_call_impl
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._call_impl(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1762, in _call_impl
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return forward_call(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/models/deepseek_v2.py", line 249, in forward
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self.mla_attn(positions, hidden_states, kv_cache, attn_metadata)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1751, in _wrapped_call_impl
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._call_impl(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1762, in _call_impl
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return forward_call(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/models/layers/mla.py", line 140, in forward
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     torch.ops.vllm.mla_forward(hidden_states, need_gather_q_kv, output,
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1158, in __call__
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._op(*args, **(kwargs or {}))
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/models/layers/mla.py", line 159, in mla_forward
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     self.mla_attn.impl.forward(self.mla_attn.layer_name, hidden_states,
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/attention/mla_v1.py", line 1063, in forward
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     output_decode = self._forward_decode(decode_preprocess_res.ql_nope,
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/attention/mla_v1.py", line 941, in _forward_decode
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     attn_output, _ = torch_npu.npu_fused_infer_attention_score(
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1158, in __call__
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._op(*args, **(kwargs or {}))
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677] RuntimeError: npu_fused_infer_attention_score_symint:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:208 NPU function error: call aclnnFusedInferAttentionScoreV3 failed, error code is 561002
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677] [ERROR] 2025-12-26-15:10:01 (PID:91468, Device:3, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677] EZ9999: Inner Error!
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677] EZ9999: [PID: 91468] 2025-12-26-15:10:01.667.537 numHeads / numKvHeads = 4, In Non-Quantification scenario, MLA only support {8, 16, 32, 64, 128}.[FUNC:CheckMlaAttrs][FILE:incre_flash_attention_tiling_check.cc][LINE:1318]
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]         TraceBack (most recent call last):
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]        FusedInferAttentionScore do tiling failed, ret is -1.
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677] 
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677] Traceback (most recent call last):
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 672, in worker_busy_loop
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     output = func(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 339, in execute_model
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     output = self.model_runner.execute_model(scheduler_output,
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return func(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2094, in execute_model
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states = self._generate_process_reqs_hidden_states(
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1625, in _generate_process_reqs_hidden_states
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states = self.model(
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                     ^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1751, in _wrapped_call_impl
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._call_impl(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1762, in _call_impl
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return forward_call(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1234, in forward
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/compilation/decorators.py", line 225, in __call__
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self.forward(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1080, in forward
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 976, in forward_m2n
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states, residual = layer(positions, hidden_states, residual)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1751, in _wrapped_call_impl
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._call_impl(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1762, in _call_impl
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return forward_call(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 785, in forward
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states = self.self_attn(
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                     ^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1751, in _wrapped_call_impl
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._call_impl(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1762, in _call_impl
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return forward_call(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/models/deepseek_v2.py", line 249, in forward
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self.mla_attn(positions, hidden_states, kv_cache, attn_metadata)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1751, in _wrapped_call_impl
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._call_impl(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1762, in _call_impl
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return forward_call(*args, **kwargs)
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/models/layers/mla.py", line 140, in forward
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     torch.ops.vllm.mla_forward(hidden_states, need_gather_q_kv, output,
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1158, in __call__
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._op(*args, **(kwargs or {}))
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/models/layers/mla.py", line 159, in mla_forward
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     self.mla_attn.impl.forward(self.mla_attn.layer_name, hidden_states,
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/attention/mla_v1.py", line 1063, in forward
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     output_decode = self._forward_decode(decode_preprocess_res.ql_nope,
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/attention/mla_v1.py", line 941, in _forward_decode
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     attn_output, _ = torch_npu.npu_fused_infer_attention_score(
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1158, in __call__
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._op(*args, **(kwargs or {}))
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677] RuntimeError: npu_fused_infer_attention_score_symint:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:208 NPU function error: call aclnnFusedInferAttentionScoreV3 failed, error code is 561002
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677] [ERROR] 2025-12-26-15:10:01 (PID:91468, Device:3, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677] EZ9999: Inner Error!
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677] EZ9999: [PID: 91468] 2025-12-26-15:10:01.667.537 numHeads / numKvHeads = 4, In Non-Quantification scenario, MLA only support {8, 16, 32, 64, 128}.[FUNC:CheckMlaAttrs][FILE:incre_flash_attention_tiling_check.cc][LINE:1318]
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]         TraceBack (most recent call last):
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]        FusedInferAttentionScore do tiling failed, ret is -1.
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677]        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677] 
(Worker_TP3_EP3 pid=91468) ERROR 12-26 15:10:01 [multiproc_executor.py:677] 
(Worker_TP2_EP2 pid=91467) ubatch_slices is None
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677] WorkerProc hit an exception.
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677] Traceback (most recent call last):
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/multiproc_executor.py", line 672, in worker_busy_loop
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     output = func(*args, **kwargs)
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 339, in execute_model
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     output = self.model_runner.execute_model(scheduler_output,
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return func(*args, **kwargs)
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2094, in execute_model
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states = self._generate_process_reqs_hidden_states(
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1625, in _generate_process_reqs_hidden_states
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states = self.model(
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                     ^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1751, in _wrapped_call_impl
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._call_impl(*args, **kwargs)
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1762, in _call_impl
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return forward_call(*args, **kwargs)
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1234, in forward
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/compilation/decorators.py", line 225, in __call__
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self.forward(*args, **kwargs)
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1080, in forward
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata)
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 976, in forward_m2n
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states, residual = layer(positions, hidden_states, residual)
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1751, in _wrapped_call_impl
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._call_impl(*args, **kwargs)
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1762, in _call_impl
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return forward_call(*args, **kwargs)
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 785, in forward
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     hidden_states = self.self_attn(
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                     ^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1751, in _wrapped_call_impl
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._call_impl(*args, **kwargs)
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1762, in _call_impl
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return forward_call(*args, **kwargs)
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/models/deepseek_v2.py", line 249, in forward
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self.mla_attn(positions, hidden_states, kv_cache, attn_metadata)
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1751, in _wrapped_call_impl
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._call_impl(*args, **kwargs)
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1762, in _call_impl
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return forward_call(*args, **kwargs)
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/models/layers/mla.py", line 140, in forward
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     torch.ops.vllm.mla_forward(hidden_states, need_gather_q_kv, output,
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1158, in __call__
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._op(*args, **(kwargs or {}))
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/models/layers/mla.py", line 159, in mla_forward
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     self.mla_attn.impl.forward(self.mla_attn.layer_name, hidden_states,
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/attention/mla_v1.py", line 1063, in forward
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     output_decode = self._forward_decode(decode_preprocess_res.ql_nope,
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/attention/mla_v1.py", line 941, in _forward_decode
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     attn_output, _ = torch_npu.npu_fused_infer_attention_score(
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1158, in __call__
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]     return self._op(*args, **(kwargs or {}))
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677] RuntimeError: npu_fused_infer_attention_score_symint:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:208 NPU function error: call aclnnFusedInferAttentionScoreV3 failed, error code is 561002
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677] [ERROR] 2025-12-26-15:10:01 (PID:91467, Device:2, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677] EZ9999: Inner Error!
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677] EZ9999: [PID: 91467] 2025-12-26-15:10:01.669.761 numHeads / numKvHeads = 4, In Non-Quantification scenario, MLA only support {8, 16, 32, 64, 128}.[FUNC:CheckMlaAttrs][FILE:incre_flash_attention_tiling_check.cc][LINE:1318]
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]         TraceBack (most recent call last):
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]        FusedInferAttentionScore do tiling failed, ret is -1.
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP2_EP2 pid=91467) ERROR 12-26 15:10:01 [multiproc_executor.py:677]        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed