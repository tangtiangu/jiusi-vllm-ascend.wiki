A侧日志：
(APIServer pid=61694) INFO 03-24 16:27:15 [api_server.py:1424] Starting vLLM API server 0 on http://0.0.0.0:8008
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:38] Available routes are:
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /openapi.json, Methods: HEAD, GET
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /docs, Methods: HEAD, GET
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /docs/oauth2-redirect, Methods: HEAD, GET
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /redoc, Methods: HEAD, GET
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /scale_elastic_ep, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /is_scaling_elastic_ep, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /start_profile, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /stop_profile, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /tokenize, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /detokenize, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /inference/v1/generate, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /pause, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /resume, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /is_paused, Methods: GET
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /metrics, Methods: GET
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /health, Methods: GET
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /load, Methods: GET
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /v1/models, Methods: GET
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /version, Methods: GET
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /v1/responses, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /v1/responses/{response_id}, Methods: GET
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /v1/responses/{response_id}/cancel, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /v1/messages, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /v1/chat/completions, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /v1/completions, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /v1/audio/transcriptions, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /v1/audio/translations, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /ping, Methods: GET
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /ping, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /invocations, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /classify, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /v1/embeddings, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /score, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /v1/score, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /rerank, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /v1/rerank, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /v2/rerank, Methods: POST
(APIServer pid=61694) INFO 03-24 16:27:15 [launcher.py:46] Route: /pooling, Methods: POST
(APIServer pid=61694) WARNING 03-24 16:27:15 [warnings.py:110] /usr/local/python3.11.14/lib/python3.11/site-packages/websockets/legacy/__init__.py:6: DeprecationWarning: websockets.legacy is deprecated; see https://websockets.readthedocs.io/en/stable/howto/upgrade.html for upgrade instructions
(APIServer pid=61694) WARNING 03-24 16:27:15 [warnings.py:110] /usr/local/python3.11.14/lib/python3.11/site-packages/uvicorn/protocols/websockets/websockets_impl.py:17: DeprecationWarning: websockets.server.WebSocketServerProtocol is deprecated
(APIServer pid=61694) INFO:     Started server process [61694]
(APIServer pid=61694) INFO:     Waiting for application startup.
(APIServer pid=61694) INFO:     Application startup complete.
(APIServer pid=61694) `rope_scaling`'s factor field must be a float >= 1, got 40
(APIServer pid=61694) `rope_scaling`'s beta_fast field must be a float, got 32
(APIServer pid=61694) `rope_scaling`'s beta_slow field must be a float, got 1
(APIServer pid=61694) INFO 03-24 16:27:48 [chat_utils.py:590] Detected the chat template content format to be 'string'. You can set `--chat-template-content-format` to override this.
(APIServer pid=61694) WARNING 03-24 16:27:48 [warnings.py:110] /home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/serving_engine.py:1013: DeprecationWarning: max_tokens is deprecated in favor of the max_completion_tokens field
(APIServer pid=61694) WARNING 03-24 16:27:48 [warnings.py:110] /home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/utils.py:212: DeprecationWarning: max_tokens is deprecated in favor of the max_completion_tokens field
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [model_runner_v1.py:2564] num_tokens is 13,num_tokens_across_dp is tensor([13, 13], dtype=torch.int32)
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [model_runner_v1.py:804] Running batch with cudagraph_mode: NONE, batch_descriptor: BatchDescriptor(num_tokens=13, num_reqs=None, uniform=False, has_lora=False), should_ubatch: False, num_tokens_across_dp: tensor([13, 13], dtype=torch.int32)
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [model_runner_v1.py:2594] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(13, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([13, 13], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:0 start_loc:[0] stage_idx:0, hidden_states:torch.Size([13, 2048])
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:0 start compute_attn_output
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1448] ttg layer_idx: 0, compute_attn_output A
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:0 finish compute_attn_output
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:0, compute_gate:0, start send_attn_output
(EngineCore_DP1 pid=61860) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:268: Compute gate layer=0 gate=0 topkk_weights_shape=None topk_idx_shape=None
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:0, compute_gate:0, finish send_attn_output
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:1 start_loc:[0] stage_idx:0, hidden_states:torch.Size([13, 2048])
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:1 start compute_attn_output
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1448] ttg layer_idx: 1, compute_attn_output A
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1450] ttg layer_idx: 1, compute_attn_output B
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:1 finish compute_attn_output
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:1, compute_gate:1, start send_attn_output
(EngineCore_DP1 pid=61860) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:268: Compute gate layer=1 gate=1 topkk_weights_shape=(13, 8) topk_idx_shape=(13, 8)
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:1, compute_gate:1, finish send_attn_output
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:2 start_loc:[0] stage_idx:0, hidden_states:torch.Size([13, 2048])
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:2 start compute_attn_output
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1448] ttg layer_idx: 2, compute_attn_output A
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1450] ttg layer_idx: 2, compute_attn_output B
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:2 finish compute_attn_output
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:2, compute_gate:1, start send_attn_output
(EngineCore_DP1 pid=61860) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:268: Compute gate layer=2 gate=1 topkk_weights_shape=(13, 8) topk_idx_shape=(13, 8)
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:2, compute_gate:1, finish send_attn_output
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:3 start_loc:[0] stage_idx:0, hidden_states:torch.Size([13, 2048])
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:3 start compute_attn_output
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1448] ttg layer_idx: 3, compute_attn_output A
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1450] ttg layer_idx: 3, compute_attn_output B
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:3 finish compute_attn_output
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:3, compute_gate:1, start send_attn_output
(EngineCore_DP1 pid=61860) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:268: Compute gate layer=3 gate=1 topkk_weights_shape=(13, 8) topk_idx_shape=(13, 8)
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:3, compute_gate:1, finish send_attn_output
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:4 start_loc:[0] stage_idx:0, hidden_states:torch.Size([13, 2048])
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:4 start compute_attn_output
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1448] ttg layer_idx: 4, compute_attn_output A
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1450] ttg layer_idx: 4, compute_attn_output B
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:4 finish compute_attn_output
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:4, compute_gate:1, start send_attn_output
(EngineCore_DP1 pid=61860) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:268: Compute gate layer=4 gate=1 topkk_weights_shape=(13, 8) topk_idx_shape=(13, 8)
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:4, compute_gate:1, finish send_attn_output
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:5 start_loc:[0] stage_idx:0, hidden_states:torch.Size([13, 2048])
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:5 start compute_attn_output
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1448] ttg layer_idx: 5, compute_attn_output A
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1450] ttg layer_idx: 5, compute_attn_output B
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:5 finish compute_attn_output
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:5, compute_gate:1, start send_attn_output
(EngineCore_DP1 pid=61860) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:268: Compute gate layer=5 gate=1 topkk_weights_shape=(13, 8) topk_idx_shape=(13, 8)
(EngineCore_DP1 pid=61860) ttg forward_m2n layer_idx:5, compute_gate:1, finish send_attn_output
(EngineCore_DP1 pid=61860) INFO 03-24 16:27:48 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:6 start_loc:[0] stage_idx:0, hidden_states:torch.Size([13, 2048])
省略部分。。。
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:20 start compute_attn_output
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1448] ttg layer_idx: 20, compute_attn_output A
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1450] ttg layer_idx: 20, compute_attn_output B
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:20 finish compute_attn_output
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:20, compute_gate:1, start send_attn_output
(EngineCore_DP0 pid=61859) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:268: Compute gate layer=20 gate=1 topkk_weights_shape=(13, 8) topk_idx_shape=(13, 8)
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:20, compute_gate:1, finish send_attn_output
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:21 start_loc:[0] stage_idx:0, hidden_states:torch.Size([13, 2048])
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:21 start compute_attn_output
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1448] ttg layer_idx: 21, compute_attn_output A
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1450] ttg layer_idx: 21, compute_attn_output B
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:21 finish compute_attn_output
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:21, compute_gate:1, start send_attn_output
(EngineCore_DP0 pid=61859) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:268: Compute gate layer=21 gate=1 topkk_weights_shape=(13, 8) topk_idx_shape=(13, 8)
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:21, compute_gate:1, finish send_attn_output
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:22 start_loc:[0] stage_idx:0, hidden_states:torch.Size([13, 2048])
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:22 start compute_attn_output
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1448] ttg layer_idx: 22, compute_attn_output A
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1450] ttg layer_idx: 22, compute_attn_output B
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:22 finish compute_attn_output
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:22, compute_gate:1, start send_attn_output
(EngineCore_DP0 pid=61859) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:268: Compute gate layer=22 gate=1 topkk_weights_shape=(13, 8) topk_idx_shape=(13, 8)
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:22, compute_gate:1, finish send_attn_output
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:23 start_loc:[0] stage_idx:0, hidden_states:torch.Size([13, 2048])
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:23 start compute_attn_output
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1448] ttg layer_idx: 23, compute_attn_output A
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1450] ttg layer_idx: 23, compute_attn_output B
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:23 finish compute_attn_output
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:23, compute_gate:1, start send_attn_output
(EngineCore_DP0 pid=61859) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:268: Compute gate layer=23 gate=1 topkk_weights_shape=(13, 8) topk_idx_shape=(13, 8)
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:23, compute_gate:1, finish send_attn_output
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:24 start_loc:[0] stage_idx:0, hidden_states:torch.Size([13, 2048])
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:24 start compute_attn_output
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1448] ttg layer_idx: 24, compute_attn_output A
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1450] ttg layer_idx: 24, compute_attn_output B
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:24 finish compute_attn_output
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:24, compute_gate:1, start send_attn_output
(EngineCore_DP0 pid=61859) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:268: Compute gate layer=24 gate=1 topkk_weights_shape=(13, 8) topk_idx_shape=(13, 8)
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:24, compute_gate:1, finish send_attn_output
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:25 start_loc:[0] stage_idx:0, hidden_states:torch.Size([13, 2048])
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:25 start compute_attn_output
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1448] ttg layer_idx: 25, compute_attn_output A
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1450] ttg layer_idx: 25, compute_attn_output B
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:25 finish compute_attn_output
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:25, compute_gate:1, start send_attn_output
(EngineCore_DP0 pid=61859) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:268: Compute gate layer=25 gate=1 topkk_weights_shape=(13, 8) topk_idx_shape=(13, 8)
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:25, compute_gate:1, finish send_attn_output
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1647] forward_m2n deepseek_v2 layer_idx:26 start_loc:[0] stage_idx:0, hidden_states:torch.Size([13, 2048])
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:26 start compute_attn_output
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1448] ttg layer_idx: 26, compute_attn_output A
(EngineCore_DP0 pid=61859) INFO 03-24 16:27:48 [deepseek_v2.py:1450] ttg layer_idx: 26, compute_attn_output B
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:26 finish compute_attn_output
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:26, compute_gate:1, start send_attn_output
(EngineCore_DP0 pid=61859) [2026-03-24 16:27:48] INFO CAMP2PAFDConnector.py:268: Compute gate layer=26 gate=1 topkk_weights_shape=(13, 8) topk_idx_shape=(13, 8)
(EngineCore_DP0 pid=61859) ttg forward_m2n layer_idx:26, compute_gate:1, finish send_attn_output
(EngineCore_DP0 pid=61859) ttg start recv_ffn_output last output
(EngineCore_DP0 pid=61859) ttg start finish forward_m2n