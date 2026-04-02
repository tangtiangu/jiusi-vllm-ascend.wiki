A侧：
 tensor to cpu tensor for saving')
(EngineCore_DP1 pid=111435) INFO 04-02 10:38:51 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), 1: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP1 pid=111435) INFO 04-02 10:38:53 [backends.py:643] Using cache directory: /root/.cache/vllm/torch_compile_cache/3c1fb09d15/rank_0_1/backbone for vLLM's torch.compile
(EngineCore_DP1 pid=111435) INFO 04-02 10:38:53 [backends.py:703] Dynamo bytecode transform time: 1.96 s
(EngineCore_DP0 pid=111434) INFO 04-02 10:38:53 [backends.py:643] Using cache directory: /root/.cache/vllm/torch_compile_cache/3c1fb09d15/rank_0_0/backbone for vLLM's torch.compile
(EngineCore_DP0 pid=111434) INFO 04-02 10:38:53 [backends.py:703] Dynamo bytecode transform time: 2.07 s
(EngineCore_DP1 pid=111435) INFO 04-02 10:38:57 [backends.py:278] Compiling a graph for compile range (1, 20) takes 2.97 s
(EngineCore_DP1 pid=111435) INFO 04-02 10:38:57 [monitor.py:34] torch.compile takes 4.93 s in total
(EngineCore_DP0 pid=111434) INFO 04-02 10:38:58 [backends.py:278] Compiling a graph for compile range (1, 20) takes 3.53 s
(EngineCore_DP0 pid=111434) INFO 04-02 10:38:58 [monitor.py:34] torch.compile takes 5.60 s in total
(EngineCore_DP1 pid=111435) INFO 04-02 10:39:02 [model_runner_v1.py:2654] hidden_states before synchronize shape is torch.Size([20, 2048])
(EngineCore_DP0 pid=111434) INFO 04-02 10:39:02 [model_runner_v1.py:2654] hidden_states before synchronize shape is torch.Size([20, 2048])
(EngineCore_DP0 pid=111434) INFO 04-02 10:39:02 [worker.py:370] Available memory: 47947308236, total memory: 65779269632
(EngineCore_DP0 pid=111434) INFO 04-02 10:39:02 [kv_cache_utils.py:1291] GPU KV cache size: 1,541,504 tokens
(EngineCore_DP0 pid=111434) INFO 04-02 10:39:02 [kv_cache_utils.py:1296] Maximum concurrency for 4,096 tokens per request: 376.34x
(EngineCore_DP1 pid=111435) INFO 04-02 10:39:02 [worker.py:370] Available memory: 48238772224, total memory: 65787658240
(EngineCore_DP1 pid=111435) INFO 04-02 10:39:02 [kv_cache_utils.py:1291] GPU KV cache size: 1,550,848 tokens
(EngineCore_DP1 pid=111435) INFO 04-02 10:39:02 [kv_cache_utils.py:1296] Maximum concurrency for 4,096 tokens per request: 378.62x
Capturing CUDA graphs (decode, FULL):   0%|          | 0/1 [00:00<?, ?it/s](EngineCore_DP1 pid=111435) INFO 04-02 10:39:07 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=111434) INFO 04-02 10:39:07 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=111434) INFO 04-02 10:39:07 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP1 pid=111435) INFO 04-02 10:39:07 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False

F侧：
省略。。
(EngineCore_DP1 pid=111528) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=111528) camp2pconnector recv_attn_output success ,layer id is 20, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=111527) cam send_ffn_output success ,layer id is 20,ubatch_idx is 0
(EngineCore_DP0 pid=111527) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=111527) camp2pconnector recv_attn_output success ,layer id is 21, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=111528) cam send_ffn_output success ,layer id is 20,ubatch_idx is 0
(EngineCore_DP1 pid=111528) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=111528) camp2pconnector recv_attn_output success ,layer id is 21, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=111527) cam send_ffn_output success ,layer id is 21,ubatch_idx is 0
(EngineCore_DP0 pid=111527) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=111527) camp2pconnector recv_attn_output success ,layer id is 22, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=111528) cam send_ffn_output success ,layer id is 21,ubatch_idx is 0
(EngineCore_DP1 pid=111528) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=111528) camp2pconnector recv_attn_output success ,layer id is 22, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=111527) cam send_ffn_output success ,layer id is 22,ubatch_idx is 0
(EngineCore_DP0 pid=111527) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=111527) camp2pconnector recv_attn_output success ,layer id is 23, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=111528) cam send_ffn_output success ,layer id is 22,ubatch_idx is 0
(EngineCore_DP1 pid=111528) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=111528) camp2pconnector recv_attn_output success ,layer id is 23, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=111527) cam send_ffn_output success ,layer id is 23,ubatch_idx is 0
(EngineCore_DP0 pid=111527) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=111527) camp2pconnector recv_attn_output success ,layer id is 24, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=111528) cam send_ffn_output success ,layer id is 23,ubatch_idx is 0
(EngineCore_DP1 pid=111528) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=111528) camp2pconnector recv_attn_output success ,layer id is 24, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=111527) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(EngineCore_DP0 pid=111527) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=111527) camp2pconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=111528) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(EngineCore_DP1 pid=111528) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=111528) camp2pconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=111527) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(EngineCore_DP0 pid=111527) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=111527) camp2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=111528) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(EngineCore_DP1 pid=111528) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=111528) camp2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=111527) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(EngineCore_DP1 pid=111528) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
