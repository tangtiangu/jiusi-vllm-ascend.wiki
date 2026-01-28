A侧日志：
(EngineCore_DP0 pid=56757) INFO 01-28 10:59:02 [default_loader.py:308] Loading weights took 0.51 seconds
(EngineCore_DP1 pid=56758) INFO 01-28 10:59:02 [default_loader.py:308] Loading weights took 0.51 seconds
(EngineCore_DP0 pid=56757) INFO 01-28 10:59:03 [model_runner_v1.py:2551] Loading model weights took 1.7700 GB
(EngineCore_DP1 pid=56758) INFO 01-28 10:59:03 [model_runner_v1.py:2551] Loading model weights took 1.7700 GB
(EngineCore_DP1 pid=56758) INFO 01-28 10:59:03 [model_runner_v1.py:2314] dummy_run: should_ubatch is False, ubatch_slices: None
(EngineCore_DP0 pid=56757) INFO 01-28 10:59:03 [model_runner_v1.py:2314] dummy_run: should_ubatch is False, ubatch_slices: None
(EngineCore_DP0 pid=56757) INFO 01-28 10:59:03 [model_runner_v1.py:2317] afd_connector.rank in dummy_run is 0
(EngineCore_DP1 pid=56758) INFO 01-28 10:59:03 [model_runner_v1.py:2317] afd_connector.rank in dummy_run is 1
(EngineCore_DP1 pid=56758) INFO 01-28 10:59:08 [model_runner_v1.py:2319] afd_connector.rank in dummy_run is 1, should_ubatch in dummy_run  is False
(EngineCore_DP1 pid=56758) INFO 01-28 10:59:08 [model_runner_v1.py:2440] num_tokens is 20,num_tokens_across_dp is None
(EngineCore_DP0 pid=56757) INFO 01-28 10:59:08 [model_runner_v1.py:2319] afd_connector.rank in dummy_run is 0, should_ubatch in dummy_run  is False
(EngineCore_DP0 pid=56757) INFO 01-28 10:59:08 [model_runner_v1.py:2440] num_tokens is 20,num_tokens_across_dp is None
(EngineCore_DP1 pid=56758) INFO 01-28 10:59:09 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffcc862e010>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=56758) INFO 01-28 10:59:09 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:1 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP0 pid=56757) INFO 01-28 10:59:09 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffc87e097d0>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=56757) INFO 01-28 10:59:09 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:1 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP1 pid=56758) /home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py:659: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1578.)
(EngineCore_DP1 pid=56758)   object_tensor = torch.frombuffer(pickle.dumps(obj), dtype=torch.uint8)
(EngineCore_DP0 pid=56757) /home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py:659: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1578.)
(EngineCore_DP0 pid=56757)   object_tensor = torch.frombuffer(pickle.dumps(obj), dtype=torch.uint8)
(EngineCore_DP1 pid=56758) INFO 01-28 10:59:09 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:2 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffcc862e010>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=56758) INFO 01-28 10:59:09 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:2 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP0 pid=56757) INFO 01-28 10:59:09 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:2 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffc87e097d0>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=56757) INFO 01-28 10:59:09 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:2 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0

B侧错误日志：
Loading safetensors checkpoint shards:   0% Completed | 0/4 [00:00<?, ?it/s]
Loading safetensors checkpoint shards:  25% Completed | 1/4 [00:00<00:02,  1.45it/s]
Loading safetensors checkpoint shards:  50% Completed | 2/4 [00:01<00:01,  1.06it/s]
Loading safetensors checkpoint shards:  75% Completed | 3/4 [00:02<00:00,  1.02it/s]
Loading safetensors checkpoint shards: 100% Completed | 4/4 [00:03<00:00,  1.03s/it]
Loading safetensors checkpoint shards: 100% Completed | 4/4 [00:03<00:00,  1.01it/s]
(Worker_TP0_EP0 pid=56954) 
(Worker_TP0_EP0 pid=56954) INFO 01-28 10:59:07 [default_loader.py:308] Loading weights took 4.22 seconds
(Worker_TP0_EP0 pid=56954) INFO 01-28 10:59:08 [model_runner_v1.py:2551] Loading model weights took 14.6993 GB
(Worker_TP1_EP1 pid=56959) INFO 01-28 10:59:08 [model_runner_v1.py:2551] Loading model weights took 14.6993 GB
[2026-01-28 10:59:08] INFO afd_ffn_server.py:52: AFD FFN Server started, workers running...
(Worker_TP1_EP1 pid=56959) INFO 01-28 10:59:08 [worker.py:311] FFN worker loop started
(Worker_TP0_EP0 pid=56954) INFO 01-28 10:59:08 [worker.py:311] FFN worker loop started
(Worker_TP1_EP1 pid=56959) INFO 01-28 10:59:08 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=56954) INFO 01-28 10:59:08 [worker.py:326] FFN server loop started in worker
(Worker_TP1_EP1 pid=56959) ffn_forward,is_ubatch is False
(Worker_TP0_EP0 pid=56954) ffn_forward,is_ubatch is False
(Worker_TP1_EP1 pid=56959) npup2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP0_EP0 pid=56954) npup2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP1_EP1 pid=56959) ERROR 01-28 10:59:10 [worker.py:320] FFN worker loop error: Error computing FFN: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP1_EP1 pid=56959) ERROR 01-28 10:59:10 [worker.py:320] [ERROR] 2026-01-28-10:59:10 (PID:56959, Device:1, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP1_EP1 pid=56959) ERROR 01-28 10:59:10 [worker.py:320] EZ9999: Inner Error!
(Worker_TP1_EP1 pid=56959) ERROR 01-28 10:59:10 [worker.py:320] EZ9999: [PID: 56959] 2026-01-28-10:59:10.305.575 xShape's dim0 not equal to expertIdShape's dim0, xShape's dim0 is 10, expertIdShape's dim0 is 20.[FUNC:CheckTensorShape][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:609]
(Worker_TP1_EP1 pid=56959) ERROR 01-28 10:59:10 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=56959) ERROR 01-28 10:59:10 [worker.py:320]        Check tensor shape failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:812]
(Worker_TP1_EP1 pid=56959) ERROR 01-28 10:59:10 [worker.py:320]        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP1_EP1 pid=56959) ERROR 01-28 10:59:10 [worker.py:320]        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP1_EP1 pid=56959) ERROR 01-28 10:59:10 [worker.py:320]        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP1_EP1 pid=56959) ERROR 01-28 10:59:10 [worker.py:320]        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP1_EP1 pid=56959) ERROR 01-28 10:59:10 [worker.py:320]        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP1_EP1 pid=56959) ERROR 01-28 10:59:10 [worker.py:320] 
(Worker_TP1_EP1 pid=56959) Exception in thread Thread-3 (ffn_worker_loop):
(Worker_TP1_EP1 pid=56959) Traceback (most recent call last):
(Worker_TP1_EP1 pid=56959)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 154, in execute_model
(Worker_TP1_EP1 pid=56959)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP1_EP1 pid=56959)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=56959)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 419, in _ffn_forward
(Worker_TP1_EP1 pid=56959)     rank_ffn_output = self._run_ffn_computation(
(Worker_TP1_EP1 pid=56959)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=56959)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 474, in _run_ffn_computation
(Worker_TP1_EP1 pid=56959)     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=56959)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=56959)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP1_EP1 pid=56959)     hidden_states = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=56959)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=56959)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP1_EP1 pid=56959)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP1_EP1 pid=56959)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=56959)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1445, in compute_ffn_output
(Worker_TP1_EP1 pid=56959)     hidden_states = self.mlp.afd_forward(
(Worker_TP1_EP1 pid=56959)                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=56959)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP1_EP1 pid=56959)     fused_moe_out = afd_connector.compute_moe(
(Worker_TP1_EP1 pid=56959)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=56959)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/distributed/NPUP2PAFDConnector.py", line 468, in compute_moe
(Worker_TP1_EP1 pid=56959)     return experts.afd_ffn_compute(
(Worker_TP1_EP1 pid=56959)            ^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=56959)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 585, in afd_ffn_compute
(Worker_TP1_EP1 pid=56959)     final_hidden_states = moe_comm_method.fused_experts(
(Worker_TP1_EP1 pid=56959)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=56959)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/moe_comm_method.py", line 129, in fused_experts
(Worker_TP1_EP1 pid=56959)     dispatch_results = self.token_dispatcher.token_dispatch(
(Worker_TP1_EP1 pid=56959)                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=56959)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/token_dispatcher.py", line 214, in token_dispatch
(Worker_TP1_EP1 pid=56959)     output = torch_npu.npu_moe_distribute_dispatch_v2(
(Worker_TP1_EP1 pid=56959)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=56959)   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP1_EP1 pid=56959)     return self._op(*args, **kwargs)
(Worker_TP1_EP1 pid=56959)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=56959) RuntimeError: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP1_EP1 pid=56959) [ERROR] 2026-01-28-10:59:10 (PID:56959, Device:1, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP1_EP1 pid=56959) EZ9999: Inner Error!
(Worker_TP1_EP1 pid=56959) EZ9999: [PID: 56959] 2026-01-28-10:59:10.305.575 xShape's dim0 not equal to expertIdShape's dim0, xShape's dim0 is 10, expertIdShape's dim0 is 20.[FUNC:CheckTensorShape][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:609]
(Worker_TP1_EP1 pid=56959)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=56959)        Check tensor shape failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:812]
(Worker_TP1_EP1 pid=56959)        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP1_EP1 pid=56959)        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP1_EP1 pid=56959)        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP1_EP1 pid=56959)        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP1_EP1 pid=56959)        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP1_EP1 pid=56959) 
(Worker_TP1_EP1 pid=56959) 
(Worker_TP1_EP1 pid=56959) The above exception was the direct cause of the following exception:
(Worker_TP1_EP1 pid=56959) 
(Worker_TP1_EP1 pid=56959) Traceback (most recent call last):
(Worker_TP1_EP1 pid=56959)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP1_EP1 pid=56959)     self.run()
(Worker_TP1_EP1 pid=56959)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(Worker_TP1_EP1 pid=56959)     self._target(*self._args, **self._kwargs)
(Worker_TP1_EP1 pid=56959)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 318, in ffn_worker_loop
(Worker_TP1_EP1 pid=56959)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP1_EP1 pid=56959)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(Worker_TP1_EP1 pid=56959)     return func(*args, **kwargs)
(Worker_TP1_EP1 pid=56959)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=56959)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 157, in execute_model
(Worker_TP1_EP1 pid=56959)     raise ValueError(
(Worker_TP1_EP1 pid=56959) ValueError: Error computing FFN: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP1_EP1 pid=56959) [ERROR] 2026-01-28-10:59:10 (PID:56959, Device:1, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP1_EP1 pid=56959) EZ9999: Inner Error!
(Worker_TP1_EP1 pid=56959) EZ9999: [PID: 56959] 2026-01-28-10:59:10.305.575 xShape's dim0 not equal to expertIdShape's dim0, xShape's dim0 is 10, expertIdShape's dim0 is 20.[FUNC:CheckTensorShape][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:609]
(Worker_TP1_EP1 pid=56959)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=56959)        Check tensor shape failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:812]
(Worker_TP1_EP1 pid=56959)        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP1_EP1 pid=56959)        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP1_EP1 pid=56959)        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP1_EP1 pid=56959)        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP1_EP1 pid=56959)        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP1_EP1 pid=56959) 
(Worker_TP0_EP0 pid=56954) ERROR 01-28 10:59:10 [worker.py:320] FFN worker loop error: Error computing FFN: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP0_EP0 pid=56954) ERROR 01-28 10:59:10 [worker.py:320] [ERROR] 2026-01-28-10:59:10 (PID:56954, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP0_EP0 pid=56954) ERROR 01-28 10:59:10 [worker.py:320] EZ9999: Inner Error!
(Worker_TP0_EP0 pid=56954) ERROR 01-28 10:59:10 [worker.py:320] EZ9999: [PID: 56954] 2026-01-28-10:59:10.344.651 xShape's dim0 not equal to expertIdShape's dim0, xShape's dim0 is 10, expertIdShape's dim0 is 20.[FUNC:CheckTensorShape][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:609]
(Worker_TP0_EP0 pid=56954) ERROR 01-28 10:59:10 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=56954) ERROR 01-28 10:59:10 [worker.py:320]        Check tensor shape failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:812]
(Worker_TP0_EP0 pid=56954) ERROR 01-28 10:59:10 [worker.py:320]        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP0_EP0 pid=56954) ERROR 01-28 10:59:10 [worker.py:320]        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP0_EP0 pid=56954) ERROR 01-28 10:59:10 [worker.py:320]        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP0_EP0 pid=56954) ERROR 01-28 10:59:10 [worker.py:320]        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP0_EP0 pid=56954) ERROR 01-28 10:59:10 [worker.py:320]        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP0_EP0 pid=56954) ERROR 01-28 10:59:10 [worker.py:320] 
(Worker_TP0_EP0 pid=56954) Exception in thread Thread-3 (ffn_worker_loop):
(Worker_TP0_EP0 pid=56954) Traceback (most recent call last):
(Worker_TP0_EP0 pid=56954)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 154, in execute_model
(Worker_TP0_EP0 pid=56954)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP0_EP0 pid=56954)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=56954)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 419, in _ffn_forward
(Worker_TP0_EP0 pid=56954)     rank_ffn_output = self._run_ffn_computation(
(Worker_TP0_EP0 pid=56954)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=56954)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 474, in _run_ffn_computation
(Worker_TP0_EP0 pid=56954)     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=56954)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=56954)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP0_EP0 pid=56954)     hidden_states = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=56954)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=56954)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP0_EP0 pid=56954)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP0_EP0 pid=56954)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=56954)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1445, in compute_ffn_output
(Worker_TP0_EP0 pid=56954)     hidden_states = self.mlp.afd_forward(
(Worker_TP0_EP0 pid=56954)                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=56954)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP0_EP0 pid=56954)     fused_moe_out = afd_connector.compute_moe(
(Worker_TP0_EP0 pid=56954)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=56954)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/distributed/NPUP2PAFDConnector.py", line 468, in compute_moe
(Worker_TP0_EP0 pid=56954)     return experts.afd_ffn_compute(
(Worker_TP0_EP0 pid=56954)            ^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=56954)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 585, in afd_ffn_compute
(Worker_TP0_EP0 pid=56954)     final_hidden_states = moe_comm_method.fused_experts(
(Worker_TP0_EP0 pid=56954)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=56954)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/moe_comm_method.py", line 129, in fused_experts
(Worker_TP0_EP0 pid=56954)     dispatch_results = self.token_dispatcher.token_dispatch(
(Worker_TP0_EP0 pid=56954)                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=56954)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/token_dispatcher.py", line 214, in token_dispatch
(Worker_TP0_EP0 pid=56954)     output = torch_npu.npu_moe_distribute_dispatch_v2(
(Worker_TP0_EP0 pid=56954)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=56954)   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP0_EP0 pid=56954)     return self._op(*args, **kwargs)
(Worker_TP0_EP0 pid=56954)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=56954) RuntimeError: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP0_EP0 pid=56954) [ERROR] 2026-01-28-10:59:10 (PID:56954, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP0_EP0 pid=56954) EZ9999: Inner Error!
(Worker_TP0_EP0 pid=56954) EZ9999: [PID: 56954] 2026-01-28-10:59:10.344.651 xShape's dim0 not equal to expertIdShape's dim0, xShape's dim0 is 10, expertIdShape's dim0 is 20.[FUNC:CheckTensorShape][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:609]
(Worker_TP0_EP0 pid=56954)         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=56954)        Check tensor shape failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:812]
(Worker_TP0_EP0 pid=56954)        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP0_EP0 pid=56954)        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP0_EP0 pid=56954)        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP0_EP0 pid=56954)        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP0_EP0 pid=56954)        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP0_EP0 pid=56954) 
(Worker_TP0_EP0 pid=56954) 
(Worker_TP0_EP0 pid=56954) The above exception was the direct cause of the following exception:
(Worker_TP0_EP0 pid=56954) 
(Worker_TP0_EP0 pid=56954) Traceback (most recent call last):
(Worker_TP0_EP0 pid=56954)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP0_EP0 pid=56954)     self.run()
(Worker_TP0_EP0 pid=56954)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(Worker_TP0_EP0 pid=56954)     self._target(*self._args, **self._kwargs)
(Worker_TP0_EP0 pid=56954)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 318, in ffn_worker_loop
(Worker_TP0_EP0 pid=56954)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP0_EP0 pid=56954)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(Worker_TP0_EP0 pid=56954)     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=56954)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=56954)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 157, in execute_model
(Worker_TP0_EP0 pid=56954)     raise ValueError(
(Worker_TP0_EP0 pid=56954) ValueError: Error computing FFN: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP0_EP0 pid=56954) [ERROR] 2026-01-28-10:59:10 (PID:56954, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP0_EP0 pid=56954) EZ9999: Inner Error!
(Worker_TP0_EP0 pid=56954) EZ9999: [PID: 56954] 2026-01-28-10:59:10.344.651 xShape's dim0 not equal to expertIdShape's dim0, xShape's dim0 is 10, expertIdShape's dim0 is 20.[FUNC:CheckTensorShape][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:609]
(Worker_TP0_EP0 pid=56954)         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=56954)        Check tensor shape failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:812]
(Worker_TP0_EP0 pid=56954)        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP0_EP0 pid=56954)        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP0_EP0 pid=56954)        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP0_EP0 pid=56954)        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP0_EP0 pid=56954)        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed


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