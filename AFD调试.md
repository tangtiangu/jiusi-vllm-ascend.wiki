(EngineCore_DP0 pid=59912) INFO 03-24 11:52:56 [model_runner_v1.py:2564] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=59913) INFO 03-24 11:52:56 [model_runner_v1.py:2564] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=59912) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP0 pid=59912) INFO 03-24 11:53:00 [model_runner_v1.py:2594] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP1 pid=59913) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP1 pid=59913) INFO 03-24 11:53:00 [model_runner_v1.py:2594] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP0 pid=59912) INFO 03-24 11:53:00 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:0 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:0 start compute_attn_output
(EngineCore_DP1 pid=59913) INFO 03-24 11:53:00 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:0 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:0 start compute_attn_output
(EngineCore_DP0 pid=59912) INFO 03-24 11:53:00 [deepseek_v2.py:1448] ttg layer_idx: 0, compute_attn_output A
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:0 finish compute_attn_output
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:0, compute_gate:0, start send_attn_output
(EngineCore_DP0 pid=59912) [2026-03-24 11:53:00] INFO CAMP2PAFDConnector.py:266: Compute gate for layer_idx: 0, topk_weights: None, topk_idx: None
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:0, compute_gate:0, finish send_attn_output
(EngineCore_DP0 pid=59912) INFO 03-24 11:53:00 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:1 start compute_attn_output
(EngineCore_DP0 pid=59912) INFO 03-24 11:53:00 [deepseek_v2.py:1448] ttg layer_idx: 1, compute_attn_output A
(EngineCore_DP0 pid=59912) INFO 03-24 11:53:00 [deepseek_v2.py:1450] ttg layer_idx: 1, compute_attn_output B
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:1 finish compute_attn_output
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:1, compute_gate:1, start send_attn_output
(EngineCore_DP1 pid=59913) INFO 03-24 11:53:00 [deepseek_v2.py:1448] ttg layer_idx: 0, compute_attn_output A
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:0 finish compute_attn_output
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:0, compute_gate:0, start send_attn_output
(EngineCore_DP1 pid=59913) [2026-03-24 11:53:00] INFO CAMP2PAFDConnector.py:266: Compute gate for layer_idx: 0, topk_weights: None, topk_idx: None
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:0, compute_gate:0, finish send_attn_output
(EngineCore_DP1 pid=59913) INFO 03-24 11:53:00 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:1 start compute_attn_output
(EngineCore_DP1 pid=59913) INFO 03-24 11:53:00 [deepseek_v2.py:1448] ttg layer_idx: 1, compute_attn_output A
(EngineCore_DP1 pid=59913) INFO 03-24 11:53:00 [deepseek_v2.py:1450] ttg layer_idx: 1, compute_attn_output B
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:1 finish compute_attn_output
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:1, compute_gate:1, start send_attn_output
[rank0]:[W324 11:53:02.428694930 compiler_depend.ts:164] Warning: Device do not support double dtype now, dtype cast replace with float. (function operator())
(EngineCore_DP0 pid=59912) [2026-03-24 11:53:02] INFO CAMP2PAFDConnector.py:266: Compute gate for layer_idx: 1, topk_weights: tensor([[0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP0 pid=59912)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206]],
(EngineCore_DP0 pid=59912)        device='npu:0'), topk_idx: tensor([[ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59912)         [ 4, 25, 57, 55, 26, 56, 24, 60]], device='npu:0', dtype=torch.int32)
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:1, compute_gate:1, finish send_attn_output
(EngineCore_DP0 pid=59912) INFO 03-24 11:53:02 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:2 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:2 start compute_attn_output
(EngineCore_DP0 pid=59912) INFO 03-24 11:53:02 [deepseek_v2.py:1448] ttg layer_idx: 2, compute_attn_output A
(EngineCore_DP0 pid=59912) INFO 03-24 11:53:02 [deepseek_v2.py:1450] ttg layer_idx: 2, compute_attn_output B
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:2 finish compute_attn_output
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:2, compute_gate:1, start send_attn_output
[rank1]:[W324 11:53:02.457377510 compiler_depend.ts:164] Warning: Device do not support double dtype now, dtype cast replace with float. (function operator())
(EngineCore_DP1 pid=59913) [2026-03-24 11:53:02] INFO CAMP2PAFDConnector.py:266: Compute gate for layer_idx: 1, topk_weights: tensor([[0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206],
(EngineCore_DP1 pid=59913)         [0.2324, 0.0564, 0.0479, 0.0364, 0.0300, 0.0273, 0.0208, 0.0206]],
(EngineCore_DP1 pid=59913)        device='npu:0'), topk_idx: tensor([[ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59913)         [ 4, 25, 57, 55, 26, 56, 24, 60]], device='npu:0', dtype=torch.int32)
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:1, compute_gate:1, finish send_attn_output
(EngineCore_DP1 pid=59913) INFO 03-24 11:53:02 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:2 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:2 start compute_attn_output
(EngineCore_DP1 pid=59913) INFO 03-24 11:53:02 [deepseek_v2.py:1448] ttg layer_idx: 2, compute_attn_output A
(EngineCore_DP1 pid=59913) INFO 03-24 11:53:02 [deepseek_v2.py:1450] ttg layer_idx: 2, compute_attn_output B
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:2 finish compute_attn_output
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:2, compute_gate:1, start send_attn_output
(EngineCore_DP1 pid=59913) [2026-03-24 11:53:03] INFO CAMP2PAFDConnector.py:266: Compute gate for layer_idx: 2, topk_weights: tensor([[0.2031, 0.1436, 0.1084, 0.1035, 0.0281, 0.0186, 0.0157, 0.0148],
(EngineCore_DP1 pid=59913)         [0.2031, 0.1436, 0.1084, 0.1035, 0.0281, 0.0186, 0.0157, 0.0148],
(EngineCore_DP1 pid=59913)         [0.2031, 0.1436, 0.1084, 0.1035, 0.0281, 0.0186, 0.0157, 0.0148],
(EngineCore_DP1 pid=59913)         [0.2031, 0.1436, 0.1084, 0.1035, 0.0281, 0.0186, 0.0157, 0.0148],
(EngineCore_DP1 pid=59913)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=59913)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=59913)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=59913)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=59913)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=59913)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=59913)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=59913)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=59913)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=59913)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=59913)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=59913)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=59913)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=59913)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=59913)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP1 pid=59913)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110]],
(EngineCore_DP1 pid=59913)        device='npu:0'), topk_idx: tensor([[46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59913)         [46,  8,  0, 19, 38, 51, 47, 60]], device='npu:0', dtype=torch.int32)
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:2, compute_gate:1, finish send_attn_output
(EngineCore_DP0 pid=59912) [2026-03-24 11:53:03] INFO CAMP2PAFDConnector.py:266: Compute gate for layer_idx: 2, topk_weights: tensor([[0.2031, 0.1436, 0.1084, 0.1035, 0.0281, 0.0186, 0.0157, 0.0148],
(EngineCore_DP0 pid=59912)         [0.2031, 0.1436, 0.1084, 0.1035, 0.0281, 0.0186, 0.0157, 0.0148],
(EngineCore_DP0 pid=59912)         [0.2031, 0.1436, 0.1084, 0.1035, 0.0281, 0.0186, 0.0157, 0.0148],
(EngineCore_DP0 pid=59912)         [0.2031, 0.1436, 0.1084, 0.1035, 0.0281, 0.0186, 0.0157, 0.0148],
(EngineCore_DP0 pid=59912)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=59912)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=59912)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=59912)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=59912)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=59912)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=59912)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=59912)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=59912)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=59912)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=59912)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=59912)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=59912)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=59912)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=59912)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110],
(EngineCore_DP0 pid=59912)         [0.2695, 0.1738, 0.1377, 0.0942, 0.0203, 0.0173, 0.0116, 0.0110]],
(EngineCore_DP0 pid=59912)        device='npu:0'), topk_idx: tensor([[46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59913) INFO 03-24 11:53:03 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:3 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59912)         [46,  8,  0, 19, 38, 51, 47, 60]], device='npu:0', dtype=torch.int32)
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:3 start compute_attn_output
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:2, compute_gate:1, finish send_attn_output
(EngineCore_DP0 pid=59912) INFO 03-24 11:53:03 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:3 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:3 start compute_attn_output
(EngineCore_DP1 pid=59913) INFO 03-24 11:53:03 [deepseek_v2.py:1448] ttg layer_idx: 3, compute_attn_output A
(EngineCore_DP1 pid=59913) INFO 03-24 11:53:03 [deepseek_v2.py:1450] ttg layer_idx: 3, compute_attn_output B
(EngineCore_DP0 pid=59912) INFO 03-24 11:53:03 [deepseek_v2.py:1448] ttg layer_idx: 3, compute_attn_output A
(EngineCore_DP0 pid=59912) INFO 03-24 11:53:03 [deepseek_v2.py:1450] ttg layer_idx: 3, compute_attn_output B
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:3 finish compute_attn_output
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:3 finish compute_attn_output
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:3, compute_gate:1, start send_attn_output
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:3, compute_gate:1, start send_attn_output
(EngineCore_DP0 pid=59912) [2026-03-24 11:53:03] INFO CAMP2PAFDConnector.py:266: Compute gate for layer_idx: 3, topk_weights: tensor([[0.1118, 0.0762, 0.0332, 0.0315, 0.0282, 0.0270, 0.0267, 0.0258],
(EngineCore_DP0 pid=59912)         [0.0732, 0.0630, 0.0522, 0.0457, 0.0410, 0.0400, 0.0334, 0.0298],
(EngineCore_DP0 pid=59912)         [0.0859, 0.0398, 0.0396, 0.0381, 0.0334, 0.0330, 0.0330, 0.0322],
(EngineCore_DP0 pid=59912)         [0.0532, 0.0491, 0.0488, 0.0447, 0.0410, 0.0386, 0.0359, 0.0334],
(EngineCore_DP0 pid=59912)         [0.0952, 0.0854, 0.0645, 0.0557, 0.0530, 0.0417, 0.0304, 0.0276],
(EngineCore_DP0 pid=59912)         [0.0913, 0.0598, 0.0381, 0.0374, 0.0352, 0.0303, 0.0281, 0.0280],
(EngineCore_DP0 pid=59912)         [0.0559, 0.0554, 0.0500, 0.0479, 0.0459, 0.0449, 0.0422, 0.0330],
(EngineCore_DP0 pid=59912)         [0.0674, 0.0613, 0.0571, 0.0544, 0.0500, 0.0471, 0.0403, 0.0359],
(EngineCore_DP0 pid=59912)         [0.0840, 0.0767, 0.0693, 0.0684, 0.0544, 0.0496, 0.0461, 0.0310],
(EngineCore_DP0 pid=59912)         [0.1338, 0.0879, 0.0654, 0.0342, 0.0309, 0.0295, 0.0278, 0.0270],
(EngineCore_DP0 pid=59912)         [0.1328, 0.0884, 0.0693, 0.0337, 0.0327, 0.0308, 0.0273, 0.0270],
(EngineCore_DP0 pid=59912)         [0.1211, 0.0845, 0.0364, 0.0317, 0.0300, 0.0280, 0.0262, 0.0260],
(EngineCore_DP0 pid=59912)         [0.0806, 0.0703, 0.0535, 0.0444, 0.0444, 0.0417, 0.0330, 0.0315],
(EngineCore_DP0 pid=59912)         [0.0957, 0.0435, 0.0408, 0.0366, 0.0364, 0.0332, 0.0325, 0.0322],
(EngineCore_DP0 pid=59912)         [0.0747, 0.0669, 0.0618, 0.0488, 0.0378, 0.0320, 0.0317, 0.0306],
(EngineCore_DP0 pid=59912)         [0.0962, 0.0786, 0.0723, 0.0496, 0.0444, 0.0356, 0.0337, 0.0332],
(EngineCore_DP0 pid=59912)         [0.0894, 0.0640, 0.0525, 0.0356, 0.0339, 0.0286, 0.0275, 0.0253],
(EngineCore_DP0 pid=59912)         [0.1167, 0.0586, 0.0442, 0.0356, 0.0334, 0.0320, 0.0320, 0.0264],
(EngineCore_DP0 pid=59912)         [0.0928, 0.0811, 0.0613, 0.0396, 0.0393, 0.0383, 0.0376, 0.0344],
(EngineCore_DP0 pid=59912)         [0.0820, 0.0554, 0.0493, 0.0330, 0.0315, 0.0315, 0.0310, 0.0308]],
(EngineCore_DP0 pid=59912)        device='npu:0'), topk_idx: tensor([[22, 55,  9, 45, 54, 28, 51, 23],
(EngineCore_DP0 pid=59912)         [22, 55, 45,  5, 59,  9, 12, 54],
(EngineCore_DP0 pid=59912)         [55, 45, 22, 36,  5, 24,  9, 11],
(EngineCore_DP0 pid=59912)         [ 9, 45,  1, 55, 42,  7, 46, 22],
(EngineCore_DP0 pid=59912)         [55, 45,  9, 22,  5,  1, 54, 13],
(EngineCore_DP0 pid=59912)         [22, 55, 63, 34,  9,  7,  5, 35],
(EngineCore_DP0 pid=59912)         [45, 55, 13,  9, 25,  1,  5, 42],
(EngineCore_DP0 pid=59912)         [22, 45, 55,  5, 15,  9,  1, 41],
(EngineCore_DP0 pid=59912)         [22,  9, 55, 45,  5,  1, 18, 48],
(EngineCore_DP0 pid=59912)         [22, 55, 45, 42,  9, 60, 13,  1],
(EngineCore_DP0 pid=59912)         [55, 45, 22, 25, 35,  9, 15, 31],
(EngineCore_DP0 pid=59912)         [22, 55,  9, 45, 54, 28,  1, 51],
(EngineCore_DP0 pid=59912)         [22, 55, 45,  5,  9, 59, 12, 54],
(EngineCore_DP1 pid=59913) [2026-03-24 11:53:03] INFO CAMP2PAFDConnector.py:266: Compute gate for layer_idx: 3, topk_weights: tensor([[0.1118, 0.0762, 0.0332, 0.0315, 0.0282, 0.0270, 0.0267, 0.0258],
(EngineCore_DP0 pid=59912)         [55, 22, 45,  9, 36,  1,  5, 24],
(EngineCore_DP1 pid=59913)         [0.0732, 0.0630, 0.0522, 0.0457, 0.0410, 0.0400, 0.0334, 0.0298],
(EngineCore_DP0 pid=59912)         [ 1,  9, 45, 55, 22, 46,  7,  5],
(EngineCore_DP1 pid=59913)         [0.0859, 0.0398, 0.0396, 0.0381, 0.0334, 0.0330, 0.0330, 0.0322],
(EngineCore_DP0 pid=59912)         [22, 55, 45, 13,  9,  1,  7,  5],
(EngineCore_DP1 pid=59913)         [0.0532, 0.0491, 0.0488, 0.0447, 0.0410, 0.0386, 0.0359, 0.0334],
(EngineCore_DP0 pid=59912)         [55, 45, 22,  9,  5, 46,  1, 48],
(EngineCore_DP1 pid=59913)         [0.0952, 0.0854, 0.0645, 0.0557, 0.0530, 0.0417, 0.0304, 0.0276],
(EngineCore_DP0 pid=59912)         [22, 55,  9, 45,  1, 23, 59, 34],
(EngineCore_DP1 pid=59913)         [0.0913, 0.0598, 0.0381, 0.0374, 0.0352, 0.0303, 0.0281, 0.0280],
(EngineCore_DP0 pid=59912)         [45, 22, 55, 23,  9,  1, 42,  7],
(EngineCore_DP1 pid=59913)         [0.0559, 0.0554, 0.0500, 0.0479, 0.0459, 0.0449, 0.0422, 0.0330],
(EngineCore_DP0 pid=59912)         [55, 45, 22,  2,  9, 57, 60,  1]], device='npu:0', dtype=torch.int32)
(EngineCore_DP1 pid=59913)         [0.0674, 0.0613, 0.0571, 0.0544, 0.0500, 0.0471, 0.0403, 0.0359],
(EngineCore_DP1 pid=59913)         [0.0840, 0.0767, 0.0693, 0.0684, 0.0544, 0.0496, 0.0461, 0.0310],
(EngineCore_DP1 pid=59913)         [0.1338, 0.0879, 0.0654, 0.0342, 0.0309, 0.0295, 0.0278, 0.0270],
(EngineCore_DP1 pid=59913)         [0.1328, 0.0884, 0.0693, 0.0337, 0.0327, 0.0308, 0.0273, 0.0270],
(EngineCore_DP1 pid=59913)         [0.1211, 0.0845, 0.0364, 0.0317, 0.0300, 0.0280, 0.0262, 0.0260],
(EngineCore_DP1 pid=59913)         [0.0806, 0.0703, 0.0535, 0.0444, 0.0444, 0.0417, 0.0330, 0.0315],
(EngineCore_DP1 pid=59913)         [0.0957, 0.0435, 0.0408, 0.0366, 0.0364, 0.0332, 0.0325, 0.0322],
(EngineCore_DP1 pid=59913)         [0.0747, 0.0669, 0.0618, 0.0488, 0.0378, 0.0320, 0.0317, 0.0306],
(EngineCore_DP1 pid=59913)         [0.0962, 0.0786, 0.0723, 0.0496, 0.0444, 0.0356, 0.0337, 0.0332],
(EngineCore_DP1 pid=59913)         [0.0894, 0.0640, 0.0525, 0.0356, 0.0339, 0.0286, 0.0275, 0.0253],
(EngineCore_DP1 pid=59913)         [0.1167, 0.0586, 0.0442, 0.0356, 0.0334, 0.0320, 0.0320, 0.0264],
(EngineCore_DP1 pid=59913)         [0.0928, 0.0811, 0.0613, 0.0396, 0.0393, 0.0383, 0.0376, 0.0344],
(EngineCore_DP1 pid=59913)         [0.0820, 0.0554, 0.0493, 0.0330, 0.0315, 0.0315, 0.0310, 0.0308]],
(EngineCore_DP1 pid=59913)        device='npu:0'), topk_idx: tensor([[22, 55,  9, 45, 54, 28, 51, 23],
(EngineCore_DP1 pid=59913)         [22, 55, 45,  5, 59,  9, 12, 54],
(EngineCore_DP1 pid=59913)         [55, 45, 22, 36,  5, 24,  9, 11],
(EngineCore_DP1 pid=59913)         [ 9, 45,  1, 55, 42,  7, 46, 22],
(EngineCore_DP1 pid=59913)         [55, 45,  9, 22,  5,  1, 54, 13],
(EngineCore_DP1 pid=59913)         [22, 55, 63, 34,  9,  7,  5, 35],
(EngineCore_DP1 pid=59913)         [45, 55, 13,  9, 25,  1,  5, 42],
(EngineCore_DP1 pid=59913)         [22, 45, 55,  5, 15,  9,  1, 41],
(EngineCore_DP1 pid=59913)         [22,  9, 55, 45,  5,  1, 18, 48],
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:3, compute_gate:1, finish send_attn_output
(EngineCore_DP1 pid=59913)         [22, 55, 45, 42,  9, 60, 13,  1],
(EngineCore_DP1 pid=59913)         [55, 45, 22, 25, 35,  9, 15, 31],
(EngineCore_DP1 pid=59913)         [22, 55,  9, 45, 54, 28,  1, 51],
(EngineCore_DP1 pid=59913)         [22, 55, 45,  5,  9, 59, 12, 54],
(EngineCore_DP1 pid=59913)         [55, 22, 45,  9, 36,  1,  5, 24],
(EngineCore_DP1 pid=59913)         [ 1,  9, 45, 55, 22, 46,  7,  5],
(EngineCore_DP1 pid=59913)         [22, 55, 45, 13,  9,  1,  7,  5],
(EngineCore_DP1 pid=59913)         [55, 45, 22,  9,  5, 46,  1, 48],
(EngineCore_DP0 pid=59912) INFO 03-24 11:53:03 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:4 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=59913)         [22, 55,  9, 45,  1, 23, 59, 34],
(EngineCore_DP1 pid=59913)         [45, 22, 55, 23,  9,  1, 42,  7],
(EngineCore_DP1 pid=59913)         [55, 45, 22,  2,  9, 57, 60,  1]], device='npu:0', dtype=torch.int32)
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:4 start compute_attn_output
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:3, compute_gate:1, finish send_attn_output
(EngineCore_DP1 pid=59913) INFO 03-24 11:53:03 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:4 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=59912) INFO 03-24 11:53:03 [deepseek_v2.py:1448] ttg layer_idx: 4, compute_attn_output A
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:4 start compute_attn_output
(EngineCore_DP0 pid=59912) INFO 03-24 11:53:03 [deepseek_v2.py:1450] ttg layer_idx: 4, compute_attn_output B
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:4 finish compute_attn_output
(EngineCore_DP0 pid=59912) ttg forward_m2n layer_idx:4, compute_gate:1, start send_attn_output
(EngineCore_DP1 pid=59913) INFO 03-24 11:53:03 [deepseek_v2.py:1448] ttg layer_idx: 4, compute_attn_output A
(EngineCore_DP1 pid=59913) INFO 03-24 11:53:03 [deepseek_v2.py:1450] ttg layer_idx: 4, compute_attn_output B
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:4 finish compute_attn_output
(EngineCore_DP1 pid=59913) ttg forward_m2n layer_idx:4, compute_gate:1, start send_attn_output
[rank0]:[E324 12:02:14.870635640 compiler_depend.ts:444] operator():build/CMakeFiles/torch_npu.dir/compiler_depend.ts:52 NPU function error: call aclnnMaskedSelect failed, error code is 507014
[ERROR] 2026-03-24-12:02:14 (PID:59912, Device:0, RankID:-1) ERR00100 PTA call acl api failed
[Error]: The aicore execution times out. 
        Rectify the fault based on the error information in the ascend log.
EZ9999: Inner Error!
EZ9999[PID: 59912] 2026-03-24-12:02:14.526.184 (EZ9999):  The error from device(chipId:2, dieId:0), serial number is 5, there is an exception of fftsplus aivector error, core id is 0, error code = 0, dump info: pc start: 0x12c0812b8000, current: 0x12c0812b87d8, vec error info: 0x5b0ba24f06, mte error info: 0x3606000069, ifu error info: 0x4ec481a234400, ccu error info: 0x8e430204700109e2, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100004080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
        TraceBack (most recent call last):
       The extend info: errcode:(0, 0, 0) errorStr: timeout or trap error. fixp_error0 info: 0x6000069, fixp_error1 info: 0x36, fsmId:0, tslot:7, thread:0, ctxid:0, blk:22, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
       Kernel task happen error, retCode=0x25, [aicore timeout].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
       rtStreamSynchronize execution failed, reason=aicore timeout[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
       synchronize stream failed, runtime result = 507014[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
       aclrtSynchronizeStream failed. stream: 0xfffe81124400
       Kernel Run failed. opType: 41, MaskedSelectV3
       launch failed for MaskedSelectV3, errno:507014.

Exception raised from operator() at build/CMakeFiles/torch_npu.dir/compiler_depend.ts:52 (most recent call first):
frame #0: c10::Error::Error(c10::SourceLocation, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >) + 0xb0 (0xffff72f648c0 in /usr/local/python3.11.14/lib/python3.11/site-packages/torch/lib/libc10.so)
frame #1: c10::detail::torchCheckFail(char const*, char const*, unsigned int, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&) + 0x68 (0xffff72f0c140 in /usr/local/python3.11.14/lib/python3.11/site-packages/torch/lib/libc10.so)
frame #2: <unknown function> + 0x18ef238 (0xffff5703f238 in /usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/lib/libtorch_npu.so)
frame #3: <unknown function> + 0x2c5b854 (0xffff583ab854 in /usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/lib/libtorch_npu.so)
frame #4: <unknown function> + 0xa56710 (0xffff561a6710 in /usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/lib/libtorch_npu.so)
frame #5: <unknown function> + 0xa572ec (0xffff561a72ec in /usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/lib/libtorch_npu.so)
frame #6: <unknown function> + 0xa55208 (0xffff561a5208 in /usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/lib/libtorch_npu.so)
frame #7: <unknown function> + 0xd442c (0xffff8014442c in /lib64/libstdc++.so.6)
frame #8: <unknown function> + 0x7fbb4 (0xffff8032fbb4 in /lib64/libc.so.6)
frame #9: <unknown function> + 0xe7c0c (0xffff80397c0c in /lib64/libc.so.6)

(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 341, in determine_available_memory
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2664, in profile_run
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     super().profile_run()
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4577, in profile_run
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2596, in _dummy_run
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2239, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1941, in forward
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 372, in __call__
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     return self.forward(*args, **kwargs)
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1688, in forward_m2n
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     [hidden_states, send_attn_handle] = afd_connector.send_attn_output(
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 266, in send_attn_output
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     logger.info(f"Compute gate for layer_idx: {metadata.layer_idx}, "
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor.py", line 1130, in __format__
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     return object.__format__(self, format_spec)
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor.py", line 590, in __repr__
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     return torch._tensor_str._str(self, tensor_contents=tensor_contents)
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor_str.py", line 726, in _str
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     return _str_intern(self, tensor_contents=tensor_contents)
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor_str.py", line 647, in _str_intern
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     tensor_str = _tensor_str(self, indent)
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]                  ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor_str.py", line 379, in _tensor_str
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     formatter = _Formatter(get_summarized_data(self) if summarize else self)
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor_str.py", line 154, in __init__
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]     nonzero_finite_vals = torch.masked_select(
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68]                           ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68] RuntimeError: The Inner error is reported as above. The process exits for this inner error, and the current working operator name is aclnnMaskedSelect.
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68] Since the operator is called asynchronously, the stacktrace may be inaccurate. If you want to get the accurate stacktrace, please set the environment variable ASCEND_LAUNCH_BLOCKING=1.
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68] Note: ASCEND_LAUNCH_BLOCKING=1 will force ops to run in synchronous mode, resulting in performance degradation. Please unset ASCEND_LAUNCH_BLOCKING in time after debugging.
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68] [ERROR] 2026-03-24-12:02:14 (PID:59912, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore_DP0 pid=59912) ERROR 03-24 12:02:14 [patch_core.py:68] 
(EngineCore_DP0 pid=59912) Process EngineCore_DP0:
(EngineCore_DP0 pid=59912) Traceback (most recent call last):
(EngineCore_DP0 pid=59912)   File "/usr/local/python3.11.14/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=59912)     self.run()
(EngineCore_DP0 pid=59912)   File "/usr/local/python3.11.14/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=59912)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 72, in run_engine_core
(EngineCore_DP0 pid=59912)     raise e
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=59912)     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=59912)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=59912)     super().__init__(
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=59912)     super().__init__(
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=59912)     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=59912)                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=59912)     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=59912)                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=59912)     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=59912)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=59912)     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=59912)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=59912)     return func(*args, **kwargs)
(EngineCore_DP0 pid=59912)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=59912)     return func(*args, **kwargs)
(EngineCore_DP0 pid=59912)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 341, in determine_available_memory
(EngineCore_DP0 pid=59912)     self.model_runner.profile_run()
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2664, in profile_run
(EngineCore_DP0 pid=59912)     super().profile_run()
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/v1/worker/gpu_model_runner.py", line 4577, in profile_run
(EngineCore_DP0 pid=59912)     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=59912)                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=59912)     return func(*args, **kwargs)
(EngineCore_DP0 pid=59912)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2596, in _dummy_run
(EngineCore_DP0 pid=59912)     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=59912)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2239, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=59912)     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=59912)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=59912)     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=59912)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=59912)     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=59912)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1941, in forward
(EngineCore_DP0 pid=59912)     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP0 pid=59912)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/compilation/decorators.py", line 372, in __call__
(EngineCore_DP0 pid=59912)     return self.forward(*args, **kwargs)
(EngineCore_DP0 pid=59912)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP0 pid=59912)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP0 pid=59912)                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1688, in forward_m2n
(EngineCore_DP0 pid=59912)     [hidden_states, send_attn_handle] = afd_connector.send_attn_output(
(EngineCore_DP0 pid=59912)                                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 266, in send_attn_output
(EngineCore_DP0 pid=59912)     logger.info(f"Compute gate for layer_idx: {metadata.layer_idx}, "
(EngineCore_DP0 pid=59912)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor.py", line 1130, in __format__
(EngineCore_DP0 pid=59912)     return object.__format__(self, format_spec)
(EngineCore_DP0 pid=59912)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor.py", line 590, in __repr__
(EngineCore_DP0 pid=59912)     return torch._tensor_str._str(self, tensor_contents=tensor_contents)
(EngineCore_DP0 pid=59912)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor_str.py", line 726, in _str
(EngineCore_DP0 pid=59912)     return _str_intern(self, tensor_contents=tensor_contents)
(EngineCore_DP0 pid=59912)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor_str.py", line 647, in _str_intern
(EngineCore_DP0 pid=59912)     tensor_str = _tensor_str(self, indent)
(EngineCore_DP0 pid=59912)                  ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor_str.py", line 379, in _tensor_str
(EngineCore_DP0 pid=59912)     formatter = _Formatter(get_summarized_data(self) if summarize else self)
(EngineCore_DP0 pid=59912)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor_str.py", line 154, in __init__
(EngineCore_DP0 pid=59912)     nonzero_finite_vals = torch.masked_select(
(EngineCore_DP0 pid=59912)                           ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59912) RuntimeError: The Inner error is reported as above. The process exits for this inner error, and the current working operator name is aclnnMaskedSelect.
(EngineCore_DP0 pid=59912) Since the operator is called asynchronously, the stacktrace may be inaccurate. If you want to get the accurate stacktrace, please set the environment variable ASCEND_LAUNCH_BLOCKING=1.
(EngineCore_DP0 pid=59912) Note: ASCEND_LAUNCH_BLOCKING=1 will force ops to run in synchronous mode, resulting in performance degradation. Please unset ASCEND_LAUNCH_BLOCKING in time after debugging.
(EngineCore_DP0 pid=59912) [ERROR] 2026-03-24-12:02:14 (PID:59912, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore_DP0 pid=59912) 
[rank0]:[W324 12:02:14.897937900 compiler_depend.ts:595] Warning: NPU warning, error code is 507014[Error]: 
[Error]: The aicore execution times out. 
        Rectify the fault based on the error information in the ascend log.
EE9999: Inner Error!
EE9999[PID: 59912] 2026-03-24-12:02:14.572.685 (EE9999):  rtDeviceSynchronizeWithTimeout execution failed, reason=aicore timeout[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
        TraceBack (most recent call last):
       wait for compute device to finish failed, runtime result = 507014.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
 (function npuSynchronizeUsedDevices)
[W324 12:02:14.040400780 compiler_depend.ts:577] Warning: NPU warning, error code is 507014[Error]: 
[Error]: The aicore execution times out. 
        Rectify the fault based on the error information in the ascend log.
EE9999: Inner Error!
EE9999[PID: 59912] 2026-03-24-12:02:14.715.206 (EE9999):  rtDeviceSynchronizeWithTimeout execution failed, reason=aicore timeout[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
        TraceBack (most recent call last):
       wait for compute device to finish failed, runtime result = 507014.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
 (function npuSynchronizeDevice)
(EngineCore_DP0 pid=59912) [2026-03-24 12:02:16] [WARNING] [59912] profiler.py: Incorrect schedule: Stop profiler while current state is RECORD which may result in incomplete parsed data.
(EngineCore_DP0 pid=59912) [2026-03-24 12:02:16] [WARNING] [59912] profiler.py: Profiler is not initialized. Skip this metadata.
(EngineCore_DP0 pid=59912) [2026-03-24 12:02:16] [WARNING] [59912] profiler.py: Profiling data parsing failed, error: Input path is empty, please check. ErrorType: resource unavailable
[rank1]:[E324 12:02:16.927245300 compiler_depend.ts:444] operator():build/CMakeFiles/torch_npu.dir/compiler_depend.ts:52 NPU function error: call aclnnMaskedSelect failed, error code is 507014
[ERROR] 2026-03-24-12:02:16 (PID:59913, Device:0, RankID:-1) ERR00100 PTA call acl api failed
[Error]: The aicore execution times out. 
        Rectify the fault based on the error information in the ascend log.
EZ9999: Inner Error!
EZ9999[PID: 59913] 2026-03-24-12:02:16.581.220 (EZ9999):  The error from device(chipId:2, dieId:1), serial number is 5, there is an exception of fftsplus aivector error, core id is 0, error code = 0, dump info: pc start: 0x12c0812b8000, current: 0x12c0812b87d8, vec error info: 0x6a1f96a4bc, mte error info: 0x708400e0, ifu error info: 0x5415210080140, ccu error info: 0x4ec89313032e0d87, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100004080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
        TraceBack (most recent call last):
       The extend info: errcode:(0, 0, 0) errorStr: timeout or trap error. fixp_error0 info: 0x8400e0, fixp_error1 info: 0, fsmId:0, tslot:7, thread:0, ctxid:0, blk:11, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
       Kernel task happen error, retCode=0x25, [aicore timeout].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
       rtStreamSynchronize execution failed, reason=aicore timeout[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
       synchronize stream failed, runtime result = 507014[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
       aclrtSynchronizeStream failed. stream: 0xfffea9927400
       Kernel Run failed. opType: 41, MaskedSelectV3
       launch failed for MaskedSelectV3, errno:507014.

Exception raised from operator() at build/CMakeFiles/torch_npu.dir/compiler_depend.ts:52 (most recent call first):
frame #0: c10::Error::Error(c10::SourceLocation, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> >) + 0xb0 (0xffff9ac248c0 in /usr/local/python3.11.14/lib/python3.11/site-packages/torch/lib/libc10.so)
frame #1: c10::detail::torchCheckFail(char const*, char const*, unsigned int, std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > const&) + 0x68 (0xffff9abcc140 in /usr/local/python3.11.14/lib/python3.11/site-packages/torch/lib/libc10.so)
frame #2: <unknown function> + 0x18ef238 (0xffff7ecff238 in /usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/lib/libtorch_npu.so)
frame #3: <unknown function> + 0x2c5b854 (0xffff8006b854 in /usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/lib/libtorch_npu.so)
frame #4: <unknown function> + 0xa56710 (0xffff7de66710 in /usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/lib/libtorch_npu.so)
frame #5: <unknown function> + 0xa572ec (0xffff7de672ec in /usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/lib/libtorch_npu.so)
frame #6: <unknown function> + 0xa55208 (0xffff7de65208 in /usr/local/python3.11.14/lib/python3.11/site-packages/torch_npu/lib/libtorch_npu.so)
frame #7: <unknown function> + 0xd442c (0xffffa7dd442c in /lib64/libstdc++.so.6)
frame #8: <unknown function> + 0x7fbb4 (0xffffa7fbfbb4 in /lib64/libc.so.6)
frame #9: <unknown function> + 0xe7c0c (0xffffa8027c0c in /lib64/libc.so.6)