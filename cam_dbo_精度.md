A侧日志：
ata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcbdfc2810>, afd_tokens_lens=[20], num_of_stages=1) hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=291977) INFO 01-09 16:15:39 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:21 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP0 pid=291977) INFO 01-09 16:15:39 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:22 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcbdfc2810>, afd_tokens_lens=[20], num_of_stages=1) hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=291977) INFO 01-09 16:15:39 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:22 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP0 pid=291977) INFO 01-09 16:15:39 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:23 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcbdfc2810>, afd_tokens_lens=[20], num_of_stages=1) hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=291977) INFO 01-09 16:15:39 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:23 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP0 pid=291977) INFO 01-09 16:15:39 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:24 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcbdfc2810>, afd_tokens_lens=[20], num_of_stages=1) hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=291977) INFO 01-09 16:15:39 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:24 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP0 pid=291977) INFO 01-09 16:15:39 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:25 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcbdfc2810>, afd_tokens_lens=[20], num_of_stages=1) hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=291977) INFO 01-09 16:15:39 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:25 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
(EngineCore_DP0 pid=291977) INFO 01-09 16:15:39 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:26 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcbdfc2810>, afd_tokens_lens=[20], num_of_stages=1) hidden_states:torch.Size([20, 2048])
(EngineCore_DP0 pid=291977) INFO 01-09 16:15:39 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:26 start_loc:[0] start_idx:0 end_idx:20 stage_idx:0
2 magic 0 batchSize 20 topk 8 expertRankSize 2 attentionRankSize 2 sharedExpertNum 0 totalExpertNum 64             loadBalancingRankNum 1 loadBalancingThreshold 0 aivAlgNum 48
(EngineCore_DP0 pid=291977) self.attn_dummy_run_call_cnt is 0
(EngineCore_DP0 pid=291977) INFO 01-09 16:15:39 [model_runner_v1.py:2720] finish dummy run
(EngineCore_DP0 pid=291977) INFO 01-09 16:15:39 [model_runner_v1.py:2748] hidden_states before synchronize shape is torch.Size([20, 2048])


F侧日志：
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe
(Worker_TP1_EP1 pid=292446) cam recv_attn_output success ,layer id is 11,ubatch_idx is 0
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe
(Worker_TP1_EP1 pid=292446) cam recv_attn_output success ,layer id is 12,ubatch_idx is 0
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe
(Worker_TP1_EP1 pid=292446) cam recv_attn_output success ,layer id is 13,ubatch_idx is 0
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe
(Worker_TP1_EP1 pid=292446) cam recv_attn_output success ,layer id is 14,ubatch_idx is 0
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe
(Worker_TP1_EP1 pid=292446) cam recv_attn_output success ,layer id is 15,ubatch_idx is 0
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe
(Worker_TP1_EP1 pid=292446) cam recv_attn_output success ,layer id is 16,ubatch_idx is 0
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe
(Worker_TP1_EP1 pid=292446) cam recv_attn_output success ,layer id is 17,ubatch_idx is 0
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe
(Worker_TP1_EP1 pid=292446) cam recv_attn_output success ,layer id is 18,ubatch_idx is 0
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe
pk 8 expertRankSize 2 attentionRankSize 2 sharedExpertNum 0 totalExpertNum 64        
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe
(Worker_TP1_EP1 pid=292446) cam recv_attn_output success ,layer id is 20,ubatch_idx is 0
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe
(Worker_TP1_EP1 pid=292446) cam recv_attn_output success ,layer id is 21,ubatch_idx is 0
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe
(Worker_TP1_EP1 pid=292446) cam recv_attn_output success ,layer id is 22,ubatch_idx is 0
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe
(Worker_TP1_EP1 pid=292446) cam recv_attn_output success ,layer id is 23,ubatch_idx is 0
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe
(Worker_TP1_EP1 pid=292446) cam recv_attn_output success ,layer id is 24,ubatch_idx is 0
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe
(Worker_TP1_EP1 pid=292446) cam recv_attn_output success ,layer id is 25,ubatch_idx is 0
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe
(Worker_TP1_EP1 pid=292446) cam recv_attn_output success ,layer id is 26,ubatch_idx is 0
(Worker_TP1_EP1 pid=292446) INFO 01-09 16:15:39 [deepseek_v2.py:314] ttg afd_forward use afd_connector compute_moe

A侧启动命令：
ASCEND_RT_VISIBLE_DEVICES=4,5 vllm serve /home/t00791201/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8009 \
    --enforce-eager \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"camm2nconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29555"}' |& tee /home/t00791201/log/attn_eager_cam_2.log

F侧启动命令：
$ FFN
ASCEND_RT_VISIBLE_DEVICES=6,7 python -m vllm.entrypoints.afd_ffn_server /home/t00791201/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
    --afd-config '{"afd_connector":"camm2nconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29555"}' |& tee /home/t00791201/log/ffn_eager_cam_2.log