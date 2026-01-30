A侧日志：
(APIServer pid=226821) INFO 01-30 14:54:52 [launcher.py:46] Route: /v1/score, Methods: POST
(APIServer pid=226821) INFO 01-30 14:54:52 [launcher.py:46] Route: /rerank, Methods: POST
(APIServer pid=226821) INFO 01-30 14:54:52 [launcher.py:46] Route: /v1/rerank, Methods: POST
(APIServer pid=226821) INFO 01-30 14:54:52 [launcher.py:46] Route: /v2/rerank, Methods: POST
(APIServer pid=226821) INFO 01-30 14:54:52 [launcher.py:46] Route: /pooling, Methods: POST
(APIServer pid=226821) WARNING 01-30 14:54:52 [warnings.py:110] /usr/local/lib/python3.11/site-packages/websockets/legacy/__init__.py:6: DeprecationWarning: websockets.legacy is deprecated; see https://websockets.readthedocs.io/en/stable/howto/upgrade.html for upgrade instructions
(APIServer pid=226821) WARNING 01-30 14:54:52 [warnings.py:110] /usr/local/lib/python3.11/site-packages/uvicorn/protocols/websockets/websockets_impl.py:17: DeprecationWarning: websockets.server.WebSocketServerProtocol is deprecated
(APIServer pid=226821) INFO:     Started server process [226821]
(APIServer pid=226821) INFO:     Waiting for application startup.
(APIServer pid=226821) INFO:     Application startup complete.
(APIServer pid=226821) `rope_scaling`'s factor field must be a float >= 1, got 40
(APIServer pid=226821) `rope_scaling`'s beta_fast field must be a float, got 32
(APIServer pid=226821) `rope_scaling`'s beta_slow field must be a float, got 1
(APIServer pid=226821) INFO 01-30 14:54:57 [chat_utils.py:590] Detected the chat template content format to be 'string'. You can set `--chat-template-content-format` to override this.
(APIServer pid=226821) WARNING 01-30 14:54:57 [warnings.py:110] /home/z30071871/ttg/sources/vllm/vllm/entrypoints/openai/serving_engine.py:1013: DeprecationWarning: max_tokens is deprecated in favor of the max_completion_tokens field
(APIServer pid=226821) WARNING 01-30 14:54:57 [warnings.py:110] /home/z30071871/ttg/sources/vllm/vllm/entrypoints/utils.py:212: DeprecationWarning: max_tokens is deprecated in favor of the max_completion_tokens field
(EngineCore_DP0 pid=227091) INFO 01-30 14:54:57 [model_runner_v1.py:739] prepare_inpute: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 6, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(6, 12, None))]
(EngineCore_DP0 pid=227091) INFO 01-30 14:54:57 [model_runner_v1.py:743] afd_connector.rank in prepare input is 2, should_ubatch: True
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [model_runner_v1.py:2314] dummy_run: should_ubatch is True, ubatch_slices: [UBatchSlice(request_slice=slice(0, 6, None), token_slice=slice(0, 6, None)), UBatchSlice(request_slice=slice(6, 12, None), token_slice=slice(6, 12, None))]
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [model_runner_v1.py:2317] afd_connector.rank in dummy_run is 3
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [model_runner_v1.py:2319] afd_connector.rank in dummy_run is 3, should_ubatch in dummy_run  is True
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [model_runner_v1.py:2440] num_tokens is 12,num_tokens_across_dp is tensor([12, 12], dtype=torch.int32)
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [model_runner_v1.py:2169] afd_tokens_start_loc: [0, 6] afd_reqs_start_loc: [0, 6] ubatch_slices: [UBatchSlice(request_slice=slice(0, 6, None), token_slice=slice(0, 6, None)), UBatchSlice(request_slice=slice(6, 12, None), token_slice=slice(6, 12, None))]
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 1 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 1 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 1 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 1 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:2 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 2 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 2 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 2 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 2 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:2 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 2 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 2 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 2 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 2 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:3 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 3 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 3 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 3 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 3 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:3 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 3 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 3 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 3 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 3 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:4 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 4 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 4 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 4 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 4 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:4 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 4 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 4 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 4 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 4 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:5 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 5 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 5 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 5 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 5 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:5 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 5 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 5 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 5 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 5 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:6 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 6 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 6 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 6 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 6 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:6 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 6 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 6 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 6 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 6 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:7 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 7 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 7 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 7 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 7 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:7 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 7 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 7 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 7 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 7 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:8 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 8 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 8 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 8 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 8 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:8 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 8 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 8 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 8 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 8 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:9 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 9 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 9 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 9 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 9 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:9 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 9 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 9 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 9 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 9 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:10 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 10 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 10 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 10 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 10 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:10 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 10 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 10 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 10 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 10 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:11 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 11 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 11 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 11 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 11 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:11 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 11 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 11 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP0 pid=227091) ubatch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 6, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(6, 12, None))]
(EngineCore_DP0 pid=227091) INFO 01-30 14:54:57 [model_runner_v1.py:2169] afd_tokens_start_loc: [0, 6] afd_reqs_start_loc: [0, 0] ubatch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 6, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(6, 12, None))]
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 11 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 11 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP0 pid=227091) INFO 01-30 14:54:57 [model_runner_v1.py:1570] execute_model ubatch_slices is [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 6, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(6, 12, None))]
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:12 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 12 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 12 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 12 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 12 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:12 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 12 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 12 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 12 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 12 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:13 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 13 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 13 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 13 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 13 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:13 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 13 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 13 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 13 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 13 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:14 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 14 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 14 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 14 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 14 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:14 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 14 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 14 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 14 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 14 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:15 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 15 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 15 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 15 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 15 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:15 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 15 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 15 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 15 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 15 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:16 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 16 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 16 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 16 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 16 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:16 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 16 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 16 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 16 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 16 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:17 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 17 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 17 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 17 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 17 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:17 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 17 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 17 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 17 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 17 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:18 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 18 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 18 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=227091) Exception in thread Thread-7 (_ubatch_thread):
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 18 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=227091) Traceback (most recent call last):
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 18 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=227091)     self.run()
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:18 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 18 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=227091)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 18 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=227091)     return func(*args, **kwargs)
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 192, in _ubatch_thread
(EngineCore_DP0 pid=227091)     model_output = model(
(EngineCore_DP0 pid=227091)                    ^^^^^^
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/decorators.py", line 372, in __call__
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 18 stage_idx: 1, start exec send_attn_output
(EngineCore_DP0 pid=227091)     return self.forward(*args, **kwargs)
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 18 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP0 pid=227091)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:19 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 19 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=227091)                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1564, in forward_m2n
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 19 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=227091)     hidden_states, residual = layer(positions, hidden_states, residual)
(EngineCore_DP0 pid=227091)                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 19 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=227091)     return self._call_impl(*args, **kwargs)
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 19 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:19 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 19 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 19 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP0 pid=227091)     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1336, in forward
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 19 stage_idx: 1, start exec send_attn_output
(EngineCore_DP0 pid=227091)     hidden_states = self.self_attn(**attn_kwargs)
(EngineCore_DP0 pid=227091)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 19 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:20 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP0 pid=227091)     return self._call_impl(*args, **kwargs)
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 20 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 20 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=227091)     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1171, in forward
(EngineCore_DP0 pid=227091)     return self.mla_attn(positions, hidden_states, llama_4_scaling)
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 20 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=227091)     return self._call_impl(*args, **kwargs)
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 20 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:20 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 20 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 20 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP0 pid=227091)     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/ops/mla.py", line 145, in forward
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 20 stage_idx: 1, start exec send_attn_output
(EngineCore_DP0 pid=227091)     torch.ops.vllm.mla_forward(hidden_states, need_gather_q_kv, output,
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 20 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP0 pid=227091)     return self._op(*args, **kwargs)
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/ops/mla.py", line 164, in mla_forward
(EngineCore_DP0 pid=227091)     self.mla_attn.impl.forward(self.mla_attn.layer_name, hidden_states,
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:21 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/attention/mla_v1.py", line 1536, in forward
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 21 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 21 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=227091)     output[...] = self.o_proj(o_proj_input,
(EngineCore_DP0 pid=227091)     ~~~~~~^^^^^
(EngineCore_DP0 pid=227091) RuntimeError: The expanded size of the tensor (6) must match the existing size (12) at non-singleton dimension 0.  Target sizes: [6, 2048].  Tensor sizes: [12, 2048]
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 21 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 21 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:21 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 21 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP0 pid=227091) /home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/attention/mla_v1.py:967: UserWarning: To copy construct from a tensor, it is recommended to use sourceTensor.detach().clone() or sourceTensor.detach().clone().requires_grad_(True), rather than torch.tensor(sourceTensor).
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 21 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP0 pid=227091)   current_seq_len = torch.tensor(prefill_metadata.query_lens,
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 21 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 21 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:22 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 22 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 22 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=227091) Exception in thread Thread-8 (_ubatch_thread):
(EngineCore_DP0 pid=227091) Traceback (most recent call last):
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=227091)     self.run()
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 22 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=227091)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=227091)     return func(*args, **kwargs)
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 192, in _ubatch_thread
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 22 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=227091)     model_output = model(
(EngineCore_DP0 pid=227091)                    ^^^^^^
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/decorators.py", line 372, in __call__
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:22 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP0 pid=227091)     return self.forward(*args, **kwargs)
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 22 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP0 pid=227091)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP0 pid=227091)                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1564, in forward_m2n
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 22 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP0 pid=227091)     hidden_states, residual = layer(positions, hidden_states, residual)
(EngineCore_DP0 pid=227091)                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 22 stage_idx: 1, start exec send_attn_output
(EngineCore_DP0 pid=227091)     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 22 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP0 pid=227091)     return forward_call(*args, **kwargs)
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:23 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1336, in forward
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 23 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 23 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP0 pid=227091)     hidden_states = self.self_attn(**attn_kwargs)
(EngineCore_DP0 pid=227091)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=227091)     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 23 stage_idx: 0, start exec send_attn_output
(EngineCore_DP0 pid=227091)     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1171, in forward
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 23 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP0 pid=227091)     return self.mla_attn(positions, hidden_states, llama_4_scaling)
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:23 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 23 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP0 pid=227091)     return self._call_impl(*args, **kwargs)
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 23 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=227091)     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/ops/mla.py", line 145, in forward
(EngineCore_DP0 pid=227091)     torch.ops.vllm.mla_forward(hidden_states, need_gather_q_kv, output,
(EngineCore_DP0 pid=227091)   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 23 stage_idx: 1, start exec send_attn_output
(EngineCore_DP0 pid=227091)     return self._op(*args, **kwargs)
(EngineCore_DP0 pid=227091)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/ops/mla.py", line 164, in mla_forward
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 23 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP0 pid=227091)     self.mla_attn.impl.forward(self.mla_attn.layer_name, hidden_states,
(EngineCore_DP0 pid=227091)   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/attention/mla_v1.py", line 1536, in forward
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:24 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 24 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP0 pid=227091)     output[...] = self.o_proj(o_proj_input,
(EngineCore_DP0 pid=227091)     ~~~~~~^^^^^
(EngineCore_DP0 pid=227091) RuntimeError: The expanded size of the tensor (6) must match the existing size (12) at non-singleton dimension 0.  Target sizes: [6, 2048].  Tensor sizes: [12, 2048]
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 24 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 24 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 24 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:24 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [dump_input.py:72] Dumping input data for V1 LLM engine (v0.13.1.dev32+ge9e9ccf42) with config: model='/home/t00791201/DeepSeek-V2-Lite', speculative_config=None, tokenizer='/home/t00791201/DeepSeek-V2-Lite', skip_tokenizer_init=False, tokenizer_mode=auto, revision=None, tokenizer_revision=None, trust_remote_code=False, dtype=torch.bfloat16, max_seq_len=4096, download_dir=None, load_format=auto, tensor_parallel_size=1, pipeline_parallel_size=1, data_parallel_size=2, disable_custom_all_reduce=True, quantization=None, enforce_eager=True, kv_cache_dtype=auto, device_config=npu, structured_outputs_config=StructuredOutputsConfig(backend='auto', disable_fallback=False, disable_any_whitespace=False, disable_additional_properties=False, reasoning_parser='', reasoning_parser_plugin='', enable_in_reasoning=False), observability_config=ObservabilityConfig(show_hidden_metrics_for_version=None, otlp_traces_endpoint=None, collect_detailed_traces=None, kv_cache_metrics=False, kv_cache_metrics_sample=0.01, cudagraph_metrics=False, enable_layerwise_nvtx_tracing=False), seed=0, served_model_name=/home/t00791201/DeepSeek-V2-Lite, enable_prefix_caching=True, enable_chunked_prefill=True, pooler_config=None, compilation_config={'level': None, 'mode': <CompilationMode.NONE: 0>, 'debug_dump_path': None, 'cache_dir': '', 'compile_cache_save_format': 'binary', 'backend': 'vllm_ascend.compilation.compiler_interface.AscendCompiler', 'custom_ops': ['all'], 'splitting_ops': [], 'compile_mm_encoder': False, 'compile_sizes': [], 'compile_ranges_split_points': [20], 'inductor_compile_config': {'enable_auto_functionalized_v2': False}, 'inductor_passes': {}, 'cudagraph_mode': <CUDAGraphMode.NONE: 0>, 'cudagraph_num_of_warmups': 1, 'cudagraph_capture_sizes': [], 'cudagraph_copy_inputs': False, 'cudagraph_specialize_lora': True, 'use_inductor_graph_partition': False, 'pass_config': {'fuse_norm_quant': False, 'fuse_act_quant': False, 'fuse_attn_quant': False, 'eliminate_noops': False, 'enable_sp': False, 'fuse_gemm_comms': False, 'fuse_allreduce_rms': False}, 'max_cudagraph_capture_size': 0, 'dynamic_shapes_config': {'type': <DynamicShapesType.BACKED: 'backed'>, 'evaluate_guards': False}, 'local_cache_dir': None}, 
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 24 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [dump_input.py:79] Dumping scheduler output for model execution: SchedulerOutput(scheduled_new_reqs=[NewRequestData(req_id=chatcmpl-9b47bcaa8affe3e6,prompt_token_ids_len=12,mm_features=[],sampling_params=SamplingParams(n=1, presence_penalty=0.0, frequency_penalty=0.0, repetition_penalty=1.0, temperature=0.0, top_p=1.0, top_k=0, min_p=0.0, seed=None, stop=[], stop_token_ids=[], bad_words=[], include_stop_str_in_output=False, ignore_eos=False, max_tokens=20, min_tokens=0, logprobs=None, prompt_logprobs=None, skip_special_tokens=True, spaces_between_special_tokens=True, truncate_prompt_tokens=None, structured_outputs=None, extra_args=None),block_ids=([1],),num_computed_tokens=0,lora_request=None,prompt_embeds_shape=None)], scheduled_cached_reqs=CachedRequestData(req_ids=[], resumed_req_ids=[], new_token_ids=[], all_token_ids={}, new_block_ids=[], num_computed_tokens=[], num_output_tokens=[]), num_scheduled_tokens={chatcmpl-9b47bcaa8affe3e6: 12}, total_num_scheduled_tokens=12, scheduled_spec_decode_tokens={}, scheduled_encoder_inputs={}, num_common_prefix_blocks=[1], finished_req_ids=[], free_encoder_mm_hashes=[], preempted_req_ids=[], pending_structured_output_tokens=false, kv_connector_metadata=null, ec_connector_metadata=null)
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 24 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [dump_input.py:81] Dumping scheduler stats: SchedulerStats(num_running_reqs=1, num_waiting_reqs=0, step_counter=0, current_wave=0, kv_cache_usage=8.316008316011647e-05, prefix_cache_stats=PrefixCacheStats(reset=False, requests=1, queries=12, hits=0, preempted_requests=0, preempted_queries=0, preempted_hits=0), connector_prefix_cache_stats=None, kv_cache_eviction_events=[], spec_decoding_stats=None, kv_connector_stats=None, waiting_lora_adapters={}, running_lora_adapters={}, cudagraph_stats=None)
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 24 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 24 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:25 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 25 stage_idx: 0, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 25 stage_idx: 0, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 25 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 25 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:25 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 25 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 25 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70] EngineCore encountered a fatal error.
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70] Traceback (most recent call last):
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 61, in run_engine_core
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     engine_core.run_busy_loop()
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 1286, in run_busy_loop
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     executed = self._process_engine_step()
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 940, in _process_engine_step
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     outputs, model_executed = self.step_fn()
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]                               ^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 355, in step
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     model_output = future.result()
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]                    ^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/usr/local/lib/python3.11/concurrent/futures/_base.py", line 449, in result
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     return self.__get_result()
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/usr/local/lib/python3.11/concurrent/futures/_base.py", line 401, in __get_result
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     raise self._exception
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 79, in collective_rpc
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     return func(*args, **kwargs)
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/worker/worker_base.py", line 369, in execute_model
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     return self.worker.execute_model(scheduler_output, *args, **kwargs)
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 410, in execute_model
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     output = self.model_runner.execute_model(scheduler_output,
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     return func(*args, **kwargs)
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1616, in execute_model
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     hidden_states = self._generate_process_reqs_hidden_states(
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 1196, in _generate_process_reqs_hidden_states
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/usr/local/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     return func(*args, **kwds)
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 441, in __call__
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     return self._run_ubatches(ubatch_metadata, self.model)
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/usr/local/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     return func(*args, **kwds)
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 223, in _run_ubatches
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]     result = torch.cat(sorted_results, dim=0)
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=227091) ERROR 01-30 14:54:57 [patch_core.py:70] RuntimeError: torch.cat(): expected a non-empty list of Tensors
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 25 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 25 stage_idx: 1, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:26 start_loc:[0, 6] stage_idx:0, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 26 stage_idx: 0, start exec recv_ffn_output
(APIServer pid=226821) ERROR 01-30 14:54:57 [async_llm.py:538] AsyncLLM output_handler failed.
(APIServer pid=226821) ERROR 01-30 14:54:57 [async_llm.py:538] Traceback (most recent call last):
(APIServer pid=226821) ERROR 01-30 14:54:57 [async_llm.py:538]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/async_llm.py", line 490, in output_handler
(APIServer pid=226821) ERROR 01-30 14:54:57 [async_llm.py:538]     outputs = await engine_core.get_output_async()
(APIServer pid=226821) ERROR 01-30 14:54:57 [async_llm.py:538]               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(APIServer pid=226821) ERROR 01-30 14:54:57 [async_llm.py:538]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core_client.py", line 895, in get_output_async
(APIServer pid=226821) ERROR 01-30 14:54:57 [async_llm.py:538]     raise self._format_exception(outputs) from None
(APIServer pid=226821) ERROR 01-30 14:54:57 [async_llm.py:538] vllm.v1.engine.exceptions.EngineDeadError: EngineCore encountered an issue. See stack trace (above) for the root cause.
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 26 stage_idx: 0, finish recv_ffn_output
(APIServer pid=226821) INFO:     127.0.0.1:54734 - "POST /v1/chat/completions HTTP/1.1" 500 Internal Server Error
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 26 stage_idx: 0, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 26 stage_idx: 0, start apply_dbo_yield
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1572] forward_m2n deepseek_v2 layer_idx:26 start_loc:[0, 6] stage_idx:1, hidden_states:torch.Size([6, 2048])
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1585] forward_m2n layer id: 26 stage_idx: 1, start exec recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1593] forward_m2n layer id: 26 stage_idx: 1, finish recv_ffn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1612] forward_m2n layer id: 26 stage_idx: 1, start exec send_attn_output
(EngineCore_DP1 pid=227092) INFO 01-30 14:54:57 [deepseek_v2.py:1626] forward_m2n layer id: 26 stage_idx: 1, start apply_dbo_yield
(APIServer pid=226821) INFO:     Shutting down
(APIServer pid=226821) INFO:     Waiting for application shutdown.
(APIServer pid=226821) INFO:     Application shutdown complete.
(APIServer pid=226821) INFO:     Finished server process [226821]
/usr/local/lib/python3.11/multiprocessing/resource_tracker.py:254: UserWarning: resource_tracker: There appear to be 1 leaked semaphore obj

启动命令：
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
    --afd-config '{"afd_connector":"camm2nconnector", "afd_role": "attention", "num_afd_stages":"2","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_attn_eager_cam_dbo.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=2,3 python -m vllm.entrypoints.afd_ffn_server /home/t00791201/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
	--ubatch-size 2\
    --enforce-eager \
    --afd-config '{"afd_connector":"camm2nconnector", "num_afd_stages":"2", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_ffn_eager_cam_dbo.log
.log