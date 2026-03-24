(EngineCore_DP1 pid=59925) INFO 03-24 11:53:00 [platform.py:202] Compilation disabled, using eager mode by default
(EngineCore_DP0 pid=59924) INFO 03-24 11:53:00 [core.py:1264] AFD FFN Server started, workers running...
(EngineCore_DP1 pid=59925) INFO 03-24 11:53:00 [core.py:1264] AFD FFN Server started, workers running...
(EngineCore_DP0 pid=59924) INFO 03-24 11:53:00 [worker.py:286] FFN worker loop started
(EngineCore_DP0 pid=59924) INFO 03-24 11:53:00 [worker.py:320] FFN server loop started in worker
(EngineCore_DP1 pid=59925) INFO 03-24 11:53:00 [worker.py:286] FFN worker loop started
(EngineCore_DP1 pid=59925) INFO 03-24 11:53:00 [worker.py:320] FFN server loop started in worker
(EngineCore_DP0 pid=59924) jcz dp_metadata_list:{0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)} is_attn_graph_capturing:False is_warmup:False
(EngineCore_DP0 pid=59924) jcz _ffn_forward max_num_tokens:20
(EngineCore_DP0 pid=59924) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=59924) ttg recv_attn_output compute_gate: 0, topk_ids: tensor([[-1103643252,  1064222517, -1096630728,  1032437295,  1036959503,
(EngineCore_DP0 pid=59924)          -1103151856,  1053834948, -1093452041],
(EngineCore_DP0 pid=59924)         [ 1020051332,  1038368561, -1091813763, -1113309482,  1040498093,
(EngineCore_DP0 pid=59924)           1046789876, -1088569854,  1059503854],
(EngineCore_DP0 pid=59924)         [ 1032830669,  1039908377, -1109639487,  1017495353,  1044758318,
(EngineCore_DP0 pid=59924)           1041349679, -1095057648, -1111277813],
(EngineCore_DP0 pid=59924)         [ 1048755902, -1097908505,  1044332229, -1095582022,  1037614692,
(EngineCore_DP0 pid=59924)          -1090502881,  1046200073,  1034370855],
(EngineCore_DP0 pid=59924)         [-1083785649,  1032044285,  1033912175, -1122976193, -1093648547,
(EngineCore_DP0 pid=59924)           1051114871,  1048788736,  1056030385],
(EngineCore_DP0 pid=59924)         [-1116848749, -1095713246, -1095844379, -1090077549,  1036828084,
(EngineCore_DP0 pid=59924)          -1096106232,  1052655002,  1033289355],
(EngineCore_DP0 pid=59924)         [ 1056292151,  1056325391,  1058586082, -1086603543, -1099874471,
(EngineCore_DP0 pid=59924)           1061961359,  1061961392,  1043709470],
(EngineCore_DP0 pid=59924)         [ 1053376256, -1094041967, -1082212492, -1102955002, -1082474977,
(EngineCore_DP0 pid=59924)          -1093320875,  1069760182,  1010974384],
(EngineCore_DP0 pid=59924)         [-1126220052,  1063960300, -1089160151, -1115931033, -1097974109,
(EngineCore_DP0 pid=59924)           1045020419, -1128317066, -1092141202],
(EngineCore_DP0 pid=59924)         [-1100464417, -1107214653,  1051606544, -1086309475, -1110524210,
(EngineCore_DP0 pid=59924)           1067138863,  1035779752,  1067269602],
(EngineCore_DP0 pid=59924)         [-1102135627,  1042169444,  1039515407,  1025851200,  1047903470,
(EngineCore_DP0 pid=59924)          -1089618233,  1050427114,  1045806699],
(EngineCore_DP0 pid=59924)         [ 1058291493,  1054031549, -1118290313,  1065139792,  1043873392,
(EngineCore_DP0 pid=59924)           1042562639, -1088078357,  1048788613],
(EngineCore_DP0 pid=59924)         [-1098006954,  1051737880, -1095057535,  1047543672, -1091027351,
(EngineCore_DP0 pid=59924)          -1090929270,  1056194306,  1050131946],
(EngineCore_DP0 pid=59924)         [-1107837332, -1089749427,  1051541184,  1009106600, -1089225023,
(EngineCore_DP0 pid=59924)           1044594434,  1054883273, -1100202772],
(EngineCore_DP0 pid=59924)         [ 1049902780, -1093714249, -1119830393, -1091486056, -1091551759,
(EngineCore_DP0 pid=59924)          -1089159745, -1097187713, -1086308817],
(EngineCore_DP0 pid=59924)         [-1118814966, -1098432810, -1097744927, -1089094040,  1050623563,
(EngineCore_DP0 pid=59924)           1057242549,  1068121864,  1033911559],
(EngineCore_DP0 pid=59924)         [-1091453310, -1094992181, -1106919943,  1037778443,  1012514636,
(EngineCore_DP0 pid=59924)          -1113080295, -1093419188,  1048854258],
(EngineCore_DP0 pid=59924)         [-1088602493,  1057996292,  1049149200, -1100660984, -1098399996,
(EngineCore_DP0 pid=59924)          -1092960550,  1052262011,  1055440293],
(EngineCore_DP0 pid=59924)         [-1083883883,  1049705635, -1096466856, -1112916194, -1081557254,
(EngineCore_DP0 pid=59924)           1049640773,  1051541193, -1138278844],
(EngineCore_DP0 pid=59924)         [-1095614767,  1053998799,  1052327558, -1122812906, -1096237288,
(EngineCore_DP0 pid=59924)           1067892482,  1033780945, -1124876883]], device='npu:0',
(EngineCore_DP0 pid=59924)        dtype=torch.int32)
(EngineCore_DP0 pid=59924) camp2pconnector recv_attn_output success ,layer id is 0, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=59924) INFO 03-24 11:53:02 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 0
(EngineCore_DP0 pid=59924) INFO 03-24 11:53:02 [deepseek_v2.py:1532] ttg ffn compute_ffn_output for MLP
(EngineCore_DP0 pid=59924) cam send_ffn_output success ,layer id is 0,ubatch_idx is 0
(EngineCore_DP1 pid=59925) jcz dp_metadata_list:{0: DPMetadata(max_tokens_across_dp_cpu=tensor(20, dtype=torch.int32), num_tokens_across_dp_cpu=tensor([20, 20], dtype=torch.int32), local_sizes=None)} is_attn_graph_capturing:False is_warmup:False
(EngineCore_DP1 pid=59925) jcz _ffn_forward max_num_tokens:20
(EngineCore_DP1 pid=59925) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=59925) ttg recv_attn_output compute_gate: 0, topk_ids: tensor([[-1103643252,  1064222517, -1096630728,  1032437295,  1036959503,
(EngineCore_DP1 pid=59925)          -1103151856,  1053834948, -1093452041],
(EngineCore_DP1 pid=59925)         [ 1020051332,  1038368561, -1091813763, -1113309482,  1040498093,
(EngineCore_DP1 pid=59925)           1046789876, -1088569854,  1059503854],
(EngineCore_DP1 pid=59925)         [ 1032830669,  1039908377, -1109639487,  1017495353,  1044758318,
(EngineCore_DP1 pid=59925)           1041349679, -1095057648, -1111277813],
(EngineCore_DP1 pid=59925)         [ 1048755902, -1097908505,  1044332229, -1095582022,  1037614692,
(EngineCore_DP1 pid=59925)          -1090502881,  1046200073,  1034370855],
(EngineCore_DP1 pid=59925)         [-1083785649,  1032044285,  1033912175, -1122976193, -1093648547,
(EngineCore_DP1 pid=59925)           1051114871,  1048788736,  1056030385],
(EngineCore_DP1 pid=59925)         [-1116848749, -1095713246, -1095844379, -1090077549,  1036828084,
(EngineCore_DP1 pid=59925)          -1096106232,  1052655002,  1033289355],
(EngineCore_DP1 pid=59925)         [ 1056292151,  1056325391,  1058586082, -1086603543, -1099874471,
(EngineCore_DP1 pid=59925)           1061961359,  1061961392,  1043709470],
(EngineCore_DP1 pid=59925)         [ 1053376256, -1094041967, -1082212492, -1102955002, -1082474977,
(EngineCore_DP1 pid=59925)          -1093320875,  1069760182,  1010974384],
(EngineCore_DP1 pid=59925)         [-1126220052,  1063960300, -1089160151, -1115931033, -1097974109,
(EngineCore_DP1 pid=59925)           1045020419, -1128317066, -1092141202],
(EngineCore_DP1 pid=59925)         [-1100464417, -1107214653,  1051606544, -1086309475, -1110524210,
(EngineCore_DP1 pid=59925)           1067138863,  1035779752,  1067269602],
(EngineCore_DP1 pid=59925)         [-1102135627,  1042169444,  1039515407,  1025851200,  1047903470,
(EngineCore_DP1 pid=59925)          -1089618233,  1050427114,  1045806699],
(EngineCore_DP1 pid=59925)         [ 1058291493,  1054031549, -1118290313,  1065139792,  1043873392,
(EngineCore_DP1 pid=59925)           1042562639, -1088078357,  1048788613],
(EngineCore_DP1 pid=59925)         [-1098006954,  1051737880, -1095057535,  1047543672, -1091027351,
(EngineCore_DP1 pid=59925)          -1090929270,  1056194306,  1050131946],
(EngineCore_DP1 pid=59925)         [-1107837332, -1089749427,  1051541184,  1009106600, -1089225023,
(EngineCore_DP1 pid=59925)           1044594434,  1054883273, -1100202772],
(EngineCore_DP1 pid=59925)         [ 1049902780, -1093714249, -1119830393, -1091486056, -1091551759,
(EngineCore_DP1 pid=59925)          -1089159745, -1097187713, -1086308817],
(EngineCore_DP1 pid=59925)         [-1118814966, -1098432810, -1097744927, -1089094040,  1050623563,
(EngineCore_DP1 pid=59925)           1057242549,  1068121864,  1033911559],
(EngineCore_DP1 pid=59925)         [-1091453310, -1094992181, -1106919943,  1037778443,  1012514636,
(EngineCore_DP1 pid=59925)          -1113080295, -1093419188,  1048854258],
(EngineCore_DP1 pid=59925)         [-1088602493,  1057996292,  1049149200, -1100660984, -1098399996,
(EngineCore_DP1 pid=59925)          -1092960550,  1052262011,  1055440293],
(EngineCore_DP1 pid=59925)         [-1083883883,  1049705635, -1096466856, -1112916194, -1081557254,
(EngineCore_DP1 pid=59925)           1049640773,  1051541193, -1138278844],
(EngineCore_DP1 pid=59925)         [-1095614767,  1053998799,  1052327558, -1122812906, -1096237288,
(EngineCore_DP1 pid=59925)           1067892482,  1033780945, -1124876883]], device='npu:0',
(EngineCore_DP1 pid=59925)        dtype=torch.int32)
(EngineCore_DP1 pid=59925) camp2pconnector recv_attn_output success ,layer id is 0, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=59925) INFO 03-24 11:53:02 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 0
(EngineCore_DP1 pid=59925) INFO 03-24 11:53:02 [deepseek_v2.py:1532] ttg ffn compute_ffn_output for MLP
(EngineCore_DP1 pid=59925) cam send_ffn_output success ,layer id is 0,ubatch_idx is 0
(EngineCore_DP0 pid=59924) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=59924) ttg recv_attn_output compute_gate: 1, topk_ids: tensor([[ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP0 pid=59924)         [ 4, 25, 57, 55, 26, 56, 24, 60]], device='npu:0', dtype=torch.int32)
(EngineCore_DP0 pid=59924) camp2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=59924) INFO 03-24 11:53:02 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 1
(EngineCore_DP0 pid=59924) INFO 03-24 11:53:02 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=59924) cam send_ffn_output success ,layer id is 1,ubatch_idx is 0
(EngineCore_DP1 pid=59925) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=59925) ttg recv_attn_output compute_gate: 1, topk_ids: tensor([[ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60],
(EngineCore_DP1 pid=59925)         [ 4, 25, 57, 55, 26, 56, 24, 60]], device='npu:0', dtype=torch.int32)
(EngineCore_DP1 pid=59925) camp2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=59925) INFO 03-24 11:53:02 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 1
(EngineCore_DP1 pid=59925) INFO 03-24 11:53:02 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP1 pid=59925) cam send_ffn_output success ,layer id is 1,ubatch_idx is 0
(EngineCore_DP1 pid=59925) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=59925) ttg recv_attn_output compute_gate: 1, topk_ids: tensor([[46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP1 pid=59925)         [46,  8,  0, 19, 38, 51, 47, 60]], device='npu:0', dtype=torch.int32)
(EngineCore_DP1 pid=59925) camp2pconnector recv_attn_output success ,layer id is 2, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=59924) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=59924) ttg recv_attn_output compute_gate: 1, topk_ids: tensor([[46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 60, 31],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 47, 60],
(EngineCore_DP0 pid=59924)         [46,  8,  0, 19, 38, 51, 47, 60]], device='npu:0', dtype=torch.int32)
(EngineCore_DP0 pid=59924) camp2pconnector recv_attn_output success ,layer id is 2, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=59925) INFO 03-24 11:53:03 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 2
(EngineCore_DP1 pid=59925) INFO 03-24 11:53:03 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=59924) INFO 03-24 11:53:03 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 2
(EngineCore_DP0 pid=59924) INFO 03-24 11:53:03 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP1 pid=59925) cam send_ffn_output success ,layer id is 2,ubatch_idx is 0
(EngineCore_DP0 pid=59924) cam send_ffn_output success ,layer id is 2,ubatch_idx is 0
(EngineCore_DP0 pid=59924) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=59924) ttg recv_attn_output compute_gate: 1, topk_ids: tensor([[22, 55,  9, 45, 54, 28, 51, 23],
(EngineCore_DP0 pid=59924)         [22, 55, 45,  5, 59,  9, 12, 54],
(EngineCore_DP0 pid=59924)         [55, 45, 22, 36,  5, 24,  9, 11],
(EngineCore_DP0 pid=59924)         [ 9, 45,  1, 55, 42,  7, 46, 22],
(EngineCore_DP0 pid=59924)         [55, 45,  9, 22,  5,  1, 54, 13],
(EngineCore_DP0 pid=59924)         [22, 55, 63, 34,  9,  7,  5, 35],
(EngineCore_DP0 pid=59924)         [45, 55, 13,  9, 25,  1,  5, 42],
(EngineCore_DP0 pid=59924)         [22, 45, 55,  5, 15,  9,  1, 41],
(EngineCore_DP0 pid=59924)         [22,  9, 55, 45,  5,  1, 18, 48],
(EngineCore_DP0 pid=59924)         [22, 55, 45, 42,  9, 60, 13,  1],
(EngineCore_DP0 pid=59924)         [55, 45, 22, 25, 35,  9, 15, 31],
(EngineCore_DP0 pid=59924)         [22, 55,  9, 45, 54, 28,  1, 51],
(EngineCore_DP0 pid=59924)         [22, 55, 45,  5,  9, 59, 12, 54],
(EngineCore_DP0 pid=59924)         [55, 22, 45,  9, 36,  1,  5, 24],
(EngineCore_DP0 pid=59924)         [ 1,  9, 45, 55, 22, 46,  7,  5],
(EngineCore_DP0 pid=59924)         [22, 55, 45, 13,  9,  1,  7,  5],
(EngineCore_DP0 pid=59924)         [55, 45, 22,  9,  5, 46,  1, 48],
(EngineCore_DP0 pid=59924)         [22, 55,  9, 45,  1, 23, 59, 34],
(EngineCore_DP0 pid=59924)         [45, 22, 55, 23,  9,  1, 42,  7],
(EngineCore_DP0 pid=59924)         [55, 45, 22,  2,  9, 57, 60,  1]], device='npu:0', dtype=torch.int32)
(EngineCore_DP0 pid=59924) camp2pconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP0 pid=59924) INFO 03-24 11:53:03 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 3
(EngineCore_DP0 pid=59924) INFO 03-24 11:53:03 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP1 pid=59925) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=59925) ttg recv_attn_output compute_gate: 1, topk_ids: tensor([[22, 55,  9, 45, 54, 28, 51, 23],
(EngineCore_DP1 pid=59925)         [22, 55, 45,  5, 59,  9, 12, 54],
(EngineCore_DP1 pid=59925)         [55, 45, 22, 36,  5, 24,  9, 11],
(EngineCore_DP1 pid=59925)         [ 9, 45,  1, 55, 42,  7, 46, 22],
(EngineCore_DP1 pid=59925)         [55, 45,  9, 22,  5,  1, 54, 13],
(EngineCore_DP1 pid=59925)         [22, 55, 63, 34,  9,  7,  5, 35],
(EngineCore_DP1 pid=59925)         [45, 55, 13,  9, 25,  1,  5, 42],
(EngineCore_DP1 pid=59925)         [22, 45, 55,  5, 15,  9,  1, 41],
(EngineCore_DP1 pid=59925)         [22,  9, 55, 45,  5,  1, 18, 48],
(EngineCore_DP1 pid=59925)         [22, 55, 45, 42,  9, 60, 13,  1],
(EngineCore_DP1 pid=59925)         [55, 45, 22, 25, 35,  9, 15, 31],
(EngineCore_DP1 pid=59925)         [22, 55,  9, 45, 54, 28,  1, 51],
(EngineCore_DP1 pid=59925)         [22, 55, 45,  5,  9, 59, 12, 54],
(EngineCore_DP1 pid=59925)         [55, 22, 45,  9, 36,  1,  5, 24],
(EngineCore_DP1 pid=59925)         [ 1,  9, 45, 55, 22, 46,  7,  5],
(EngineCore_DP1 pid=59925)         [22, 55, 45, 13,  9,  1,  7,  5],
(EngineCore_DP1 pid=59925)         [55, 45, 22,  9,  5, 46,  1, 48],
(EngineCore_DP1 pid=59925)         [22, 55,  9, 45,  1, 23, 59, 34],
(EngineCore_DP1 pid=59925)         [45, 22, 55, 23,  9,  1, 42,  7],
(EngineCore_DP1 pid=59925)         [55, 45, 22,  2,  9, 57, 60,  1]], device='npu:0', dtype=torch.int32)
(EngineCore_DP1 pid=59925) camp2pconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0 recv_output:torch.Size([20, 2048])
(EngineCore_DP1 pid=59925) INFO 03-24 11:53:03 [deepseek_v2.py:1784] ttg compute_ffn_output layer_idx 3
(EngineCore_DP1 pid=59925) INFO 03-24 11:53:03 [deepseek_v2.py:1519] ttg ffn compute_ffn_output for MOE afd_forward
(EngineCore_DP0 pid=59924) cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
(EngineCore_DP1 pid=59925) cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
(EngineCore_DP1 pid=59925) rank 1 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP1 pid=59925) ERROR 03-24 11:53:03 [worker.py:314] FFN worker loop error: Error computing FFN: operator():build/CMakeFiles/torch_npu.dir/compiler_depend.ts:47 NPU function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507015
(EngineCore_DP1 pid=59925) ERROR 03-24 11:53:03 [worker.py:314] [ERROR] 2026-03-24-11:53:03 (PID:59925, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP1 pid=59925) ERROR 03-24 11:53:03 [worker.py:314] [Error]: The aicore execution is abnormal. 
(EngineCore_DP1 pid=59925) ERROR 03-24 11:53:03 [worker.py:314]         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP1 pid=59925) ERROR 03-24 11:53:03 [worker.py:314] EZ9999: Inner Error!
(EngineCore_DP1 pid=59925) ERROR 03-24 11:53:03 [worker.py:314] EZ9999[PID: 59925] 2026-03-24-11:53:03.622.265 (EZ9999):  The error from device(chipId:3, dieId:1), serial number is 9, there is an exception of fftsplus aivector error, core id is 22, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0xd8099741c4, mte error info: 0x7d030c4cc7, ifu error info: 0x20001eab29780, ccu error info: 0x784080ec1f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100002080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP1 pid=59925) ERROR 03-24 11:53:03 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP1 pid=59925) ERROR 03-24 11:53:03 [worker.py:314]        The extend info: errcode:(0, 0x200000000000000, 0) errorStr: The MPU address access is invalid. fixp_error0 info: 0x30c4cc7, fixp_error1 info: 0x7d, fsmId:0, tslot:3, thread:0, ctxid:0, blk:0, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP1 pid=59925) ERROR 03-24 11:53:03 [worker.py:314]        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP1 pid=59925) ERROR 03-24 11:53:03 [worker.py:314]        rtStreamSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=59925) ERROR 03-24 11:53:03 [worker.py:314]        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=59925) ERROR 03-24 11:53:03 [worker.py:314] 
(EngineCore_DP1 pid=59925) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP1 pid=59925) Traceback (most recent call last):
(EngineCore_DP1 pid=59925)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 166, in execute_model
(EngineCore_DP1 pid=59925)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, dp_metadata_list=dp_metadata_list)
(EngineCore_DP1 pid=59925)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 459, in _ffn_forward
(EngineCore_DP1 pid=59925)     recv_output = self.connector.recv_attn_output(metadata=afd_connector_data, ubatch_idx=ubatch_idx)
(EngineCore_DP1 pid=59925)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=59925)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 357, in recv_attn_output
(EngineCore_DP1 pid=59925)     print(f"ttg recv_attn_output compute_gate: {compute_gate}, "
(EngineCore_DP1 pid=59925)           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=59925)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor.py", line 1130, in __format__
(EngineCore_DP1 pid=59925)     return object.__format__(self, format_spec)
(EngineCore_DP1 pid=59925)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=59925)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor.py", line 590, in __repr__
(EngineCore_DP1 pid=59925)     return torch._tensor_str._str(self, tensor_contents=tensor_contents)
(EngineCore_DP1 pid=59925)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=59925)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor_str.py", line 726, in _str
(EngineCore_DP1 pid=59925)     return _str_intern(self, tensor_contents=tensor_contents)
(EngineCore_DP1 pid=59925)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=59925)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor_str.py", line 647, in _str_intern
(EngineCore_DP1 pid=59925)     tensor_str = _tensor_str(self, indent)
(EngineCore_DP0 pid=59924) rank 0 get max_num_tokens 20 from dp_metadata_list with group_size 1
(EngineCore_DP0 pid=59924) ERROR 03-24 11:53:03 [worker.py:314] FFN worker loop error: Error computing FFN: operator():build/CMakeFiles/torch_npu.dir/compiler_depend.ts:47 NPU function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507015
(EngineCore_DP0 pid=59924) ERROR 03-24 11:53:03 [worker.py:314] [ERROR] 2026-03-24-11:53:03 (PID:59924, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP0 pid=59924) ERROR 03-24 11:53:03 [worker.py:314] [Error]: The aicore execution is abnormal. 
(EngineCore_DP0 pid=59924) ERROR 03-24 11:53:03 [worker.py:314]         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP0 pid=59924) ERROR 03-24 11:53:03 [worker.py:314] EZ9999: Inner Error!
(EngineCore_DP0 pid=59924) ERROR 03-24 11:53:03 [worker.py:314] EZ9999[PID: 59924] 2026-03-24-11:53:03.614.538 (EZ9999):  The error from device(chipId:3, dieId:0), serial number is 9, there is an exception of fftsplus aivector error, core id is 16, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0x8112552f1b, mte error info: 0x7d030be4c7, ifu error info: 0x20001eab29780, ccu error info: 0x17e541701f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100002080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP0 pid=59924) ERROR 03-24 11:53:03 [worker.py:314]         TraceBack (most recent call last):
(EngineCore_DP0 pid=59924) ERROR 03-24 11:53:03 [worker.py:314]        The extend info: errcode:(0, 0x200000000000000, 0) errorStr: The MPU address access is invalid. fixp_error0 info: 0x30be4c7, fixp_error1 info: 0x7d, fsmId:0, tslot:5, thread:0, ctxid:0, blk:0, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP0 pid=59924) ERROR 03-24 11:53:03 [worker.py:314]        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP0 pid=59924) ERROR 03-24 11:53:03 [worker.py:314]        rtStreamSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP0 pid=59924) ERROR 03-24 11:53:03 [worker.py:314]        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP0 pid=59924) ERROR 03-24 11:53:03 [worker.py:314] 
(EngineCore_DP1 pid=59925)                  ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59924) Exception in thread Thread-4 (ffn_worker_loop):
(EngineCore_DP1 pid=59925)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor_str.py", line 379, in _tensor_str
(EngineCore_DP0 pid=59924) Traceback (most recent call last):
(EngineCore_DP0 pid=59924)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 166, in execute_model
(EngineCore_DP1 pid=59925)     formatter = _Formatter(get_summarized_data(self) if summarize else self)
(EngineCore_DP1 pid=59925)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=59925)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor_str.py", line 142, in __init__
(EngineCore_DP0 pid=59924)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, dp_metadata_list=dp_metadata_list)
(EngineCore_DP1 pid=59925)     value_str = f"{value}"
(EngineCore_DP0 pid=59924)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 459, in _ffn_forward
(EngineCore_DP1 pid=59925)                 ^^^^^^^^^^
(EngineCore_DP1 pid=59925)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor.py", line 1129, in __format__
(EngineCore_DP0 pid=59924)     recv_output = self.connector.recv_attn_output(metadata=afd_connector_data, ubatch_idx=ubatch_idx)
(EngineCore_DP1 pid=59925)     return self.detach().item().__format__(format_spec)
(EngineCore_DP1 pid=59925)            ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59924)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=59925) RuntimeError: operator():build/CMakeFiles/torch_npu.dir/compiler_depend.ts:47 NPU function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507015
(EngineCore_DP0 pid=59924)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 357, in recv_attn_output
(EngineCore_DP1 pid=59925) [ERROR] 2026-03-24-11:53:03 (PID:59925, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP1 pid=59925) [Error]: The aicore execution is abnormal. 
(EngineCore_DP1 pid=59925)         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP1 pid=59925) EZ9999: Inner Error!
(EngineCore_DP1 pid=59925) EZ9999[PID: 59925] 2026-03-24-11:53:03.622.265 (EZ9999):  The error from device(chipId:3, dieId:1), serial number is 9, there is an exception of fftsplus aivector error, core id is 22, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0xd8099741c4, mte error info: 0x7d030c4cc7, ifu error info: 0x20001eab29780, ccu error info: 0x784080ec1f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100002080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP1 pid=59925)         TraceBack (most recent call last):
(EngineCore_DP1 pid=59925)        The extend info: errcode:(0, 0x200000000000000, 0) errorStr: The MPU address access is invalid. fixp_error0 info: 0x30c4cc7, fixp_error1 info: 0x7d, fsmId:0, tslot:3, thread:0, ctxid:0, blk:0, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP1 pid=59925)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP1 pid=59925)        rtStreamSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=59925)        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=59925) 
(EngineCore_DP1 pid=59925) 
(EngineCore_DP1 pid=59925) The above exception was the direct cause of the following exception:
(EngineCore_DP1 pid=59925) 
(EngineCore_DP1 pid=59925) Traceback (most recent call last):
(EngineCore_DP0 pid=59924)     print(f"ttg recv_attn_output compute_gate: {compute_gate}, "
(EngineCore_DP1 pid=59925)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=59924)           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59924)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor.py", line 1130, in __format__
(EngineCore_DP1 pid=59925)     self.run()
(EngineCore_DP1 pid=59925)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=59924)     return object.__format__(self, format_spec)
(EngineCore_DP0 pid=59924)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59924)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor.py", line 590, in __repr__
(EngineCore_DP1 pid=59925)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=59925)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 307, in ffn_worker_loop
(EngineCore_DP0 pid=59924)     return torch._tensor_str._str(self, tensor_contents=tensor_contents)
(EngineCore_DP1 pid=59925)     self.model_runner.execute_model(
(EngineCore_DP0 pid=59924)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=59925)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=59924)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor_str.py", line 726, in _str
(EngineCore_DP1 pid=59925)     return func(*args, **kwargs)
(EngineCore_DP1 pid=59925)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=59925)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 169, in execute_model
(EngineCore_DP0 pid=59924)     return _str_intern(self, tensor_contents=tensor_contents)
(EngineCore_DP1 pid=59925)     raise ValueError(
(EngineCore_DP0 pid=59924)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=59925) ValueError: Error computing FFN: operator():build/CMakeFiles/torch_npu.dir/compiler_depend.ts:47 NPU function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507015
(EngineCore_DP0 pid=59924)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor_str.py", line 647, in _str_intern
(EngineCore_DP1 pid=59925) [ERROR] 2026-03-24-11:53:03 (PID:59925, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP1 pid=59925) [Error]: The aicore execution is abnormal. 
(EngineCore_DP1 pid=59925)         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP1 pid=59925) EZ9999: Inner Error!
(EngineCore_DP1 pid=59925) EZ9999[PID: 59925] 2026-03-24-11:53:03.622.265 (EZ9999):  The error from device(chipId:3, dieId:1), serial number is 9, there is an exception of fftsplus aivector error, core id is 22, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0xd8099741c4, mte error info: 0x7d030c4cc7, ifu error info: 0x20001eab29780, ccu error info: 0x784080ec1f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100002080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP1 pid=59925)         TraceBack (most recent call last):
(EngineCore_DP1 pid=59925)        The extend info: errcode:(0, 0x200000000000000, 0) errorStr: The MPU address access is invalid. fixp_error0 info: 0x30c4cc7, fixp_error1 info: 0x7d, fsmId:0, tslot:3, thread:0, ctxid:0, blk:0, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP1 pid=59925)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP1 pid=59925)        rtStreamSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP1 pid=59925)        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP1 pid=59925) 
(EngineCore_DP0 pid=59924)     tensor_str = _tensor_str(self, indent)
(EngineCore_DP0 pid=59924)                  ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59924)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor_str.py", line 379, in _tensor_str
(EngineCore_DP0 pid=59924)     formatter = _Formatter(get_summarized_data(self) if summarize else self)
(EngineCore_DP0 pid=59924)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59924)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor_str.py", line 142, in __init__
(EngineCore_DP0 pid=59924)     value_str = f"{value}"
(EngineCore_DP0 pid=59924)                 ^^^^^^^^^^
(EngineCore_DP0 pid=59924)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/_tensor.py", line 1129, in __format__
(EngineCore_DP0 pid=59924)     return self.detach().item().__format__(format_spec)
(EngineCore_DP0 pid=59924)            ^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59924) RuntimeError: operator():build/CMakeFiles/torch_npu.dir/compiler_depend.ts:47 NPU function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507015
(EngineCore_DP0 pid=59924) [ERROR] 2026-03-24-11:53:03 (PID:59924, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP0 pid=59924) [Error]: The aicore execution is abnormal. 
(EngineCore_DP0 pid=59924)         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP0 pid=59924) EZ9999: Inner Error!
(EngineCore_DP0 pid=59924) EZ9999[PID: 59924] 2026-03-24-11:53:03.614.538 (EZ9999):  The error from device(chipId:3, dieId:0), serial number is 9, there is an exception of fftsplus aivector error, core id is 16, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0x8112552f1b, mte error info: 0x7d030be4c7, ifu error info: 0x20001eab29780, ccu error info: 0x17e541701f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100002080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP0 pid=59924)         TraceBack (most recent call last):
(EngineCore_DP0 pid=59924)        The extend info: errcode:(0, 0x200000000000000, 0) errorStr: The MPU address access is invalid. fixp_error0 info: 0x30be4c7, fixp_error1 info: 0x7d, fsmId:0, tslot:5, thread:0, ctxid:0, blk:0, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP0 pid=59924)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP0 pid=59924)        rtStreamSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP0 pid=59924)        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP0 pid=59924) 
(EngineCore_DP0 pid=59924) 
(EngineCore_DP0 pid=59924) The above exception was the direct cause of the following exception:
(EngineCore_DP0 pid=59924) 
(EngineCore_DP0 pid=59924) Traceback (most recent call last):
(EngineCore_DP0 pid=59924)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=59924)     self.run()
(EngineCore_DP0 pid=59924)   File "/usr/local/python3.11.14/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=59924)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=59924)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 307, in ffn_worker_loop
(EngineCore_DP0 pid=59924)     self.model_runner.execute_model(
(EngineCore_DP0 pid=59924)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=59924)     return func(*args, **kwargs)
(EngineCore_DP0 pid=59924)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=59924)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 169, in execute_model
(EngineCore_DP0 pid=59924)     raise ValueError(
(EngineCore_DP0 pid=59924) ValueError: Error computing FFN: operator():build/CMakeFiles/torch_npu.dir/compiler_depend.ts:47 NPU function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507015
(EngineCore_DP0 pid=59924) [ERROR] 2026-03-24-11:53:03 (PID:59924, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(EngineCore_DP0 pid=59924) [Error]: The aicore execution is abnormal. 
(EngineCore_DP0 pid=59924)         Rectify the fault based on the error information in the ascend log.
(EngineCore_DP0 pid=59924) EZ9999: Inner Error!
(EngineCore_DP0 pid=59924) EZ9999[PID: 59924] 2026-03-24-11:53:03.614.538 (EZ9999):  The error from device(chipId:3, dieId:0), serial number is 9, there is an exception of fftsplus aivector error, core id is 16, error code = 0, dump info: pc start: 0x12c08124d000, current: 0x12c08124fbd0, vec error info: 0x8112552f1b, mte error info: 0x7d030be4c7, ifu error info: 0x20001eab29780, ccu error info: 0x17e541701f0000e8, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c100002080.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:347]
(EngineCore_DP0 pid=59924)         TraceBack (most recent call last):
(EngineCore_DP0 pid=59924)        The extend info: errcode:(0, 0x200000000000000, 0) errorStr: The MPU address access is invalid. fixp_error0 info: 0x30be4c7, fixp_error1 info: 0x7d, fsmId:0, tslot:5, thread:0, ctxid:0, blk:0, sublk:0, subErrType:4.[FUNC:PrintCoreInfo][FILE:device_error_core_proc.cc][LINE:360]
(EngineCore_DP0 pid=59924)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1493]
(EngineCore_DP0 pid=59924)        rtStreamSynchronizeWithTimeout execution failed, reason=aicore exception[FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:61]
(EngineCore_DP0 pid=59924)        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:148]
(EngineCore_DP0 pid=59924) 
