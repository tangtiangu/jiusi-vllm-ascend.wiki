A侧：
adata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), 1: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP0 pid=110809) ('Warning: torch.save with "_use_new_zipfile_serialization = False" is not recommended for npu tensor, which may bring unexpected errors and hopefully set "_use_new_zipfile_serialization = True"', 'if it is necessary to use this, please convert the npu tensor to cpu tensor for saving')
(EngineCore_DP0 pid=110809) INFO 04-02 10:23:53 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None), 1: DPMetadata(max_tokens_across_dp_cpu=tensor(10, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([10, 10], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP0 pid=110809) INFO 04-02 10:23:55 [backends.py:643] Using cache directory: /root/.cache/vllm/torch_compile_cache/3c1fb09d15/rank_0_0/backbone for vLLM's torch.compile
(EngineCore_DP0 pid=110809) INFO 04-02 10:23:55 [backends.py:703] Dynamo bytecode transform time: 1.98 s
(EngineCore_DP1 pid=110810) INFO 04-02 10:23:55 [backends.py:643] Using cache directory: /root/.cache/vllm/torch_compile_cache/3c1fb09d15/rank_0_1/backbone for vLLM's torch.compile
(EngineCore_DP1 pid=110810) INFO 04-02 10:23:55 [backends.py:703] Dynamo bytecode transform time: 2.10 s
(EngineCore_DP0 pid=110809) INFO 04-02 10:23:59 [backends.py:278] Compiling a graph for compile range (1, 20) takes 2.97 s
(EngineCore_DP0 pid=110809) INFO 04-02 10:23:59 [monitor.py:34] torch.compile takes 4.95 s in total
(EngineCore_DP1 pid=110810) INFO 04-02 10:24:00 [backends.py:278] Compiling a graph for compile range (1, 20) takes 3.61 s
(EngineCore_DP1 pid=110810) INFO 04-02 10:24:00 [monitor.py:34] torch.compile takes 5.71 s in total
(EngineCore_DP0 pid=110809) INFO 04-02 10:24:04 [model_runner_v1.py:2654] hidden_states before synchronize shape is torch.Size([20, 2048])
(EngineCore_DP1 pid=110810) INFO 04-02 10:24:04 [model_runner_v1.py:2654] hidden_states before synchronize shape is torch.Size([20, 2048])
(EngineCore_DP0 pid=110809) INFO 04-02 10:24:04 [worker.py:370] Available memory: 47947754700, total memory: 65779269632
(EngineCore_DP0 pid=110809) INFO 04-02 10:24:04 [kv_cache_utils.py:1291] GPU KV cache size: 1,541,504 tokens
(EngineCore_DP0 pid=110809) INFO 04-02 10:24:04 [kv_cache_utils.py:1296] Maximum concurrency for 4,096 tokens per request: 376.34x
(EngineCore_DP1 pid=110810) INFO 04-02 10:24:04 [worker.py:370] Available memory: 48238292992, total memory: 65787658240
(EngineCore_DP1 pid=110810) INFO 04-02 10:24:04 [kv_cache_utils.py:1291] GPU KV cache size: 1,550,848 tokens
(EngineCore_DP1 pid=110810) INFO 04-02 10:24:04 [kv_cache_utils.py:1296] Maximum concurrency for 4,096 tokens per request: 378.62x
Capturing CUDA graphs (decode, FULL):   0%|          | 0/1 [00:00<?, ?it/s](EngineCore_DP1 pid=110810) INFO 04-02 10:24:09 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP0 pid=110809) INFO 04-02 10:24:09 [model_runner_v1.py:2579] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=torch.int32)
(EngineCore_DP1 pid=110810) INFO 04-02 10:24:09 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False
(EngineCore_DP0 pid=110809) INFO 04-02 10:24:09 [model_runner_v1.py:2609] afd_connector.rank in dummy_run send_dp_metadata_list is {0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)}, is_graph_capturing: False, is_warmup: False

F侧：
。。。。
(EngineCore_DP0 pid=110834) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=110834) camp2pconnector recv_attn_output success ,layer id is 18, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=110835) cam send_ffn_output success ,layer id is 23,ubatch_idx is 0
(EngineCore_DP1 pid=110835) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=110835) camp2pconnector recv_attn_output success ,layer id is 24, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=110834) cam send_ffn_output success ,layer id is 18,ubatch_idx is 0
(EngineCore_DP0 pid=110834) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=110834) camp2pconnector recv_attn_output success ,layer id is 19, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=110835) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(EngineCore_DP1 pid=110835) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=110835) camp2pconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=110834) cam send_ffn_output success ,layer id is 19,ubatch_idx is 0
(EngineCore_DP1 pid=110835) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(EngineCore_DP0 pid=110834) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=110834) camp2pconnector recv_attn_output success ,layer id is 20, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=110835) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=110835) camp2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=110835) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(EngineCore_DP0 pid=110834) cam send_ffn_output success ,layer id is 20,ubatch_idx is 0
(EngineCore_DP0 pid=110834) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=110834) camp2pconnector recv_attn_output success ,layer id is 21, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=110834) cam send_ffn_output success ,layer id is 21,ubatch_idx is 0
(EngineCore_DP0 pid=110834) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=110834) camp2pconnector recv_attn_output success ,layer id is 22, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=110834) cam send_ffn_output success ,layer id is 22,ubatch_idx is 0
(EngineCore_DP0 pid=110834) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=110834) camp2pconnector recv_attn_output success ,layer id is 23, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=110834) cam send_ffn_output success ,layer id is 23,ubatch_idx is 0
(EngineCore_DP0 pid=110834) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=110834) camp2pconnector recv_attn_output success ,layer id is 24, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=110834) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(EngineCore_DP0 pid=110834) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=110834) camp2pconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=110834) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(EngineCore_DP0 pid=110834) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=110834) camp2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=110834) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0