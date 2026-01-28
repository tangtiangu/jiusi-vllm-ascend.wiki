B侧部分日志：
(Worker_TP0_EP0 pid=88391) INFO 01-28 16:47:27 [default_loader.py:308] Loading weights took 3.85 seconds
(Worker_TP0_EP0 pid=88391) INFO 01-28 16:47:27 [model_runner_v1.py:2551] Loading model weights took 14.6993 GB
(Worker_TP1_EP1 pid=88396) INFO 01-28 16:47:27 [model_runner_v1.py:2551] Loading model weights took 14.6993 GB
[2026-01-28 16:47:27] INFO afd_ffn_server.py:52: AFD FFN Server started, workers running...
(Worker_TP1_EP1 pid=88396) INFO 01-28 16:47:27 [worker.py:311] FFN worker loop started
(Worker_TP0_EP0 pid=88391) INFO 01-28 16:47:27 [worker.py:311] FFN worker loop started
(Worker_TP1_EP1 pid=88396) INFO 01-28 16:47:27 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=88391) INFO 01-28 16:47:27 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=88391) ffn_forward,is_ubatch is False
(Worker_TP1_EP1 pid=88396) ffn_forward,is_ubatch is False
(Worker_TP1_EP1 pid=88396) npup2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP0_EP0 pid=88391) npup2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP1_EP1 pid=88396) ERROR 01-28 16:47:30 [worker.py:320] FFN worker loop error: Error computing FFN: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP1_EP1 pid=88396) ERROR 01-28 16:47:30 [worker.py:320] [ERROR] 2026-01-28-16:47:30 (PID:88396, Device:1, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP1_EP1 pid=88396) ERROR 01-28 16:47:30 [worker.py:320] EZ9999: Inner Error!
(Worker_TP1_EP1 pid=88396) ERROR 01-28 16:47:30 [worker.py:320] EZ9999: [PID: 88396] 2026-01-28-16:47:30.348.834 globalBS is invalid, only support 0 or maxBs(maxBs is the largest bs on all ranks) * epWorldSize, but got globalBS=20, bs=20, epWorldSize=2.[FUNC:CheckAttrs][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:572]
(Worker_TP1_EP1 pid=88396) ERROR 01-28 16:47:30 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=88396) ERROR 01-28 16:47:30 [worker.py:320]        Check attr failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:798]
(Worker_TP1_EP1 pid=88396) ERROR 01-28 16:47:30 [worker.py:320]        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP1_EP1 pid=88396) ERROR 01-28 16:47:30 [worker.py:320]        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP1_EP1 pid=88396) ERROR 01-28 16:47:30 [worker.py:320]        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP1_EP1 pid=88396) ERROR 01-28 16:47:30 [worker.py:320]        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP1_EP1 pid=88396) ERROR 01-28 16:47:30 [worker.py:320]        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP1_EP1 pid=88396) ERROR 01-28 16:47:30 [worker.py:320] 
(Worker_TP1_EP1 pid=88396) Exception in thread Thread-3 (ffn_worker_loop):
(Worker_TP1_EP1 pid=88396) Traceback (most recent call last):
(Worker_TP1_EP1 pid=88396)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 154, in execute_model
(Worker_TP1_EP1 pid=88396)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP1_EP1 pid=88396)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=88396)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 419, in _ffn_forward
(Worker_TP1_EP1 pid=88396)     rank_ffn_output = self._run_ffn_computation(
(Worker_TP1_EP1 pid=88396)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=88396)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 474, in _run_ffn_computation
(Worker_TP1_EP1 pid=88396)     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=88396)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=88396)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP1_EP1 pid=88396)     hidden_states = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=88396)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=88396)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP1_EP1 pid=88396)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP1_EP1 pid=88396)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=88396)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1445, in compute_ffn_output
(Worker_TP1_EP1 pid=88396)     hidden_states = self.mlp.afd_forward(
(Worker_TP1_EP1 pid=88396)                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=88396)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP1_EP1 pid=88396)     fused_moe_out = afd_connector.compute_moe(
(Worker_TP1_EP1 pid=88396)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=88396)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/distributed/NPUP2PAFDConnector.py", line 472, in compute_moe
(Worker_TP1_EP1 pid=88396)     return experts.afd_ffn_compute(
(Worker_TP1_EP1 pid=88396)            ^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=88396)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 591, in afd_ffn_compute
(Worker_TP1_EP1 pid=88396)     final_hidden_states = moe_comm_method.fused_experts(
(Worker_TP1_EP1 pid=88396)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=88396)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/moe_comm_method.py", line 129, in fused_experts
(Worker_TP1_EP1 pid=88396)     dispatch_results = self.token_dispatcher.token_dispatch(
(Worker_TP1_EP1 pid=88396)                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=88396)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/token_dispatcher.py", line 214, in token_dispatch
(Worker_TP1_EP1 pid=88396)     output = torch_npu.npu_moe_distribute_dispatch_v2(
(Worker_TP1_EP1 pid=88396)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=88396)   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP1_EP1 pid=88396)     return self._op(*args, **kwargs)
(Worker_TP1_EP1 pid=88396)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=88396) RuntimeError: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP1_EP1 pid=88396) [ERROR] 2026-01-28-16:47:30 (PID:88396, Device:1, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP1_EP1 pid=88396) EZ9999: Inner Error!
(Worker_TP1_EP1 pid=88396) EZ9999: [PID: 88396] 2026-01-28-16:47:30.348.834 globalBS is invalid, only support 0 or maxBs(maxBs is the largest bs on all ranks) * epWorldSize, but got globalBS=20, bs=20, epWorldSize=2.[FUNC:CheckAttrs][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:572]
(Worker_TP1_EP1 pid=88396)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=88396)        Check attr failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:798]
(Worker_TP1_EP1 pid=88396)        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP1_EP1 pid=88396)        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP1_EP1 pid=88396)        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP1_EP1 pid=88396)        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP1_EP1 pid=88396)        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed


拉起脚本：
ASCEND_RT_VISIBLE_DEVICES=0,1 vllm serve /home/t00791201/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --enforce-eager \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"npup2pconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=2,3 python -m vllm.entrypoints.afd_ffn_server /home/t00791201/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
    --afd-config '{"afd_connector":"npup2pconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_ffn_eager_cam.log