A侧日志：
(EngineCore_DP1 pid=2723) INFO 03-04 16:52:52 [model_runner_v1.py:2650] Loading model weights took 1.7700 GB
(EngineCore_DP0 pid=2722) INFO 03-04 16:52:52 [model_runner_v1.py:2650] Loading model weights took 1.7700 GB
(EngineCore_DP0 pid=2722) INFO 03-04 16:52:53 [model_runner_v1.py:2408] dummy_run: should_ubatch is False, ubatch_slices: None
(EngineCore_DP0 pid=2722) INFO 03-04 16:52:53 [model_runner_v1.py:2411] afd_connector.rank in dummy_run is 2
(EngineCore_DP1 pid=2723) INFO 03-04 16:52:53 [model_runner_v1.py:2408] dummy_run: should_ubatch is False, ubatch_slices: None
(EngineCore_DP1 pid=2723) INFO 03-04 16:52:53 [model_runner_v1.py:2411] afd_connector.rank in dummy_run is 3
(EngineCore_DP0 pid=2722) INFO 03-04 16:52:54 [model_runner_v1.py:2413] afd_connector.rank in dummy_run is 2, should_ubatch in dummy_run  i
s False
(EngineCore_DP0 pid=2722) INFO 03-04 16:52:54 [model_runner_v1.py:2537] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=tor
ch.int32)
(EngineCore_DP1 pid=2723) INFO 03-04 16:52:54 [model_runner_v1.py:2413] afd_connector.rank in dummy_run is 3, should_ubatch in dummy_run  i
s False
(EngineCore_DP1 pid=2723) INFO 03-04 16:52:54 [model_runner_v1.py:2537] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=tor
ch.int32)
(EngineCore_DP0 pid=2722) INFO 03-04 16:52:55 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0] stage_idx:0, hidden_s
tates:torch.Size([20, 2048])
(EngineCore_DP0 pid=2722) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP0 pid=2722) ttg start select_experts, mix_placement:  True， num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP0 pid=2722) ttg finish select_experts
(EngineCore_DP0 pid=2722) ttg A finish select_experts
(EngineCore_DP0 pid=2722) ttg A finish compute_attn_output
(EngineCore_DP0 pid=2722) ttg compute_attn_output topk_weights.shape: torch.Size([20, 10]), topk_ids.shape: torch.Size([20, 10]), topk_ids:
 tensor([[ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP0 pid=2722)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65]], device='npu:0',
(EngineCore_DP0 pid=2722)        dtype=torch.int32)
(EngineCore_DP0 pid=2722) ttg finish create_attention_metadata
(EngineCore_DP0 pid=2722) ttg finish configure_metadata
****************GetOpApiLibHandler****************
name:libcust_opapi.so
handler:0x555e690e56b0
(EngineCore_DP0 pid=2722) ttg send_attn_output k: 10, totalExpertNum: 66
(EngineCore_DP0 pid=2722) ttg finish send_attn_output
(EngineCore_DP0 pid=2722) INFO 03-04 16:52:55 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:2 start_loc:[0] stage_idx:0, hidden_s
tates:torch.Size([20, 2048])
(EngineCore_DP0 pid=2722) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP0 pid=2722) ttg start select_experts, mix_placement:  True， num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP0 pid=2722) ttg finish select_experts
(EngineCore_DP0 pid=2722) ttg A finish select_experts
(EngineCore_DP0 pid=2722) ttg A finish compute_attn_output
(EngineCore_DP1 pid=2723) INFO 03-04 16:52:55 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0] stage_idx:0, hidden_s
tates:torch.Size([20, 2048])
(EngineCore_DP1 pid=2723) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP1 pid=2723) ttg start select_experts, mix_placement:  True， num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP1 pid=2723) ttg finish select_experts
(EngineCore_DP1 pid=2723) ttg A finish select_experts
(EngineCore_DP1 pid=2723) ttg A finish compute_attn_output
(EngineCore_DP1 pid=2723) ttg compute_attn_output topk_weights.shape: torch.Size([20, 10]), topk_ids.shape: torch.Size([20, 10]), topk_ids:
 tensor([[ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65],
(EngineCore_DP1 pid=2723)         [ 4, 26, 25, 56, 55, 57, 24, 13, 64, 65]], device='npu:0',
(EngineCore_DP1 pid=2723)        dtype=torch.int32)
(EngineCore_DP1 pid=2723) ttg finish create_attention_metadata
(EngineCore_DP1 pid=2723) ttg finish configure_metadata
****************GetOpApiLibHandler****************
name:libcust_opapi.so
handler:0x55a408715d70
(EngineCore_DP1 pid=2723) ttg send_attn_output k: 10, totalExpertNum: 66
(EngineCore_DP1 pid=2723) ttg finish send_attn_output
(EngineCore_DP1 pid=2723) INFO 03-04 16:52:55 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:2 start_loc:[0] stage_idx:0, hidden_s
tates:torch.Size([20, 2048])
(EngineCore_DP1 pid=2723) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP1 pid=2723) ttg start select_experts, mix_placement:  True， num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP1 pid=2723) ttg finish select_experts
(EngineCore_DP1 pid=2723) ttg A finish select_experts
(EngineCore_DP1 pid=2723) ttg A finish compute_attn_output

F侧日志：
(Worker_TP0_EP0 pid=2928) INFO 03-04 16:52:54 [worker.py:311] FFN worker loop started
(Worker_TP1_EP1 pid=2931) INFO 03-04 16:52:54 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=2928) INFO 03-04 16:52:54 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=2928) ffn_forward,is_ubatch is False
(Worker_TP0_EP0 pid=2928) ttg create_recv_metadata k: 10
(Worker_TP0_EP0 pid=2928) ttg recv_attn_output k: 10, totalExpertNum: 66
****************GetOpApiLibHandler****************
name:libcust_opapi.so
handler:0x5598dcd46cc0
(Worker_TP1_EP1 pid=2931) ffn_forward,is_ubatch is False
(Worker_TP1_EP1 pid=2931) ttg create_recv_metadata k: 10
(Worker_TP1_EP1 pid=2931) ttg recv_attn_output k: 10, totalExpertNum: 66
****************GetOpApiLibHandler****************
name:libcust_opapi.so
handler:0x5598dcd4e040
(Worker_TP0_EP0 pid=2928) camm2nconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg finish recv hidden_states
(Worker_TP0_EP0 pid=2928) ttg finish recv dynamic_scales
(Worker_TP0_EP0 pid=2928) ttg finish recv x_active_mask
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg afd_m2n_ffn_compute w1.shape: torch.Size([33, 2048, 2816]), w2.shape: torch.Size([33
, 1408, 2048])
(Worker_TP0_EP0 pid=2928) ttg send_ffn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) cam send_ffn_output success ,layer id is 1,ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg create_recv_metadata k: 10
(Worker_TP0_EP0 pid=2928) ttg recv_attn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) camm2nconnector recv_attn_output success ,layer id is 2, ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg finish recv hidden_states
(Worker_TP0_EP0 pid=2928) ttg finish recv dynamic_scales
(Worker_TP0_EP0 pid=2928) ttg finish recv x_active_mask
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg afd_m2n_ffn_compute w1.shape: torch.Size([33, 2048, 2816]), w2.shape: torch.Size([33
, 1408, 2048])
(Worker_TP0_EP0 pid=2928) ttg send_ffn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) cam send_ffn_output success ,layer id is 2,ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg create_recv_metadata k: 10
(Worker_TP0_EP0 pid=2928) ttg recv_attn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg finish recv hidden_states
(Worker_TP0_EP0 pid=2928) ttg finish recv dynamic_scales
(Worker_TP0_EP0 pid=2928) ttg finish recv x_active_mask
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg afd_m2n_ffn_compute w1.shape: torch.Size([33, 2048, 2816]), w2.shape: torch.Size([33
, 1408, 2048])
(Worker_TP0_EP0 pid=2928) ttg send_ffn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg create_recv_metadata k: 10
(Worker_TP0_EP0 pid=2928) ttg recv_attn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) camm2nconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg finish recv hidden_states
(Worker_TP0_EP0 pid=2928) ttg finish recv dynamic_scales
(Worker_TP0_EP0 pid=2928) ttg finish recv x_active_mask
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg afd_m2n_ffn_compute w1.shape: torch.Size([33, 2048, 2816]), w2.shape: torch.Size([33
, 1408, 2048])
(Worker_TP0_EP0 pid=2928) ttg send_ffn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) cam send_ffn_output success ,layer id is 4,ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg create_recv_metadata k: 10
(Worker_TP0_EP0 pid=2928) ttg recv_attn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) camm2nconnector recv_attn_output success ,layer id is 5, ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg finish recv hidden_states
(Worker_TP0_EP0 pid=2928) ttg finish recv dynamic_scales
(Worker_TP0_EP0 pid=2928) ttg finish recv x_active_mask
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg afd_m2n_ffn_compute w1.shape: torch.Size([33, 2048, 2816]), w2.shape: torch.Size([33
, 1408, 2048])
(Worker_TP0_EP0 pid=2928) ttg send_ffn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) cam send_ffn_output success ,layer id is 5,ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg create_recv_metadata k: 10
(Worker_TP0_EP0 pid=2928) ttg recv_attn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) camm2nconnector recv_attn_output success ,layer id is 6, ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg finish recv hidden_states
(Worker_TP0_EP0 pid=2928) ttg finish recv dynamic_scales
(Worker_TP0_EP0 pid=2928) ttg finish recv x_active_mask
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg afd_m2n_ffn_compute w1.shape: torch.Size([33, 2048, 2816]), w2.shape: torch.Size([33
, 1408, 2048])
(Worker_TP0_EP0 pid=2928) ttg send_ffn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) cam send_ffn_output success ,layer id is 6,ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg create_recv_metadata k: 10
(Worker_TP0_EP0 pid=2928) ttg recv_attn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) camm2nconnector recv_attn_output success ,layer id is 7, ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg finish recv hidden_states
(Worker_TP0_EP0 pid=2928) ttg finish recv dynamic_scales
(Worker_TP0_EP0 pid=2928) ttg finish recv x_active_mask
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg afd_m2n_ffn_compute w1.shape: torch.Size([33, 2048, 2816]), w2.shape: torch.Size([33
, 1408, 2048])
(Worker_TP0_EP0 pid=2928) ttg send_ffn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) cam send_ffn_output success ,layer id is 7,ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg create_recv_metadata k: 10
(Worker_TP0_EP0 pid=2928) ttg recv_attn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) camm2nconnector recv_attn_output success ,layer id is 8, ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg finish recv hidden_states
(Worker_TP0_EP0 pid=2928) ttg finish recv dynamic_scales
(Worker_TP0_EP0 pid=2928) ttg finish recv x_active_mask
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg afd_m2n_ffn_compute w1.shape: torch.Size([33, 2048, 2816]), w2.shape: torch.Size([33
, 1408, 2048])
(Worker_TP0_EP0 pid=2928) ttg send_ffn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) cam send_ffn_output success ,layer id is 8,ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg create_recv_metadata k: 10
(Worker_TP0_EP0 pid=2928) ttg recv_attn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) camm2nconnector recv_attn_output success ,layer id is 9, ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg finish recv hidden_states
(Worker_TP0_EP0 pid=2928) ttg finish recv dynamic_scales
(Worker_TP0_EP0 pid=2928) ttg finish recv x_active_mask
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg afd_m2n_ffn_compute w1.shape: torch.Size([33, 2048, 2816]), w2.shape: torch.Size([33
, 1408, 2048])
省略。。。。
(Worker_TP0_EP0 pid=2928) ttg send_ffn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg create_recv_metadata k: 10
(Worker_TP0_EP0 pid=2928) ttg recv_attn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) camm2nconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg finish recv hidden_states
(Worker_TP0_EP0 pid=2928) ttg finish recv dynamic_scales
(Worker_TP0_EP0 pid=2928) ttg finish recv x_active_mask
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg afd_m2n_ffn_compute w1.shape: torch.Size([33, 2048, 2816]), w2.shape: torch.Size([33
, 1408, 2048])
(Worker_TP0_EP0 pid=2928) ttg send_ffn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg create_recv_metadata k: 10
(Worker_TP0_EP0 pid=2928) ttg recv_attn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) camm2nconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0
(Worker_TP0_EP0 pid=2928) ttg finish recv hidden_states
(Worker_TP0_EP0 pid=2928) ttg finish recv dynamic_scales
(Worker_TP0_EP0 pid=2928) ttg finish recv x_active_mask
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg finish create afd_metadata
(Worker_TP0_EP0 pid=2928) ttg afd_m2n_ffn_compute w1.shape: torch.Size([33, 2048, 2816]), w2.shape: torch.Size([33
, 1408, 2048])
(Worker_TP0_EP0 pid=2928) ttg send_ffn_output k: 10, totalExpertNum: 66
(Worker_TP0_EP0 pid=2928) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(Worker_TP1_EP1 pid=2931) ttg send_ffn_output k: 10, totalExpertNum: 66
(Worker_TP1_EP1 pid=2931) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(Worker_TP1_EP1 pid=2931) ttg create_recv_metadata k: 10
(Worker_TP1_EP1 pid=2931) ttg recv_attn_output k: 10, totalExpertNum: 66
(Worker_TP1_EP1 pid=2931) camm2nconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0
(Worker_TP1_EP1 pid=2931) ttg finish recv hidden_states
(Worker_TP1_EP1 pid=2931) ttg finish recv dynamic_scales
(Worker_TP1_EP1 pid=2931) ttg finish recv x_active_mask
(Worker_TP1_EP1 pid=2931) ttg finish create afd_metadata
(Worker_TP1_EP1 pid=2931) ttg finish create afd_metadata
(Worker_TP1_EP1 pid=2931) ttg afd_m2n_ffn_compute w1.shape: torch.Size([33, 2048, 2816]), w2.shape: torch.Size([33
, 1408, 2048])
(Worker_TP1_EP1 pid=2931) ttg send_ffn_output k: 10, totalExpertNum: 66
(Worker_TP1_EP1 pid=2931) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(Worker_TP1_EP1 pid=2931) ttg create_recv_metadata k: 10
(Worker_TP1_EP1 pid=2931) ttg recv_attn_output k: 10, totalExpertNum: 66
(Worker_TP1_EP1 pid=2931) camm2nconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0
(Worker_TP1_EP1 pid=2931) ttg finish recv hidden_states
(Worker_TP1_EP1 pid=2931) ttg finish recv dynamic_scales
(Worker_TP1_EP1 pid=2931) ttg finish recv x_active_mask
(Worker_TP1_EP1 pid=2931) ttg finish create afd_metadata
(Worker_TP1_EP1 pid=2931) ttg finish create afd_metadata
(Worker_TP1_EP1 pid=2931) ttg afd_m2n_ffn_compute w1.shape: torch.Size([33, 2048, 2816]), w2.shape: torch.Size([33
, 1408, 2048])
(Worker_TP1_EP1 pid=2931) ttg send_ffn_output k: 10, totalExpertNum: 66
(Worker_TP1_EP1 pid=2931) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0

拉起命令：
ASCEND_RT_VISIBLE_DEVICES=4,5 vllm serve /home/ttg/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --enforce-eager \
    --max-model-len 4096 \
	--additional-config '{"mix_placement": "True", "expert_map_path": "/home/ttg/scripts/expert_map2_mix_dsv2_lite.json"}' \
    --afd-config '{"afd_connector":"camm2nconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=6,7 python -m vllm.entrypoints.afd_ffn_server /home/ttg/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
	--additional-config '{"mix_placement": "True", "expert_map_path": "/home/ttg/scripts/expert_map2_mix_dsv2_lite.json"}' \
    --afd-config '{"afd_connector":"camm2nconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_ffn_eager_cam.log