A侧日志：
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:02 [default_loader.py:308] Loading weights took 0.48 seconds
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:02 [default_loader.py:308] Loading weights took 0.48 seconds
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:03 [model_runner_v1.py:2551] Loading model weights took 1.7700 GB
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:03 [model_runner_v1.py:2551] Loading model weights took 1.7700 GB
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:03 [model_runner_v1.py:2314] dummy_run: should_ubatch is False, ubatch_slices: None
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:03 [model_runner_v1.py:2317] afd_connector.rank in dummy_run is 2
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:03 [model_runner_v1.py:2314] dummy_run: should_ubatch is False, ubatch_slices: None
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:03 [model_runner_v1.py:2317] afd_connector.rank in dummy_run is 3
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:06 [model_runner_v1.py:2319] afd_connector.rank in dummy_run is 3, should_ubatch in dummy_run  is False
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:06 [model_runner_v1.py:2319] afd_connector.rank in dummy_run is 2, should_ubatch in dummy_run  is False
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:06 [model_runner_v1.py:2440] num_tokens is 20,num_tokens_across_dp is None
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:06 [model_runner_v1.py:2440] num_tokens is 20,num_tokens_across_dp is None
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 1 stage_idx: 0, start exec send_attn_output
****************GetOpApiLibHandler****************
name:libcust_opapi.so
handler:0xaaab13a218e0
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 1 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:2 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 2 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 2 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 2 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 2 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:3 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 3 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 3 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 3 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 3 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:4 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 4 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 4 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 4 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 4 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:5 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 5 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 5 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 5 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 5 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:6 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 6 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 6 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 6 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 6 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:7 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 7 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 7 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 7 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 7 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:8 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 8 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 8 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 8 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 8 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:9 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 9 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 9 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 9 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 9 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:10 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 10 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 10 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 10 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 10 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:11 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 11 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 11 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 11 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 11 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:12 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 12 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 12 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 12 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 12 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:13 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 13 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 13 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 13 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 13 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:14 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 14 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 14 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 14 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 14 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:15 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 15 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 15 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 15 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 15 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:16 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 16 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 16 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 16 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 16 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:17 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 17 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 17 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 17 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 17 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:18 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 18 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 18 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 18 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 18 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:19 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 19 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 19 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 19 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 19 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:20 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 20 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 20 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 20 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 20 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:21 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 21 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 21 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 21 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 21 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:22 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 22 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 22 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 22 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 22 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 1 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:23 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 23 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 23 stage_idx: 0, finish recv_ffn_output
****************GetOpApiLibHandler****************
name:libcust_opapi.so
handler:0xaaab14781bd0
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 23 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 23 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:24 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 24 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 24 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 24 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 24 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:25 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 25 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 25 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 1 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:2 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 25 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 2 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 25 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:26 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 26 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 26 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 26 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 2 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 26 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 2 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=211872) attn_dummy_run_call_cnt is 0
(EngineCore_DP1 pid=211872) INFO 01-30 11:25:07 [model_runner_v1.py:2496] hidden_states before synchronize shape is torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 2 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:3 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 3 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 3 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 3 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 3 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:4 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 4 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 4 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 4 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 4 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:5 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 5 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 5 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 5 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 5 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:6 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 6 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 6 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 6 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 6 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:7 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 7 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 7 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 7 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 7 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:8 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 8 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 8 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 8 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 8 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:9 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 9 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 9 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 9 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 9 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:10 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 10 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 10 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 10 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 10 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:11 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 11 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 11 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 11 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 11 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:12 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 12 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 12 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 12 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 12 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:13 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 13 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 13 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 13 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 13 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:14 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 14 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 14 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 14 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 14 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:15 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 15 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 15 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 15 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 15 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:16 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 16 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 16 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 16 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 16 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:17 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 17 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 17 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 17 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 17 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:18 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 18 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 18 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 18 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 18 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:19 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 19 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 19 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 19 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 19 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:20 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 20 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 20 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 20 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 20 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:21 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 21 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 21 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 21 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 21 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:22 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 22 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 22 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 22 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 22 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:23 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 23 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 23 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 23 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 23 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:24 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 24 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 24 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 24 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 24 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:25 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 25 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 25 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 25 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 25 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:26 start_loc:[0] stage_idx:0, hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1585] forward_m2n layer id: 26 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1593] forward_m2n layer id: 26 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1612] forward_m2n layer id: 26 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [deepseek_v2.py:1626] forward_m2n layer id: 26 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=211871) attn_dummy_run_call_cnt is 0
(EngineCore_DP0 pid=211871) INFO 01-30 11:25:07 [model_runner_v1.py:2496] hidden_states before synchronize shape is torch.Size([20, 2048])
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 347, in determine_available_memory
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2523, in profile_run
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]     super().profile_run()
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 4583, in profile_run
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]     output = self._dummy_sampler_run(last_hidden_states)
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2497, in _dummy_sampler_run
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]     torch.npu.synchronize()
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch_npu/npu/utils.py", line 72, in synchronize
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]     return torch_npu._C._npu_synchronize()
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68] RuntimeError: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:525 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68] [ERROR] 2026-01-30-11:25:10 (PID:211871, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68] [Error]: The aicore execution is abnormal. 
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68] EZ9999: Inner Error!
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68] EZ9999: [PID: 211871] 2026-01-30-11:25:09.083.702 The error from device(chipId:0, dieId:0), serial number is 37, there is an exception of fftsplus aivector error, core id is 1, error code = 0x800000, dump info: pc start: 0x12c0c0102000, current: 0x12c0c0107094, vec error info: 0x4b000000ec, mte error info: 0x1c06000014, ifu error info: 0x2000400081880, ccu error info: 0xe705f1ee00000000, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100340080.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:303]
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]         TraceBack (most recent call last):
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]        The extend info: errcode:(0x800000, 0, 0) errorStr: The DDR address of the MTE instruction is out of range. fixp_error0 info: 0x6000014, fixp_error1 info: 0x1c, fsmId:0, tslot:5, thread:0, ctxid:0, blk:43, sublk:0, subErrType:4.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:322]
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1539]
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]        AICORE Kernel task happen error, retCode=0x26.[FUNC:GetError][FILE:stream.cc][LINE:1183]
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]        [AIC_INFO] after execute:args print end[FUNC:GetError][FILE:stream.cc][LINE:1183]
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]        [AIC_INFO] after execute:mixCtx print end[FUNC:GetError][FILE:stream.cc][LINE:1183]
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]        Aicore kernel execute failed, device_id=0, stream_id=1970, report_stream_id=1970, task_id=311, flip_num=0, fault kernel_name=A2e_b87f354315ec713c39e8efe0c32cabd9_21, fault kernel info ext=none, program id=118, hash=10691403181346347648.[FUNC:GetError][FILE:stream.cc][LINE:1183]
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]        rtDeviceSynchronizeWithTimeout execute failed, reason=[aicore exception][FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68]        wait for compute device to finish failed, runtime result = 507015.[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:161]
(EngineCore_DP0 pid=211871) ERROR 01-30 11:25:10 [patch_core.py:68] 
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 55, in run_engine_core
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 1181, in __init__
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]     super().__init__(
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 347, in determine_available_memory
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2523, in profile_run
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]     super().profile_run()
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 4583, in profile_run
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]     output = self._dummy_sampler_run(last_hidden_states)
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2497, in _dummy_sampler_run
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]     torch.npu.synchronize()
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch_npu/npu/utils.py", line 72, in synchronize
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]     return torch_npu._C._npu_synchronize()
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68] RuntimeError: npuSynchronizeDevice:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:525 NPU function error: AclrtSynchronizeDeviceWithTimeout, error code is 507015
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68] [ERROR] 2026-01-30-11:25:10 (PID:211872, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68] [Error]: The aicore execution is abnormal. 
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68]         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP1 pid=211872) ERROR 01-30 11:25:10 [patch_core.py:68] EZ9999: Inner Error!


启动命令：
ASCEND_RT_VISIBLE_DEVICES=0,1 vllm serve /home/t00791201/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --enforce-eager \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"camm2nconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=2,3 python -m vllm.entrypoints.afd_ffn_server /home/t00791201/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
    --afd-config '{"afd_connector":"camm2nconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_ffn_eager_cam.log