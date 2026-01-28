A侧日志：
(EngineCore_DP1 pid=43728) [2026-01-28 10:01:19] INFO NPUP2PAFDConnector.py:147: p2p connector initialized
(EngineCore_DP1 pid=43728) [P2p] world_rank=1, p2p_rank=3, min_size=2, dst_list=[], cam connector initialized
(EngineCore_DP1 pid=43728) INFO 01-28 10:01:19 [gpu_model_runner.py:564] init afd_connector successfully
[Gloo] Rank 0 is connected to 1 peer ranks. Expected number of connected peer ranks is : 1
(EngineCore_DP0 pid=43727) [2026-01-28 10:01:19] INFO NPUP2PAFDConnector.py:147: p2p connector initialized
(EngineCore_DP0 pid=43727) [P2p] world_rank=0, p2p_rank=2, min_size=2, dst_list=[], cam connector initialized
(EngineCore_DP0 pid=43727) INFO 01-28 10:01:19 [gpu_model_runner.py:564] init afd_connector successfully
(EngineCore_DP1 pid=43728) INFO 01-28 10:01:19 [model_runner_v1.py:2535] Starting to load model /home/t00791201/DeepSeek-V2-Lite...
(EngineCore_DP0 pid=43727) INFO 01-28 10:01:19 [model_runner_v1.py:2535] Starting to load model /home/t00791201/DeepSeek-V2-Lite...
Loading safetensors checkpoint shards:   0% Completed | 0/4 [00:00<?, ?it/s]
Loading safetensors checkpoint shards:  50% Completed | 2/4 [00:00<00:00, 13.25it/s]
Loading safetensors checkpoint shards: 100% Completed | 4/4 [00:00<00:00,  7.56it/s]
Loading safetensors checkpoint shards: 100% Completed | 4/4 [00:00<00:00,  8.08it/s]
(EngineCore_DP0 pid=43727) 
(EngineCore_DP1 pid=43728) INFO 01-28 10:01:20 [default_loader.py:308] Loading weights took 0.52 seconds
(EngineCore_DP0 pid=43727) INFO 01-28 10:01:20 [default_loader.py:308] Loading weights took 0.51 seconds
(EngineCore_DP1 pid=43728) INFO 01-28 10:01:21 [model_runner_v1.py:2551] Loading model weights took 1.7700 GB
(EngineCore_DP0 pid=43727) INFO 01-28 10:01:21 [model_runner_v1.py:2551] Loading model weights took 1.7700 GB
(EngineCore_DP1 pid=43728) INFO 01-28 10:01:21 [model_runner_v1.py:2314] dummy_run: should_ubatch is False, ubatch_slices: None
(EngineCore_DP0 pid=43727) INFO 01-28 10:01:21 [model_runner_v1.py:2314] dummy_run: should_ubatch is False, ubatch_slices: None
(EngineCore_DP1 pid=43728) INFO 01-28 10:01:21 [model_runner_v1.py:2440] num_tokens is 20,num_tokens_across_dp is None
(EngineCore_DP0 pid=43727) INFO 01-28 10:01:21 [model_runner_v1.py:2440] num_tokens is 20,num_tokens_across_dp is None
(EngineCore_DP0 pid=43727) INFO 01-28 10:01:22 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffc8a865550>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=43728) INFO 01-28 10:01:22 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffc9a77b150>, afd_tokens_lens=[20], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=43727) INFO 01-28 10:01:22 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:1 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP1 pid=43728) INFO 01-28 10:01:22 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:1 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP0 pid=43727) /home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py:659: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1578.)
(EngineCore_DP0 pid=43727)   object_tensor = torch.frombuffer(pickle.dumps(obj), dtype=torch.uint8)
(EngineCore_DP1 pid=43728) /home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py:659: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1578.)
(EngineCore_DP1 pid=43728)   object_tensor = torch.frombuffer(pickle.dumps(obj), dtype=torch.uint8)
卡住

F侧日志：
(Worker_TP0_EP0 pid=43921) INFO 01-28 10:01:20 [layer.py:365] Disabling MoE shared_experts cuda stream
(Worker_TP1_EP1 pid=43926) INFO 01-28 10:01:20 [layer.py:365] Disabling MoE shared_experts cuda stream
(Worker_TP0_EP0 pid=43921) INFO 01-28 10:01:20 [layer.py:494] [EP Rank 0/2] Expert parallelism is enabled. Expert placement strategy: linear. Local/global number of experts: 32/64. Experts local to global index map: 0->0, 1->1, 2->2, 3->3, 4->4, 5->5, 6->6, 7->7, 8->8, 9->9, 10->10, 11->11, 12->12, 13->13, 14->14, 15->15, 16->16, 17->17, 18->18, 19->19, 20->20, 21->21, 22->22, 23->23, 24->24, 25->25, 26->26, 27->27, 28->28, 29->29, 30->30, 31->31.
(Worker_TP0_EP0 pid=43921) INFO 01-28 10:01:20 [unquantized_fused_moe_method.py:89] FlashInfer CUTLASS MoE is available for EP but not enabled, consider setting VLLM_USE_FLASHINFER_MOE_FP16=1 to enable it.
(Worker_TP1_EP1 pid=43926) INFO 01-28 10:01:20 [layer.py:494] [EP Rank 1/2] Expert parallelism is enabled. Expert placement strategy: linear. Local/global number of experts: 32/64. Experts local to global index map: 0->32, 1->33, 2->34, 3->35, 4->36, 5->37, 6->38, 7->39, 8->40, 9->41, 10->42, 11->43, 12->44, 13->45, 14->46, 15->47, 16->48, 17->49, 18->50, 19->51, 20->52, 21->53, 22->54, 23->55, 24->56, 25->57, 26->58, 27->59, 28->60, 29->61, 30->62, 31->63.
(Worker_TP0_EP0 pid=43921) WARNING 01-28 10:01:20 [warnings.py:110] /usr/local/lib/python3.11/site-packages/torch/utils/_device.py:103: UserWarning: Creating a tensor from a list of numpy.ndarrays is extremely slow. Please consider converting the list to a single numpy.ndarray with numpy.array() before converting to a tensor. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:253.)
(Worker_TP1_EP1 pid=43926) WARNING 01-28 10:01:20 [warnings.py:110] /usr/local/lib/python3.11/site-packages/torch/utils/_device.py:103: UserWarning: Creating a tensor from a list of numpy.ndarrays is extremely slow. Please consider converting the list to a single numpy.ndarray with numpy.array() before converting to a tensor. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:253.)
(Worker_TP0_EP0 pid=43921) INFO 01-28 10:01:20 [fused_moe.py:203] [EP Rank 0/2] Expert parallelism is enabled. Local/global number of experts: 32/64. Experts local to global index map: 0->0, 1->1, 2->2, 3->3, 4->4, 5->5, 6->6, 7->7, 8->8, 9->9, 10->10, 11->11, 12->12, 13->13, 14->14, 15->15, 16->16, 17->17, 18->18, 19->19, 20->20, 21->21, 22->22, 23->23, 24->24, 25->25, 26->26, 27->27, 28->28, 29->29, 30->30, 31->31.
(Worker_TP1_EP1 pid=43926) INFO 01-28 10:01:20 [fused_moe.py:203] [EP Rank 1/2] Expert parallelism is enabled. Local/global number of experts: 32/64. Experts local to global index map: 0->32, 1->33, 2->34, 3->35, 4->36, 5->37, 6->38, 7->39, 8->40, 9->41, 10->42, 11->43, 12->44, 13->45, 14->46, 15->47, 16->48, 17->49, 18->50, 19->51, 20->52, 21->53, 22->54, 23->55, 24->56, 25->57, 26->58, 27->59, 28->60, 29->61, 30->62, 31->63.
Loading safetensors checkpoint shards:   0% Completed | 0/4 [00:00<?, ?it/s]
Loading safetensors checkpoint shards:  25% Completed | 1/4 [00:00<00:01,  1.64it/s]
Loading safetensors checkpoint shards:  50% Completed | 2/4 [00:01<00:01,  1.20it/s]
Loading safetensors checkpoint shards:  75% Completed | 3/4 [00:02<00:00,  1.13it/s]
Loading safetensors checkpoint shards: 100% Completed | 4/4 [00:03<00:00,  1.07it/s]
Loading safetensors checkpoint shards: 100% Completed | 4/4 [00:03<00:00,  1.13it/s]
(Worker_TP0_EP0 pid=43921) 
(Worker_TP0_EP0 pid=43921) INFO 01-28 10:01:25 [default_loader.py:308] Loading weights took 3.77 seconds
(Worker_TP0_EP0 pid=43921) INFO 01-28 10:01:25 [model_runner_v1.py:2551] Loading model weights took 14.6993 GB
(Worker_TP1_EP1 pid=43926) INFO 01-28 10:01:26 [model_runner_v1.py:2551] Loading model weights took 14.6993 GB
[2026-01-28 10:01:26] INFO afd_ffn_server.py:52: AFD FFN Server started, workers running...
(Worker_TP0_EP0 pid=43921) INFO 01-28 10:01:26 [worker.py:311] FFN worker loop started
(Worker_TP1_EP1 pid=43926) INFO 01-28 10:01:26 [worker.py:311] FFN worker loop started
(Worker_TP0_EP0 pid=43921) INFO 01-28 10:01:26 [worker.py:326] FFN server loop started in worker
(Worker_TP1_EP1 pid=43926) INFO 01-28 10:01:26 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=43921) ERROR 01-28 10:03:26 [worker.py:320] FFN worker loop error: create_config:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:148 HCCL function error: hcclCommInitRootInfoConfig(numRanks, &rootInfo, rank, config, &(comm->hcclComm_)), error code is 1
(Worker_TP0_EP0 pid=43921) ERROR 01-28 10:03:26 [worker.py:320] [ERROR] 2026-01-28-10:03:26 (PID:43921, Device:0, RankID:-1) ERR02200 DIST call hccl api failed.
(Worker_TP0_EP0 pid=43921) ERROR 01-28 10:03:26 [worker.py:320] 
(Worker_TP0_EP0 pid=43921) Exception in thread Thread-3 (ffn_worker_loop):
(Worker_TP0_EP0 pid=43921) Traceback (most recent call last):
(Worker_TP0_EP0 pid=43921)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP0_EP0 pid=43921)     self.run()
(Worker_TP0_EP0 pid=43921)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(Worker_TP0_EP0 pid=43921)     self._target(*self._args, **self._kwargs)
(Worker_TP0_EP0 pid=43921)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 317, in ffn_worker_loop
(Worker_TP0_EP0 pid=43921)     is_ubatch = self.model_runner.connector.recv_is_ubatch()
(Worker_TP0_EP0 pid=43921)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=43921)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/distributed/NPUP2PAFDConnector.py", line 500, in recv_is_ubatch
(Worker_TP0_EP0 pid=43921)     rank_size = torch.distributed.recv(size_tensor, src=src, group=self.p2p_pg)
(Worker_TP0_EP0 pid=43921)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=43921)   File "/usr/local/lib/python3.11/site-packages/torch/distributed/c10d_logger.py", line 81, in wrapper
(Worker_TP0_EP0 pid=43921)     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=43921)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=43921)   File "/usr/local/lib/python3.11/site-packages/torch/distributed/distributed_c10d.py", line 2517, in recv
(Worker_TP0_EP0 pid=43921)     work = irecv(tensor, src=src, group=group, tag=tag, group_src=group_src)
(Worker_TP0_EP0 pid=43921)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=43921)   File "/usr/local/lib/python3.11/site-packages/torch/distributed/distributed_c10d.py", line 2455, in irecv
(Worker_TP0_EP0 pid=43921)     return group.recv([tensor], group_src, tag)
(Worker_TP0_EP0 pid=43921)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=43921) RuntimeError: create_config:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:148 HCCL function error: hcclCommInitRootInfoConfig(numRanks, &rootInfo, rank, config, &(comm->hcclComm_)), error code is 1
(Worker_TP0_EP0 pid=43921) [ERROR] 2026-01-28-10:03:26 (PID:43921, Device:0, RankID:-1) ERR02200 DIST call hccl api failed.
(Worker_TP0_EP0 pid=43921) 
(Worker_TP1_EP1 pid=43926) ERROR 01-28 10:03:26 [worker.py:320] FFN worker loop error: create_config:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:148 HCCL function error: hcclCommInitRootInfoConfig(numRanks, &rootInfo, rank, config, &(comm->hcclComm_)), error code is 1
(Worker_TP1_EP1 pid=43926) ERROR 01-28 10:03:26 [worker.py:320] [ERROR] 2026-01-28-10:03:26 (PID:43926, Device:1, RankID:-1) ERR02200 DIST call hccl api failed.
(Worker_TP1_EP1 pid=43926) ERROR 01-28 10:03:26 [worker.py:320] 
(Worker_TP1_EP1 pid=43926) Exception in thread Thread-3 (ffn_worker_loop):
(Worker_TP1_EP1 pid=43926) Traceback (most recent call last):
(Worker_TP1_EP1 pid=43926)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP1_EP1 pid=43926)     self.run()
(Worker_TP1_EP1 pid=43926)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(Worker_TP1_EP1 pid=43926)     self._target(*self._args, **self._kwargs)
(Worker_TP1_EP1 pid=43926)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 317, in ffn_worker_loop
(Worker_TP1_EP1 pid=43926)     is_ubatch = self.model_runner.connector.recv_is_ubatch()
(Worker_TP1_EP1 pid=43926)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=43926)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/distributed/NPUP2PAFDConnector.py", line 500, in recv_is_ubatch
(Worker_TP1_EP1 pid=43926)     rank_size = torch.distributed.recv(size_tensor, src=src, group=self.p2p_pg)
(Worker_TP1_EP1 pid=43926)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=43926)   File "/usr/local/lib/python3.11/site-packages/torch/distributed/c10d_logger.py", line 81, in wrapper
(Worker_TP1_EP1 pid=43926)     return func(*args, **kwargs)
(Worker_TP1_EP1 pid=43926)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=43926)   File "/usr/local/lib/python3.11/site-packages/torch/distributed/distributed_c10d.py", line 2517, in recv
(Worker_TP1_EP1 pid=43926)     work = irecv(tensor, src=src, group=group, tag=tag, group_src=group_src)
(Worker_TP1_EP1 pid=43926)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=43926)   File "/usr/local/lib/python3.11/site-packages/torch/distributed/distributed_c10d.py", line 2455, in irecv
(Worker_TP1_EP1 pid=43926)     return group.recv([tensor], group_src, tag)
(Worker_TP1_EP1 pid=43926)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=43926) RuntimeError: create_config:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:148 HCCL function error: hcclCommInitRootInfoConfig(numRanks, &rootInfo, rank, config, &(comm->hcclComm_)), error code is 1
(Worker_TP1_EP1 pid=43926) [ERROR] 2026-01-28-10:03:26 (PID:43926, Device:1, RankID:-1) ERR02200 DIST call hccl api failed.

启动命令：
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