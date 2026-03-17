A侧日志：
(EngineCore_DP0 pid=440477) INFO 03-17 09:34:13 [model_runner_v1.py:804] Running batch with cudagraph_mode: NONE, batch_descriptor: BatchDescriptor(num_tokens=20, num_reqs=None, uniform=False, has_lora=False), should_ubatch: True, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=440478) INFO 03-17 09:34:13 [model_runner_v1.py:804] Running batch with cudagraph_mode: NONE, batch_descriptor: BatchDescriptor(num_tokens=20, num_reqs=None, uniform=False, has_lora=False), should_ubatch: True, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=440477) ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=440478) ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 19, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=440477) INFO 03-17 09:34:13 [model_runner_v1.py:2291] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=440477) INFO 03-17 09:34:13 [model_runner_v1.py:1659] execute_model ubatch_slices is [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=440478) INFO 03-17 09:34:13 [model_runner_v1.py:2291] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 19, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=440478) INFO 03-17 09:34:13 [model_runner_v1.py:1659] execute_model ubatch_slices is [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 19, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=440477) INFO 03-17 09:34:13 [model_runner_v1.py:1720] afd_connector.rank send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), 1: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)}, is_warmup: False, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=440478) INFO 03-17 09:34:13 [model_runner_v1.py:1720] afd_connector.rank send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), 1: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)}, is_warmup: False, ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 19, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=440477) ttg moe_gating_top_k is tensor([False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False],
(EngineCore_DP0 pid=440477)        device='npu:0'), current_index: 26
(EngineCore_DP1 pid=440478) ttg moe_gating_top_k is tensor([False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False],
(EngineCore_DP1 pid=440478)        device='npu:0'), current_index: 26
(EngineCore_DP0 pid=440477) ttg reset_all_false moe_gating_top_k: tensor([False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=440477)         False, False, False, False, False, False, False, False, False, False],
(EngineCore_DP0 pid=440477)        device='npu:0')
(EngineCore_DP1 pid=440478) ttg reset_all_false moe_gating_top_k: tensor([False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP1 pid=440478)         False, False, False, False, False, False, False, False, False, False],
(EngineCore_DP1 pid=440478)        device='npu:0')
(EngineCore_DP0 pid=440477) INFO 03-17 09:34:14 [mo

启动命令：
ASCEND_RT_VISIBLE_DEVICES=4,5 vllm serve /home/ttg/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
	--enable-dbo \
	--ubatch-size 2 \
	--dbo-prefill-token-threshold 12 \
	--dbo-decode-token-threshold 2 \
    --max-model-len 4096 \
	--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
	--additional-config '{"enable_force_load_balance": "True"}' \
    --afd-config '{"afd_connector":"camp2pconnector", "afd_role": "attention", "num_afd_stages":"2","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29555"}'



$ FFN
ASCEND_RT_VISIBLE_DEVICES=6,7 vllm serve /home/ttg/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \--ubatch-size 2 \
	--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
	--additional-config '{"enable_force_load_balance": "True"}' \
    --afd-config '{"afd_connector":"camp2pconnector", "num_afd_stages":"2", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29555"}'
