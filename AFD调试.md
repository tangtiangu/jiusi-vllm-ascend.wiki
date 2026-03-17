A侧日志：
(EngineCore_DP0 pid=459581) ttg moe_gating_top_k is tensor([ True, False,  True, False,  True, False,  True, False,  True, False,
(EngineCore_DP0 pid=459581)          True, False,  True, False,  True, False,  True, False,  True, False,
(EngineCore_DP0 pid=459581)          True, False,  True, False,  True, False,  True, False,  True, False,
(EngineCore_DP0 pid=459581)          True, False,  True, False,  True, False,  True, False,  True, False,
(EngineCore_DP0 pid=459581)          True, False,  True, False,  True, False,  True, False,  True, False,
(EngineCore_DP0 pid=459581)          True, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False],
(EngineCore_DP0 pid=459581)        device='npu:0'), current_index: 52
(EngineCore_DP0 pid=459581) ttg reset_all_false moe_gating_top_k: tensor([False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False],
(EngineCore_DP0 pid=459581)        device='npu:0')
(EngineCore_DP0 pid=459581) INFO 03-17 10:13:43 [model_runner_v1.py:804] Running batch with cudagraph_mode: FULL, batch_descriptor: BatchDescriptor(num_tokens=20, num_reqs=20, uniform=True, has_lora=False), should_ubatch: False, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=459581) ubatch_slices is None
(EngineCore_DP0 pid=459581) INFO 03-17 10:13:43 [model_runner_v1.py:1659] execute_model ubatch_slices is None
(EngineCore_DP1 pid=459582) INFO 03-17 10:13:43 [model_runner_v1.py:2568] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=459581) INFO 03-17 10:13:43 [model_runner_v1.py:1720] afd_connector.rank send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_warmup: False, ubatch_slices: None
(EngineCore_DP1 pid=459582) INFO 03-17 10:13:43 [model_runner_v1.py:2598] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP1 pid=459582) forward_context.cudagraph_runtime_mode in _generate_dummy_run_hidden_states is FULL
(EngineCore_DP1 pid=459582) forward_context.capturing in _generate_dummy_run_hidden_states is False
(EngineCore_DP1 pid=459582) attn_dummy_run_call_cnt is 496
(EngineCore_DP0 pid=459581) ttg moe_gating_top_k is tensor([ True, False,  True, False,  True, False,  True, False,  True, False,
(EngineCore_DP0 pid=459581)          True, False,  True, False,  True, False,  True, False,  True, False,
(EngineCore_DP0 pid=459581)          True, False,  True, False,  True, False,  True, False,  True, False,
(EngineCore_DP0 pid=459581)          True, False,  True, False,  True, False,  True, False,  True, False,
(EngineCore_DP0 pid=459581)          True, False,  True, False,  True, False,  True, False,  True, False,
(EngineCore_DP0 pid=459581)          True, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False],
(EngineCore_DP0 pid=459581)        device='npu:0'), current_index: 52
(EngineCore_DP0 pid=459581) ttg reset_all_false moe_gating_top_k: tensor([False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False],
(EngineCore_DP0 pid=459581)        device='npu:0')
(EngineCore_DP0 pid=459581) INFO 03-17 10:13:43 [model_runner_v1.py:804] Running batch with cudagraph_mode: FULL, batch_descriptor: BatchDescriptor(num_tokens=20, num_reqs=20, uniform=True, has_lora=False), should_ubatch: False, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=459581) ubatch_slices is None
(EngineCore_DP0 pid=459581) INFO 03-17 10:13:43 [model_runner_v1.py:1659] execute_model ubatch_slices is None
(EngineCore_DP1 pid=459582) INFO 03-17 10:13:43 [model_runner_v1.py:2568] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=459581) INFO 03-17 10:13:43 [model_runner_v1.py:1720] afd_connector.rank send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_warmup: False, ubatch_slices: None
(EngineCore_DP1 pid=459582) INFO 03-17 10:13:43 [model_runner_v1.py:2598] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP1 pid=459582) forward_context.cudagraph_runtime_mode in _generate_dummy_run_hidden_states is FULL
(EngineCore_DP1 pid=459582) forward_context.capturing in _generate_dummy_run_hidden_states is False
(EngineCore_DP1 pid=459582) attn_dummy_run_call_cnt is 497
(EngineCore_DP0 pid=459581) ttg moe_gating_top_k is tensor([ True, False,  True, False,  True, False,  True, False,  True, False,
(EngineCore_DP0 pid=459581)          True, False,  True, False,  True, False,  True, False,  True, False,
(EngineCore_DP0 pid=459581)          True, False,  True, False,  True, False,  True, False,  True, False,
(EngineCore_DP0 pid=459581)          True, False,  True, False,  True, False,  True, False,  True, False,
(EngineCore_DP0 pid=459581)          True, False,  True, False,  True, False,  True, False,  True, False,
(EngineCore_DP0 pid=459581)          True, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False],
(EngineCore_DP0 pid=459581)        device='npu:0'), current_index: 52
(EngineCore_DP0 pid=459581) ttg reset_all_false moe_gating_top_k: tensor([False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False,
(EngineCore_DP0 pid=459581)         False, False, False, False, False, False, False, False, False, False],
(EngineCore_DP0 pid=459581)        device='npu:0')
(EngineCore_DP0 pid=459581) INFO 03-17 10:13:43 [model_runner_v1.py:804] Running batch with cudagraph_mode: FULL, batch_descriptor: BatchDescriptor(num_tokens=20, num_reqs=20, uniform=True, has_lora=False), should_ubatch: False, num_tokens_across_dp: tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=459581) ubatch_slices is None
(EngineCore_DP0 pid=459581) INFO 03-17 10:13:43 [model_runner_v1.py:1659] execute_model ubatch_slices is None
(EngineCore_DP1 pid=459582) INFO 03-17 10:13:43 [model_runner_v1.py:2568] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=459581) INFO 03-17 10:13:43 [model_runner_v1.py:1720] afd_connector.rank send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_warmup: False, ubatch_slices: None
(EngineCore_DP1 pid=459582) INFO 03-17 10:13:43 [model_runner_v1.py:2598] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False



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
