A侧日志：
(EngineCore_DP0 pid=100756) INFO 01-28 17:34:30 [default_loader.py:308] Loading weights took 0.48 seconds
(EngineCore_DP1 pid=100757) INFO 01-28 17:34:31 [model_runner_v1.py:2551] Loading model weights took 1.7700 GB
(EngineCore_DP0 pid=100756) INFO 01-28 17:34:31 [model_runner_v1.py:2551] Loading model weights took 1.7700 GB
(EngineCore_DP0 pid=100756) INFO 01-28 17:34:31 [model_runner_v1.py:2314] dummy_run: should_ubatch is False, ubatch_slices: None
(EngineCore_DP1 pid=100757) INFO 01-28 17:34:31 [model_runner_v1.py:2314] dummy_run: should_ubatch is False, ubatch_slices: None
(EngineCore_DP1 pid=100757) INFO 01-28 17:34:31 [model_runner_v1.py:2317] afd_connector.rank in dummy_run is 1
(EngineCore_DP0 pid=100756) INFO 01-28 17:34:31 [model_runner_v1.py:2317] afd_connector.rank in dummy_run is 0
(EngineCore_DP0 pid=100756) INFO 01-28 17:34:36 [model_runner_v1.py:2319] afd_connector.rank in dummy_run is 0, should_ubatch in dummy_run  is False
(EngineCore_DP0 pid=100756) INFO 01-28 17:34:36 [model_runner_v1.py:2440] num_tokens is 20,num_tokens_across_dp is None
(EngineCore_DP1 pid=100757) INFO 01-28 17:34:36 [model_runner_v1.py:2319] afd_connector.rank in dummy_run is 1, should_ubatch in dummy_run  is False
(EngineCore_DP1 pid=100757) INFO 01-28 17:34:36 [model_runner_v1.py:2440] num_tokens is 20,num_tokens_across_dp is None
(EngineCore_DP0 pid=100756) INFO 01-28 17:34:37 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffcc5ad4c10>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=100757) INFO 01-28 17:34:37 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffc7458a3d0>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=100757) INFO 01-28 17:34:37 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:1 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP0 pid=100756) INFO 01-28 17:34:37 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:1 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP1 pid=100757) /home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py:659: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1578.)
(EngineCore_DP1 pid=100757)   object_tensor = torch.frombuffer(pickle.dumps(obj), dtype=torch.uint8)
(EngineCore_DP0 pid=100756) /home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py:659: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1578.)
(EngineCore_DP0 pid=100756)   object_tensor = torch.frombuffer(pickle.dumps(obj), dtype=torch.uint8)
(EngineCore_DP1 pid=100757) INFO 01-28 17:34:37 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:2 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffc7458a3d0>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=100757) INFO 01-28 17:34:37 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:2 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP0 pid=100756) INFO 01-28 17:34:37 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:2 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffcc5ad4c10>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=100756) INFO 01-28 17:34:37 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:2 start_loc:[0] start_idx:0 end_idx:20 stage_idx:

F侧日志：
 25->57, 26->58, 27->59, 28->60, 29->61, 30->62, 31->63.
Loading safetensors checkpoint shards:   0% Completed | 0/4 [00:00<?, ?it/s]
Loading safetensors checkpoint shards:  25% Completed | 1/4 [00:00<00:01,  1.60it/s]
Loading safetensors checkpoint shards:  50% Completed | 2/4 [00:01<00:01,  1.19it/s]
Loading safetensors checkpoint shards:  75% Completed | 3/4 [00:02<00:00,  1.13it/s]
Loading safetensors checkpoint shards: 100% Completed | 4/4 [00:03<00:00,  1.07it/s]
Loading safetensors checkpoint shards: 100% Completed | 4/4 [00:03<00:00,  1.12it/s]
(Worker_TP0_EP0 pid=101299) 
(Worker_TP0_EP0 pid=101299) INFO 01-28 17:34:35 [default_loader.py:308] Loading weights took 3.77 seconds
(Worker_TP0_EP0 pid=101299) INFO 01-28 17:34:35 [model_runner_v1.py:2551] Loading model weights took 14.6993 GB
(Worker_TP1_EP1 pid=101304) INFO 01-28 17:34:36 [model_runner_v1.py:2551] Loading model weights took 14.6993 GB
[2026-01-28 17:34:36] INFO afd_ffn_server.py:52: AFD FFN Server started, workers running...
(Worker_TP1_EP1 pid=101304) INFO 01-28 17:34:36 [worker.py:311] FFN worker loop started
(Worker_TP0_EP0 pid=101299) INFO 01-28 17:34:36 [worker.py:311] FFN worker loop started
(Worker_TP1_EP1 pid=101304) INFO 01-28 17:34:36 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=101299) INFO 01-28 17:34:36 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=101299) ffn_forward,is_ubatch is False
(Worker_TP1_EP1 pid=101304) ffn_forward,is_ubatch is False
(Worker_TP1_EP1 pid=101304) npup2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP0_EP0 pid=101299) npup2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP1_EP1 pid=101304) ERROR 01-28 17:34:38 [worker.py:320] FFN worker loop error: Error computing FFN: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP1_EP1 pid=101304) ERROR 01-28 17:34:38 [worker.py:320] [ERROR] 2026-01-28-17:34:38 (PID:101304, Device:1, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP1_EP1 pid=101304) ERROR 01-28 17:34:38 [worker.py:320] EZ9999: Inner Error!
(Worker_TP1_EP1 pid=101304) ERROR 01-28 17:34:38 [worker.py:320] EZ9999: [PID: 101304] 2026-01-28-17:34:38.304.966 globalBS is invalid, only support 0 or maxBs(maxBs is the largest bs on all ranks) * epWorldSize, but got globalBS=20, bs=20, epWorldSize=2.[FUNC:CheckAttrs][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:572]
(Worker_TP1_EP1 pid=101304) ERROR 01-28 17:34:38 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=101304) ERROR 01-28 17:34:38 [worker.py:320]        Check attr failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:798]
(Worker_TP1_EP1 pid=101304) ERROR 01-28 17:34:38 [worker.py:320]        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP1_EP1 pid=101304) ERROR 01-28 17:34:38 [worker.py:320]        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP1_EP1 pid=101304) ERROR 01-28 17:34:38 [worker.py:320]        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP1_EP1 pid=101304) ERROR 01-28 17:34:38 [worker.py:320]        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP1_EP1 pid=101304) ERROR 01-28 17:34:38 [worker.py:320]        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP1_EP1 pid=101304) ERROR 01-28 17:34:38 [worker.py:320] 
(Worker_TP1_EP1 pid=101304) Exception in thread Thread-3 (ffn_worker_loop):
(Worker_TP1_EP1 pid=101304) Traceback (most recent call last):
(Worker_TP1_EP1 pid=101304)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 154, in execute_model
(Worker_TP1_EP1 pid=101304)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP1_EP1 pid=101304)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=101304)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 419, in _ffn_forward
(Worker_TP1_EP1 pid=101304)     rank_ffn_output = self._run_ffn_computation(
(Worker_TP1_EP1 pid=101304)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=101304)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 474, in _run_ffn_computation
(Worker_TP1_EP1 pid=101304)     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=101304)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=101304)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP1_EP1 pid=101304)     hidden_states = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=101304)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=101304)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP1_EP1 pid=101304)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP1_EP1 pid=101304)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=101304)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1445, in compute_ffn_output
(Worker_TP1_EP1 pid=101304)     hidden_states = self.mlp.afd_forward(
(Worker_TP1_EP1 pid=101304)                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=101304)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP1_EP1 pid=101304)     fused_moe_out = afd_connector.compute_moe(
(Worker_TP1_EP1 pid=101304)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=101304)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/distributed/NPUP2PAFDConnector.py", line 472, in compute_moe
(Worker_TP1_EP1 pid=101304)     return experts.afd_ffn_compute(
(Worker_TP1_EP1 pid=101304)            ^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=101304)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 588, in afd_ffn_compute
(Worker_TP1_EP1 pid=101304)     final_hidden_states = moe_comm_method.fused_experts(
(Worker_TP1_EP1 pid=101304)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=101304)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/moe_comm_method.py", line 129, in fused_experts
(Worker_TP1_EP1 pid=101304)     dispatch_results = self.token_dispatcher.token_dispatch(
(Worker_TP1_EP1 pid=101304)                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=101304)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/token_dispatcher.py", line 214, in token_dispatch
(Worker_TP1_EP1 pid=101304)     output = torch_npu.npu_moe_distribute_dispatch_v2(
(Worker_TP1_EP1 pid=101304)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=101304)   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP1_EP1 pid=101304)     return self._op(*args, **kwargs)
(Worker_TP1_EP1 pid=101304)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=101304) RuntimeError: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP1_EP1 pid=101304) [ERROR] 2026-01-28-17:34:38 (PID:101304, Device:1, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP1_EP1 pid=101304) EZ9999: Inner Error!
(Worker_TP1_EP1 pid=101304) EZ9999: [PID: 101304] 2026-01-28-17:34:38.304.966 globalBS is invalid, only support 0 or maxBs(maxBs is the largest bs on all ranks) * epWorldSize, but got globalBS=20, bs=20, epWorldSize=2.[FUNC:CheckAttrs][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:572]
(Worker_TP1_EP1 pid=101304)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=101304)        Check attr failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:798]
(Worker_TP1_EP1 pid=101304)        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP1_EP1 pid=101304)        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP1_EP1 pid=101304)        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP1_EP1 pid=101304)        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP1_EP1 pid=101304)        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP1_EP1 pid=101304) 
(Worker_TP1_EP1 pid=101304) 
(Worker_TP1_EP1 pid=101304) The above exception was the direct cause of the following exception:
(Worker_TP1_EP1 pid=101304) 
(Worker_TP1_EP1 pid=101304) Traceback (most recent call last):
(Worker_TP1_EP1 pid=101304)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP1_EP1 pid=101304)     self.run()
(Worker_TP1_EP1 pid=101304)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(Worker_TP1_EP1 pid=101304)     self._target(*self._args, **self._kwargs)
(Worker_TP1_EP1 pid=101304)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 318, in ffn_worker_loop
(Worker_TP1_EP1 pid=101304)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP1_EP1 pid=101304)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(Worker_TP1_EP1 pid=101304)     return func(*args, **kwargs)
(Worker_TP1_EP1 pid=101304)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=101304)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 157, in execute_model
(Worker_TP1_EP1 pid=101304)     raise ValueError(
(Worker_TP1_EP1 pid=101304) ValueError: Error computing FFN: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP1_EP1 pid=101304) [ERROR] 2026-01-28-17:34:38 (PID:101304, Device:1, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP1_EP1 pid=101304) EZ9999: Inner Error!
(Worker_TP1_EP1 pid=101304) EZ9999: [PID: 101304] 2026-01-28-17:34:38.304.966 globalBS is invalid, only support 0 or maxBs(maxBs is the largest bs on all ranks) * epWorldSize, but got globalBS=20, bs=20, epWorldSize=2.[FUNC:CheckAttrs][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:572]
(Worker_TP1_EP1 pid=101304)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=101304)        Check attr failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:798]
(Worker_TP1_EP1 pid=101304)        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP1_EP1 pid=101304)        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP1_EP1 pid=101304)        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP1_EP1 pid=101304)        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP1_EP1 pid=101304)        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP1_EP1 pid=101304) 
(Worker_TP0_EP0 pid=101299) ERROR 01-28 17:34:38 [worker.py:320] FFN worker loop error: Error computing FFN: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP0_EP0 pid=101299) ERROR 01-28 17:34:38 [worker.py:320] [ERROR] 2026-01-28-17:34:38 (PID:101299, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP0_EP0 pid=101299) ERROR 01-28 17:34:38 [worker.py:320] EZ9999: Inner Error!
(Worker_TP0_EP0 pid=101299) ERROR 01-28 17:34:38 [worker.py:320] EZ9999: [PID: 101299] 2026-01-28-17:34:38.322.956 globalBS is invalid, only support 0 or maxBs(maxBs is the largest bs on all ranks) * epWorldSize, but got globalBS=20, bs=20, epWorldSize=2.[FUNC:CheckAttrs][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:572]
(Worker_TP0_EP0 pid=101299) ERROR 01-28 17:34:38 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=101299) ERROR 01-28 17:34:38 [worker.py:320]        Check attr failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:798]
(Worker_TP0_EP0 pid=101299) ERROR 01-28 17:34:38 [worker.py:320]        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP0_EP0 pid=101299) ERROR 01-28 17:34:38 [worker.py:320]        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP0_EP0 pid=101299) ERROR 01-28 17:34:38 [worker.py:320]        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP0_EP0 pid=101299) ERROR 01-28 17:34:38 [worker.py:320]        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP0_EP0 pid=101299) ERROR 01-28 17:34:38 [worker.py:320]        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP0_EP0 pid=101299) ERROR 01-28 17:34:38 [worker.py:320] 
(Worker_TP0_EP0 pid=101299) Exception in thread Thread-3 (ffn_worker_loop):
(Worker_TP0_EP0 pid=101299) Traceback (most recent call last):
(Worker_TP0_EP0 pid=101299)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 154, in execute_model
(Worker_TP0_EP0 pid=101299)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP0_EP0 pid=101299)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=101299)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 419, in _ffn_forward
(Worker_TP0_EP0 pid=101299)     rank_ffn_output = self._run_ffn_computation(
(Worker_TP0_EP0 pid=101299)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=101299)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 474, in _run_ffn_computation
(Worker_TP0_EP0 pid=101299)     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=101299)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=101299)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP0_EP0 pid=101299)     hidden_states = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=101299)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=101299)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP0_EP0 pid=101299)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP0_EP0 pid=101299)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=101299)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1445, in compute_ffn_output
(Worker_TP0_EP0 pid=101299)     hidden_states = self.mlp.afd_forward(
(Worker_TP0_EP0 pid=101299)                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=101299)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP0_EP0 pid=101299)     fused_moe_out = afd_connector.compute_moe(
(Worker_TP0_EP0 pid=101299)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=101299)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/distributed/NPUP2PAFDConnector.py", line 472, in compute_moe
(Worker_TP0_EP0 pid=101299)     return experts.afd_ffn_compute(
(Worker_TP0_EP0 pid=101299)            ^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=101299)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 588, in afd_ffn_compute
(Worker_TP0_EP0 pid=101299)     final_hidden_states = moe_comm_method.fused_experts(
(Worker_TP0_EP0 pid=101299)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=101299)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/moe_comm_method.py", line 129, in fused_experts
(Worker_TP0_EP0 pid=101299)     dispatch_results = self.token_dispatcher.token_dispatch(
(Worker_TP0_EP0 pid=101299)                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=101299)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/token_dispatcher.py", line 214, in token_dispatch
(Worker_TP0_EP0 pid=101299)     output = torch_npu.npu_moe_distribute_dispatch_v2(
(Worker_TP0_EP0 pid=101299)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=101299)   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP0_EP0 pid=101299)     return self._op(*args, **kwargs)
(Worker_TP0_EP0 pid=101299)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=101299) RuntimeError: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP0_EP0 pid=101299) [ERROR] 2026-01-28-17:34:38 (PID:101299, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP0_EP0 pid=101299) EZ9999: Inner Error!
(Worker_TP0_EP0 pid=101299) EZ9999: [PID: 101299] 2026-01-28-17:34:38.322.956 globalBS is invalid, only support 0 or maxBs(maxBs is the largest bs on all ranks) * epWorldSize, but got globalBS=20, bs=20, epWorldSize=2.[FUNC:CheckAttrs][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:572]
(Worker_TP0_EP0 pid=101299)         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=101299)        Check attr failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:798]
(Worker_TP0_EP0 pid=101299)        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP0_EP0 pid=101299)        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP0_EP0 pid=101299)        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP0_EP0 pid=101299)        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP0_EP0 pid=101299)        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP0_EP0 pid=101299) 
(Worker_TP0_EP0 pid=101299) 
(Worker_TP0_EP0 pid=101299) The above exception was the direct cause of the following exception:
(Worker_TP0_EP0 pid=101299) 
(Worker_TP0_EP0 pid=101299) Traceback (most recent call last):
(Worker_TP0_EP0 pid=101299)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP0_EP0 pid=101299)     self.run()
(Worker_TP0_EP0 pid=101299)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(Worker_TP0_EP0 pid=101299)     self._target(*self._args, **self._kwargs)
(Worker_TP0_EP0 pid=101299)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 318, in ffn_worker_loop
(Worker_TP0_EP0 pid=101299)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP0_EP0 pid=101299)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(Worker_TP0_EP0 pid=101299)     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=101299)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=101299)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 157, in execute_model
(Worker_TP0_EP0 pid=101299)     raise ValueError(
(Worker_TP0_EP0 pid=101299) ValueError: Error computing FFN: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP0_EP0 pid=101299) [ERROR] 2026-01-28-17:34:38 (PID:101299, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP0_EP0 pid=101299) EZ9999: Inner Error!
(Worker_TP0_EP0 pid=101299) EZ9999: [PID: 101299] 2026-01-28-17:34:38.322.956 globalBS is invalid, only support 0 or maxBs(maxBs is the largest bs on all ranks) * epWorldSize, but got globalBS=20, bs=20, epWorldSize=2.[FUNC:CheckAttrs][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:572]
(Worker_TP0_EP0 pid=101299)         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=101299)        Check attr failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:798]
(Worker_TP0_EP0 pid=101299)        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP0_EP0 pid=101299)        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP0_EP0 pid=101299)        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP0_EP0 pid=101299)        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP0_EP0 pid=101299)        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed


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