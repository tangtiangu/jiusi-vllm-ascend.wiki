A侧部分日志：
(EngineCore_DP1 pid=83827) INFO 01-28 15:20:54 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:25 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffce1b04290>, afd_tokens_lens=[12], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([12, 2048])
(EngineCore_DP1 pid=83827) INFO 01-28 15:20:54 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:25 start_loc:[0] start_idx:0 end_idx:12 stage_idx:0
(EngineCore_DP0 pid=83826) INFO 01-28 15:20:54 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:25 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffcd461d8d0>, afd_tokens_lens=[12], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([12, 2048])
(EngineCore_DP0 pid=83826) INFO 01-28 15:20:54 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:25 start_loc:[0] start_idx:0 end_idx:12 stage_idx:0
(EngineCore_DP1 pid=83827) INFO 01-28 15:20:54 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:26 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffce1b04290>, afd_tokens_lens=[12], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([12, 2048])
(EngineCore_DP1 pid=83827) INFO 01-28 15:20:54 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:26 start_loc:[0] start_idx:0 end_idx:12 stage_idx:0
(EngineCore_DP0 pid=83826) INFO 01-28 15:20:54 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:26 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffcd461d8d0>, afd_tokens_lens=[12], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([12, 2048])
(EngineCore_DP0 pid=83826) INFO 01-28 15:20:54 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:26 start_loc:[0] start_idx:0 end_idx:12 stage_idx:0
(EngineCore_DP1 pid=83827) attn_dummy_run_call_cnt is 1
(EngineCore_DP1 pid=83827) INFO 01-28 15:20:54 [model_runner_v1.py:2314] dummy_run: should_ubatch is False, ubatch_slices: None
(EngineCore_DP0 pid=83826) INFO 01-28 15:20:54 [model_runner_v1.py:739] prepare_inpute: should_ubatch is False, ubatch_slices: None
(EngineCore_DP1 pid=83827) INFO 01-28 15:20:54 [model_runner_v1.py:2317] afd_connector.rank in dummy_run is 1
(EngineCore_DP0 pid=83826) INFO 01-28 15:20:54 [model_runner_v1.py:743] afd_connector.rank in prepare input is 0, should_ubatch: False
(EngineCore_DP1 pid=83827) INFO 01-28 15:20:54 [model_runner_v1.py:2319] afd_connector.rank in dummy_run is 1, should_ubatch in dummy_run  is False
(EngineCore_DP1 pid=83827) INFO 01-28 15:20:54 [model_runner_v1.py:2440] num_tokens is 1,num_tokens_across_dp is None
(EngineCore_DP0 pid=83826) ubatch_slices is None
(EngineCore_DP0 pid=83826) INFO 01-28 15:20:55 [model_runner_v1.py:1570] execute_model ubatch_slices is None
(EngineCore_DP1 pid=83827) INFO 01-28 15:20:55 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffce1b04290>, afd_tokens_lens=[1], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([1, 2048])
(EngineCore_DP1 pid=83827) INFO 01-28 15:20:55 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:1 start_loc:[0] start_idx:0 end_idx:1 stage_idx:0
(EngineCore_DP1 pid=83827) INFO 01-28 15:20:55 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:2 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffce1b04290>, afd_tokens_lens=[1], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([1, 2048])
(EngineCore_DP1 pid=83827) INFO 01-28 15:20:55 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:2 start_loc:[0] start_idx:0 end_idx:1 stage_idx:0
(EngineCore_DP0 pid=83826) INFO 01-28 15:20:55 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffcd461d8d0>, afd_tokens_lens=[1], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([1, 2048])
(EngineCore_DP0 pid=83826) INFO 01-28 15:20:55 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:1 start_loc:[0] start_idx:0 end_idx:1 stage_idx:0
(EngineCore_DP0 pid=83826) INFO 01-28 15:20:55 [deepseek_v2.py:1571] jcz deepseekv2 layer_idx:2 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.NPUP2PAFDConnector.NPUP2PAFDConnector object at 0xfffcd461d8d0>, afd_tokens_lens=[1], num_of_stages=1, input_ids_list=[], positions_list=[], inputs_embeds_list=[], intermediate_tensors_list=[], attn_metadata_list=[], dp_metadata_list=[]) hidden_states:torch.Size([1, 2048])
(EngineCore_DP0 pid=83826) INFO 01-28 15:20:55 [deepseek_v2.py:1573] jcz deepseekv2 layer_idx:2 start_loc:[0] start_idx:0 end_idx:1 stage_idx:0

B侧错误日志：
(Worker_TP1_EP1 pid=84025) ffn_forward,is_ubatch is False
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) WARNING 01-28 15:20:27 [warnings.py:110] /home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py:659: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1578.)
(Worker_TP0_EP0 pid=84020) WARNING 01-28 15:20:27 [warnings.py:110] /home/z30071871/ttg_test/sources/vllm/vllm/distributed/parallel_state.py:659: UserWarning: The given buffer is not writable, and PyTorch does not support non-writable tensors. This means you can write to the underlying (supposedly non-writable) buffer using the tensor. You may want to copy the buffer to protect its data or make it writable before converting it to a tensor. This type of warning will be suppressed for the rest of this program. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:1578.)
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 1,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 1,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 2, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 2, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 2,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 2,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 4,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 4,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 5, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 5, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 5,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 5,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 6, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 6, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 6,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 6,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 7, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 7, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 7,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 7,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 8, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 8, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 8,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 8,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 9, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 9, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 9,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 9,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 10, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 10, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 10,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 10,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 11, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 11, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 11,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 11,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 12, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 12, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 12,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 12,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 13, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 13, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 13,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 13,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 14, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 14, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 14,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 14,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 15, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 15, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 15,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 15,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 16, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 16, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 16,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 16,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 17, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 17, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 17,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 17,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 18, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 18, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 18,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 18,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 19, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 19, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 19,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 19,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 20, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 20, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 20,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 20,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 21, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 21, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 21,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 21,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 22, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 22, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 22,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 22,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 23, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 23, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 23,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 23,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 24, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 24, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) ffn_forward,is_ubatch is False
(Worker_TP0_EP0 pid=84020) ffn_forward,is_ubatch is False
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 1,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 1,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 2, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 2, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 2,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 2,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 4,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 4,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 5, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 5, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 5,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 5,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 6, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 6, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 6,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 6,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 7, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 7, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 7,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 7,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 8, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 8, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 8,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 8,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 9, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 9, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 9,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 9,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 10, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 10, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 10,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 10,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 11, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 11, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 11,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 11,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 12, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 12, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 12,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 12,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 13, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 13, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 13,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 13,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 14, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 14, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 14,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 14,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 15, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 15, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 15,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 15,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 16, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 16, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 16,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 16,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 17, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 17, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 17,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 17,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 18, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 18, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 18,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 18,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 19, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 19, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 19,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 19,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 20, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 20, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 20,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 20,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 21, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 21, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 21,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 21,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 22, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 22, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 22,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 22,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 23, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 23, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 23,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 23,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 24, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 24, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 24,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 25, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 25,ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 26, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) cam send_ffn_output success ,layer id is 26,ubatch_idx is 0
(Worker_TP0_EP0 pid=84020) ffn_forward,is_ubatch is False
(Worker_TP1_EP1 pid=84025) ffn_forward,is_ubatch is False
(Worker_TP1_EP1 pid=84025) npup2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP1_EP1 pid=84025) ERROR 01-28 15:20:55 [worker.py:320] FFN worker loop error: Error computing FFN: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP1_EP1 pid=84025) ERROR 01-28 15:20:55 [worker.py:320] [ERROR] 2026-01-28-15:20:55 (PID:84025, Device:1, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP1_EP1 pid=84025) ERROR 01-28 15:20:55 [worker.py:320] EZ9999: Inner Error!
(Worker_TP1_EP1 pid=84025) ERROR 01-28 15:20:55 [worker.py:320] EZ9999: [PID: 84025] 2026-01-28-15:20:55.071.082 xDim0(BS) is invalid. Should be between [1, 512], but got xDim0=0.[FUNC:CheckAttrs][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:558]
(Worker_TP1_EP1 pid=84025) ERROR 01-28 15:20:55 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=84025) ERROR 01-28 15:20:55 [worker.py:320]        Check attr failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:798]
(Worker_TP1_EP1 pid=84025) ERROR 01-28 15:20:55 [worker.py:320]        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP1_EP1 pid=84025) ERROR 01-28 15:20:55 [worker.py:320]        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP1_EP1 pid=84025) ERROR 01-28 15:20:55 [worker.py:320]        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP1_EP1 pid=84025) ERROR 01-28 15:20:55 [worker.py:320]        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP1_EP1 pid=84025) ERROR 01-28 15:20:55 [worker.py:320]        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP1_EP1 pid=84025) ERROR 01-28 15:20:55 [worker.py:320] 
(Worker_TP1_EP1 pid=84025) Exception in thread Thread-3 (ffn_worker_loop):
(Worker_TP1_EP1 pid=84025) Traceback (most recent call last):
(Worker_TP1_EP1 pid=84025)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 154, in execute_model
(Worker_TP1_EP1 pid=84025)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch) 
(Worker_TP1_EP1 pid=84025)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=84025)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 419, in _ffn_forward
(Worker_TP1_EP1 pid=84025)     rank_ffn_output = self._run_ffn_computation(
(Worker_TP1_EP1 pid=84025)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=84025)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 474, in _run_ffn_computation
(Worker_TP1_EP1 pid=84025)     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=84025)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=84025)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP1_EP1 pid=84025)     hidden_states = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=84025)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=84025)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP1_EP1 pid=84025)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP1_EP1 pid=84025)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=84025)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1445, in compute_ffn_output
(Worker_TP1_EP1 pid=84025)     hidden_states = self.mlp.afd_forward(
(Worker_TP1_EP1 pid=84025)                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=84025)   File "/home/z30071871/ttg_test/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP1_EP1 pid=84025)     fused_moe_out = afd_connector.compute_moe(
(Worker_TP1_EP1 pid=84025)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=84025)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/distributed/NPUP2PAFDConnector.py", line 472, in compute_moe
(Worker_TP1_EP1 pid=84025)     return experts.afd_ffn_compute(
(Worker_TP1_EP1 pid=84025)            ^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=84025)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 591, in afd_ffn_compute
(Worker_TP1_EP1 pid=84025)     final_hidden_states = moe_comm_method.fused_experts(
(Worker_TP1_EP1 pid=84025)                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=84025)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/moe_comm_method.py", line 129, in fused_experts
(Worker_TP1_EP1 pid=84025)     dispatch_results = self.token_dispatcher.token_dispatch(
(Worker_TP1_EP1 pid=84025)                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=84025)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/ops/fused_moe/token_dispatcher.py", line 214, in token_dispatch
(Worker_TP1_EP1 pid=84025)     output = torch_npu.npu_moe_distribute_dispatch_v2(
(Worker_TP1_EP1 pid=84025)              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=84025)   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP1_EP1 pid=84025)     return self._op(*args, **kwargs)
(Worker_TP1_EP1 pid=84025)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=84025) RuntimeError: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP1_EP1 pid=84025) [ERROR] 2026-01-28-15:20:55 (PID:84025, Device:1, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP1_EP1 pid=84025) EZ9999: Inner Error!
(Worker_TP1_EP1 pid=84025) EZ9999: [PID: 84025] 2026-01-28-15:20:55.071.082 xDim0(BS) is invalid. Should be between [1, 512], but got xDim0=0.[FUNC:CheckAttrs][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:558]
(Worker_TP1_EP1 pid=84025)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=84025)        Check attr failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:798]
(Worker_TP1_EP1 pid=84025)        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP1_EP1 pid=84025)        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP1_EP1 pid=84025)        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP1_EP1 pid=84025)        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP1_EP1 pid=84025)        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP1_EP1 pid=84025) 
(Worker_TP1_EP1 pid=84025) 
(Worker_TP1_EP1 pid=84025) The above exception was the direct cause of the following exception:
(Worker_TP1_EP1 pid=84025) 
(Worker_TP1_EP1 pid=84025) Traceback (most recent call last):
(Worker_TP1_EP1 pid=84025)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP1_EP1 pid=84025)     self.run()
(Worker_TP1_EP1 pid=84025)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(Worker_TP1_EP1 pid=84025)     self._target(*self._args, **self._kwargs)
(Worker_TP1_EP1 pid=84025)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 318, in ffn_worker_loop
(Worker_TP1_EP1 pid=84025)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP1_EP1 pid=84025)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(Worker_TP1_EP1 pid=84025)     return func(*args, **kwargs)
(Worker_TP1_EP1 pid=84025)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=84025)   File "/home/z30071871/ttg_test/sources/vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 157, in execute_model
(Worker_TP1_EP1 pid=84025)     raise ValueError(
(Worker_TP1_EP1 pid=84025) ValueError: Error computing FFN: npu_moe_distribute_dispatch_v2:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:170 NPU function error: call aclnnMoeDistributeDispatchV2 failed, error code is 561002
(Worker_TP1_EP1 pid=84025) [ERROR] 2026-01-28-15:20:55 (PID:84025, Device:1, RankID:-1) ERR00100 PTA call acl api failed.
(Worker_TP1_EP1 pid=84025) EZ9999: Inner Error!
(Worker_TP1_EP1 pid=84025) EZ9999: [PID: 84025] 2026-01-28-15:20:55.071.082 xDim0(BS) is invalid. Should be between [1, 512], but got xDim0=0.[FUNC:CheckAttrs][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:558]
(Worker_TP1_EP1 pid=84025)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=84025)        Check attr failed.[FUNC:MoeDistributeDispatchA3TilingFuncImpl][FILE:moe_distribute_dispatch_v2_tiling.cc][LINE:798]
(Worker_TP1_EP1 pid=84025)        MoeDistributeDispatchV2 do tiling failed, ret is -1.
(Worker_TP1_EP1 pid=84025)        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP1_EP1 pid=84025)        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP1_EP1 pid=84025)        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP1_EP1 pid=84025)        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP1_EP1 pid=84025) 
(Worker_TP0_EP0 pid=84020) npup2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
[rank0]:[W128 15:20:55.423812540 compiler_depend.ts:4554] Warning: The current allgather operator has a defect in handling different tensor shape,         the work event forces a wait operation, and the allgather wait on the python side would be fake (function operator())

发送请求：
curl http://0.0.0.0:8008/v1/chat/completions   -H "Content-Type: application/json"   -d '{
    "max_tokens": 20,
    "temperature": 0,
    "stream": false,
    "messages": [
      {
        "role": "user",
        "content": "Hi, how are you"
      }
    ]
  }' 


拉起脚本：
ASCEND_RT_VISIBLE_DEVICES=0,1 vllm serve /home/t00791201/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --enforce-eager \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"npup2pconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=2,3 python -m vllm.entrypoints.afd_ffn_server /home/t00791201/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
    --afd-config '{"afd_connector":"npup2pconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_ffn_eager_cam.log