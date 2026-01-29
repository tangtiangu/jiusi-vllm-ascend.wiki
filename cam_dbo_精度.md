A侧日志：
(EngineCore_DP0 pid=152712) INFO 01-29 15:25:39 [default_loader.py:308] Loading weights took 0.46 seconds
(EngineCore_DP1 pid=152713) INFO 01-29 15:25:40 [model_runner_v1.py:2553] Loading model weights took 1.7636 GB
(EngineCore_DP0 pid=152712) INFO 01-29 15:25:40 [model_runner_v1.py:2553] Loading model weights took 1.7636 GB
(EngineCore_DP0 pid=152712) INFO 01-29 15:25:41 [model_runner_v1.py:2316] dummy_run: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=152712) INFO 01-29 15:25:41 [model_runner_v1.py:2319] afd_connector.rank in dummy_run is 0
(EngineCore_DP1 pid=152713) INFO 01-29 15:25:41 [model_runner_v1.py:2316] dummy_run: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=152713) INFO 01-29 15:25:41 [model_runner_v1.py:2319] afd_connector.rank in dummy_run is 1
(EngineCore_DP0 pid=152712) INFO 01-29 15:25:45 [model_runner_v1.py:2321] afd_connector.rank in dummy_run is 0, should_ubatch in dummy_run  is True
(EngineCore_DP0 pid=152712) INFO 01-29 15:25:45 [model_runner_v1.py:2442] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=152712) INFO 01-29 15:25:45 [model_runner_v1.py:2171] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=152712) INFO 01-29 15:25:45 [model_runner_v1.py:2126] ttg generate_dummy_run_hidden_states input_ids: tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
(EngineCore_DP0 pid=152712) INFO 01-29 15:25:45 [model_runner_v1.py:2126]        device='npu:0', dtype=torch.int32)
(EngineCore_DP0 pid=152712) [2026-01-29 15:25:45] INFO npu_ubatch_wrapper.py:363: ttg ubatch_wrapper call: ubatch_slices is [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=152712) [2026-01-29 15:25:45] INFO npu_ubatch_wrapper.py:408: ttg ubatch_wrapper make_afd_ubatch_metadata, afd_metadata: AFDMetadata(afd_tokens_start_loc=[0, 10], afd_reqs_start_loc=[0, 10], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffcb5c05210>, afd_tokens_lens=[10, 10], num_of_stages=2, input_ids_list=[tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0], device='npu:0', dtype=torch.int32), tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0], device='npu:0', dtype=torch.int32)], positions_list=[tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0], device='npu:0'), tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0], device='npu:0')], inputs_embeds_list=[None, None], intermediate_tensors_list=[None, None], attn_metadata_list=[None, None], dp_metadata_list=[DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)])
(EngineCore_DP0 pid=152712) [2026-01-29 15:25:45] INFO npu_ubatch_wrapper.py:444: ttg start run_ubatchs, ubatch_metadata.len : 2
(EngineCore_DP0 pid=152712) [2026-01-29 15:25:45] INFO npu_ubatch_wrapper.py:217: ttg start ubatch thread
(EngineCore_DP0 pid=152712) [2026-01-29 15:25:45] INFO npu_ubatch_wrapper.py:217: ttg start ubatch thread
(EngineCore_DP1 pid=152713) INFO 01-29 15:25:46 [model_runner_v1.py:2321] afd_connector.rank in dummy_run is 1, should_ubatch in dummy_run  is True
(EngineCore_DP1 pid=152713) INFO 01-29 15:25:46 [model_runner_v1.py:2442] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=152713) INFO 01-29 15:25:46 [model_runner_v1.py:2171] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=152713) INFO 01-29 15:25:46 [model_runner_v1.py:2126] ttg generate_dummy_run_hidden_states input_ids: tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0],
(EngineCore_DP1 pid=152713) INFO 01-29 15:25:46 [model_runner_v1.py:2126]        device='npu:0', dtype=torch.int32)
(EngineCore_DP1 pid=152713) [2026-01-29 15:25:46] INFO npu_ubatch_wrapper.py:363: ttg ubatch_wrapper call: ubatch_slices is [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=152713) [2026-01-29 15:25:46] INFO npu_ubatch_wrapper.py:408: ttg ubatch_wrapper make_afd_ubatch_metadata, afd_metadata: AFDMetadata(afd_tokens_start_loc=[0, 10], afd_reqs_start_loc=[0, 10], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffca2bb7bd0>, afd_tokens_lens=[10, 10], num_of_stages=2, input_ids_list=[tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0], device='npu:0', dtype=torch.int32), tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0], device='npu:0', dtype=torch.int32)], positions_list=[tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0], device='npu:0'), tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0], device='npu:0')], inputs_embeds_list=[None, None], intermediate_tensors_list=[None, None], attn_metadata_list=[None, None], dp_metadata_list=[DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)])
(EngineCore_DP1 pid=152713) [2026-01-29 15:25:46] INFO npu_ubatch_wrapper.py:444: ttg start run_ubatchs, ubatch_metadata.len : 2
(EngineCore_DP1 pid=152713) [2026-01-29 15:25:46] INFO npu_ubatch_wrapper.py:217: ttg start ubatch thread
(EngineCore_DP1 pid=152713) [2026-01-29 15:25:46] INFO npu_ubatch_wrapper.py:217: ttg start ubatch thread
(EngineCore_DP0 pid=152712) INFO 01-29 15:25:46 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0, 10] stage_idx:0, hidden_states:torch.Size([10, 2048])
(EngineCore_DP0 pid=152712) INFO 01-29 15:25:46 [deepseek_v2.py:1610] forward_m2n layer id: 1, start send_attn_output
(EngineCore_DP0 pid=152712) /home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py:659: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1578.)
(EngineCore_DP0 pid=152712)   object_tensor = torch.frombuffer(pickle.dumps(obj), dtype=torch.uint8)
(EngineCore_DP0 pid=152712) INFO 01-29 15:25:46 [deepseek_v2.py:1624] forward_m2n layer id: 1, start apply_dbo_yield
(EngineCore_DP0 pid=152712) INFO 01-29 15:25:46 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0, 10] stage_idx:1, hidden_states:torch.Size([10, 2048])
(EngineCore_DP0 pid=152712) INFO 01-29 15:25:46 [deepseek_v2.py:1610] forward_m2n layer id: 1, start send_attn_output
(EngineCore_DP1 pid=152713) INFO 01-29 15:25:46 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0, 10] stage_idx:0, hidden_states:torch.Size([10, 2048])
(EngineCore_DP1 pid=152713) INFO 01-29 15:25:46 [deepseek_v2.py:1610] forward_m2n layer id: 1, start send_attn_output
(EngineCore_DP1 pid=152713) /home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py:659: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1578.)
(EngineCore_DP1 pid=152713)   object_tensor = torch.frombuffer(pickle.dumps(obj), dtype=torch.uint8)
(EngineCore_DP1 pid=152713) INFO 01-29 15:25:46 [deepseek_v2.py:1624] forward_m2n layer id: 1, start apply_dbo_yield
(EngineCore_DP1 pid=152713) INFO 01-29 15:25:46 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0, 10] stage_idx:1, hidden_states:torch.Size([10, 2048])
(EngineCore_DP1 pid=152713) INFO 01-29 15:25:46 [deepseek_v2.py:1610] forward_m2n layer id: 1, start send_attn_output

F侧日志：
(Worker_TP0_EP0 pid=152979) INFO 01-29 15:25:44 [default_loader.py:308] Loading weights took 3.99 seconds
(Worker_TP0_EP0 pid=152979) INFO 01-29 15:25:45 [model_runner_v1.py:2553] Loading model weights took 14.7056 GB
(Worker_TP1_EP1 pid=152984) INFO 01-29 15:25:45 [model_runner_v1.py:2553] Loading model weights took 14.7056 GB
[2026-01-29 15:25:45] INFO afd_ffn_server.py:52: AFD FFN Server started, workers running...
(Worker_TP1_EP1 pid=152984) INFO 01-29 15:25:45 [worker.py:311] FFN worker loop started
(Worker_TP0_EP0 pid=152979) INFO 01-29 15:25:45 [worker.py:311] FFN worker loop started
(Worker_TP1_EP1 pid=152984) INFO 01-29 15:25:45 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=152979) INFO 01-29 15:25:45 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=152979) ffn_forward,is_ubatch is True
(Worker_TP1_EP1 pid=152984) ffn_forward,is_ubatch is True
(Worker_TP0_EP0 pid=152979) npup2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP0_EP0 pid=152979) start exec compute_ffn_output ,layer id is 1
(Worker_TP1_EP1 pid=152984) npup2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP1_EP1 pid=152984) start exec compute_ffn_output ,layer id is 1
(Worker_TP1_EP1 pid=152984) finish exec compute_ffn_output ,layer id is 1
(Worker_TP1_EP1 pid=152984) start send_ffn_output,layer id is 1,ubatch_idx is 0
(Worker_TP0_EP0 pid=152979) finish exec compute_ffn_output ,layer id is 1
(Worker_TP0_EP0 pid=152979) start send_ffn_output,layer id is 1,ubatch_idx is 0
(Worker_TP1_EP1 pid=152984) WARNING 01-29 15:25:47 [warnings.py:110] /home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py:659: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1578.)
(Worker_TP0_EP0 pid=152979) WARNING 01-29 15:25:47 [warnings.py:110] /home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py:659: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1578.)


拉起脚本：
ASCEND_RT_VISIBLE_DEVICES=0,1 vllm serve /home/t00791201/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
	--enable-dbo \
	--ubatch-size 2\
	--dbo-prefill-token-threshold 2 \
	--dbo-decode-token-threshold 2 \
    --enforce-eager \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"npup2pconnector", "afd_role": "attention", "num_afd_stages":"2","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "False", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=2,3 python -m vllm.entrypoints.afd_ffn_server /home/t00791201/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
	--ubatch-size 2\
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
    --afd-config '{"afd_connector":"npup2pconnector", "num_afd_stages":"2", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "False", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_ffn_eager_cam.log
