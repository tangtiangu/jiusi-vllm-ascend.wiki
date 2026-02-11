A侧EP0处理请求时部分日志：
行 25409: [1;36m(EngineCore_DP0 pid=51927)[0;0m INFO 02-11 16:09:06 [model_runner_v1.py:2007] jcz execute_model ubatch_slices is None
	行 26150: [1;36m(EngineCore_DP0 pid=51927)[0;0m /home/t00791201/sources/jiusi-vllm-ascend/vllm_ascend/attention/mla_v1.py:746: UserWarning: To copy construct from a tensor, it is recommended to use sourceTensor.detach().clone() or sourceTensor.detach().clone().requires_grad_(True), rather than torch.tensor(sourceTensor).
	行 26151: [1;36m(EngineCore_DP0 pid=51927)[0;0m   seqlen=torch.tensor(
	行 26162: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 0, hidden_states_0: tensor([[-1.4343e-03, -2.3499e-03,  3.4637e-03,  ..., -3.9482e-04,
	行 26163: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -2.5330e-03,  2.0599e-03],
	行 26164: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-1.9379e-03,  1.4231e-06,  1.0147e-03,  ..., -1.5259e-05,
	行 26165: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -6.1035e-04,  4.2534e-04],
	行 26166: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-3.2997e-04, -6.8283e-04,  2.3499e-03,  ..., -3.2043e-03,
	行 26167: [1;36m(EngineCore_DP0 pid=51927)[0;0m           1.4210e-04,  4.5166e-03],
	行 26168: [1;36m(EngineCore_DP0 pid=51927)[0;0m         ...,
	行 26169: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-6.8665e-05,  4.0588e-03,  2.3346e-03,  ..., -6.8665e-03,
	行 26170: [1;36m(EngineCore_DP0 pid=51927)[0;0m           5.8746e-04,  3.1128e-03],
	行 26171: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-1.3657e-03, -3.1471e-04,  5.3024e-04,  ...,  7.1716e-04,
	行 26172: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -1.0452e-03,  1.5736e-04],
	行 26173: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-3.8385e-05,  1.3428e-03,  2.3346e-03,  ..., -2.4719e-03,
	行 26174: [1;36m(EngineCore_DP0 pid=51927)[0;0m           5.3787e-04,  3.4332e-03]], device='npu:0', dtype=torch.bfloat16)
	行 26175: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 1, hidden_states_0: tensor([[ 2.7161e-03,  3.6926e-03,  5.5542e-03,  ..., -8.0585e-05,
	行 26176: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -1.9379e-03,  1.3123e-03],
	行 26177: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 1.6479e-03,  2.1515e-03, -5.4169e-04,  ..., -5.1117e-04,
	行 26178: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -8.0490e-04,  2.8076e-03],
	行 26179: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-5.1498e-04, -5.0354e-03, -3.8338e-04,  ..., -1.3504e-03,
	行 26180: [1;36m(EngineCore_DP0 pid=51927)[0;0m           4.0531e-05,  1.9073e-03],
	行 26181: [1;36m(EngineCore_DP0 pid=51927)[0;0m         ...,
	行 26182: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 4.2343e-04, -5.1880e-04, -2.0294e-03,  ...,  6.1417e-04,
	行 26183: [1;36m(EngineCore_DP0 pid=51927)[0;0m           8.8501e-04,  2.8801e-04],
	行 26184: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 1.5488e-03,  3.2425e-04,  1.1921e-04,  ...,  3.3569e-04,
	行 26185: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -1.1749e-03,  2.3804e-03],
	行 26186: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 2.9144e-03,  3.2425e-04, -3.1738e-03,  ...,  9.0408e-04,
	行 26187: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -1.2512e-03,  3.2806e-03]], device='npu:0', dtype=torch.bfloat16)
	行 26188: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 2, hidden_states_0: tensor([[ 4.9438e-03, -1.1673e-03, -1.1139e-03,  ...,  2.2278e-03,
	行 26189: [1;36m(EngineCore_DP0 pid=51927)[0;0m           4.4861e-03,  2.8839e-03],
	行 26190: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 2.1362e-03,  1.0147e-03,  1.6937e-03,  ...,  2.4567e-03,
	行 26191: [1;36m(EngineCore_DP0 pid=51927)[0;0m           4.5776e-03,  4.2419e-03],
	行 26192: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 1.8387e-03, -6.8970e-03, -6.5613e-03,  ...,  3.2043e-04,
	行 26193: [1;36m(EngineCore_DP0 pid=51927)[0;0m           5.7068e-03,  3.7994e-03],
	行 26194: [1;36m(EngineCore_DP0 pid=51927)[0;0m         ...,
	行 26195: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 1.1673e-03,  1.6327e-03, -1.0376e-03,  ...,  5.4932e-04,
	行 26196: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -1.2398e-05,  4.2114e-03],
	行 26197: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 1.7395e-03, -2.7847e-04,  1.4114e-03,  ...,  2.4414e-03,
	行 26198: [1;36m(EngineCore_DP0 pid=51927)[0;0m           1.4496e-03,  2.7771e-03],
	行 26199: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 1.4496e-03, -2.8610e-04,  3.2196e-03,  ...,  1.0757e-03,
	行 26200: [1;36m(EngineCore_DP0 pid=51927)[0;0m           2.9755e-03,  4.3640e-03]], device='npu:0', dtype=torch.bfloat16)
	行 26201: [1;36m(EngineCore_DP0 pid=51927)[0;0m INFO 02-11 16:09:06 [deepseek_v2.py:1012] jcz deepseekv2 layer_idx:3 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0x7f59d8b00750>, afd_tokens_lens=[9], num_of_stages=1) hidden_states:torch.Size([9, 7168])
	行 26202: [1;36m(EngineCore_DP0 pid=51927)[0;0m INFO 02-11 16:09:06 [deepseek_v2.py:1014] jcz deepseekv2 layer_idx:3 start_loc:[0] start_idx:0 end_idx:9 stage_idx:0
	行 26203: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 3, hidden_states_2: tensor([[ 0.0087,  0.0219,  0.0874,  ..., -0.0098, -0.0193,  0.0669],
	行 26204: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0535,  0.0327,  0.0111,  ..., -0.0074,  0.1157, -0.0884],
	行 26205: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0513,  0.0120, -0.0635,  ...,  0.0075,  0.1040, -0.1787],
	行 26206: [1;36m(EngineCore_DP0 pid=51927)[0;0m         ...,
	行 26207: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-0.0442, -0.0082,  0.0596,  ..., -0.0028,  0.0801,  0.0840],
	行 26208: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-0.0058, -0.0254,  0.0136,  ..., -0.0034,  0.0732,  0.0713],
	行 26209: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0342, -0.0479,  0.0325,  ...,  0.0056, -0.0586, -0.0459]],
	行 26210: [1;36m(EngineCore_DP0 pid=51927)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 26211: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg send_attn_output layer_idx: 3, hidden_states: tensor([[ 0.0087,  0.0219,  0.0874,  ..., -0.0098, -0.0193,  0.0669],
	行 26212: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0535,  0.0327,  0.0111,  ..., -0.0074,  0.1157, -0.0884],
	行 26213: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0513,  0.0120, -0.0635,  ...,  0.0075,  0.1040, -0.1787],
	行 26214: [1;36m(EngineCore_DP0 pid=51927)[0;0m         ...,
	行 26215: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-0.0442, -0.0082,  0.0596,  ..., -0.0028,  0.0801,  0.0840],
	行 26216: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-0.0058, -0.0254,  0.0136,  ..., -0.0034,  0.0732,  0.0713],
	行 26217: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0342, -0.0479,  0.0325,  ...,  0.0056, -0.0586, -0.0459]],
	行 26218: [1;36m(EngineCore_DP0 pid=51927)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([9, 7168])
	行 26219: [1;36m(EngineCore_DP0 pid=51927)[0;0m INFO 02-11 16:09:06 [deepseek_v2.py:1012] jcz deepseekv2 layer_idx:4 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0x7f59d8b00750>, afd_tokens_lens=[9], num_of_stages=1) hidden_states:torch.Size([9, 7168])
	行 26220: [1;36m(EngineCore_DP0 pid=51927)[0;0m INFO 02-11 16:09:06 [deepseek_v2.py:1014] jcz deepseekv2 layer_idx:4 start_loc:[0] start_idx:0 end_idx:9 stage_idx:0
	行 26333: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_1: tensor([[-0.0007, -0.0132, -0.0334,  ..., -0.0149, -0.0122,  0.0033],
	行 26334: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0055,  0.0033, -0.0031,  ...,  0.0023, -0.0082,  0.0019],
	行 26335: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-0.0045, -0.0070,  0.0037,  ...,  0.0019,  0.0059, -0.0049],
	行 26336: [1;36m(EngineCore_DP0 pid=51927)[0;0m         ...,
	行 26337: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0142, -0.0093, -0.0027,  ...,  0.0029,  0.0039, -0.0011],
	行 26338: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0020,  0.0032, -0.0019,  ...,  0.0004, -0.0021, -0.0007],
	行 26339: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-0.0029,  0.0021,  0.0061,  ...,  0.0023,  0.0003, -0.0091]],
	行 26340: [1;36m(EngineCore_DP0 pid=51927)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 26607: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_2: tensor([[ 1.1963e-02,  1.1587e-04,  1.9897e-02,  ..., -3.4424e-02,
	行 26608: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -6.3477e-02,  1.0071e-02],
	行 26609: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 5.8594e-02,  6.1768e-02,  1.3794e-02,  ..., -7.4463e-03,
	行 26610: [1;36m(EngineCore_DP0 pid=51927)[0;0m           5.4443e-02, -1.7480e-01],
	行 26611: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 2.5146e-02,  9.3460e-04, -3.8574e-02,  ...,  2.3071e-02,
	行 26612: [1;36m(EngineCore_DP0 pid=51927)[0;0m           1.0205e-01, -2.4707e-01],
	行 26613: [1;36m(EngineCore_DP0 pid=51927)[0;0m         ...,
	行 26614: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-2.4048e-02, -2.5513e-02,  5.8350e-02,  ...,  3.5553e-03,
	行 26615: [1;36m(EngineCore_DP0 pid=51927)[0;0m           8.2031e-02,  4.1260e-02],
	行 26616: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-2.1362e-02,  4.6539e-04, -7.5989e-03,  ...,  2.4872e-03,
	行 26617: [1;36m(EngineCore_DP0 pid=51927)[0;0m           3.6621e-02,  3.0884e-02],
	行 26618: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 1.5259e-02, -4.4922e-02,  3.9795e-02,  ...,  2.6245e-02,
	行 26619: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -4.4922e-02, -1.0352e-01]], device='npu:0', dtype=torch.bfloat16)
	行 26632: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg send_attn_output layer_idx: 4, hidden_states: tensor([[ 1.1963e-02,  1.1587e-04,  1.9897e-02,  ..., -3.4424e-02,
	行 26633: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -6.3477e-02,  1.0071e-02],
	行 26634: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 5.8594e-02,  6.1768e-02,  1.3794e-02,  ..., -7.4463e-03,
	行 26635: [1;36m(EngineCore_DP0 pid=51927)[0;0m           5.4443e-02, -1.7480e-01],
	行 26636: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 2.5146e-02,  9.3460e-04, -3.8574e-02,  ...,  2.3071e-02,
	行 26637: [1;36m(EngineCore_DP0 pid=51927)[0;0m           1.0205e-01, -2.4707e-01],
	行 26638: [1;36m(EngineCore_DP0 pid=51927)[0;0m         ...,
	行 26639: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-2.4048e-02, -2.5513e-02,  5.8350e-02,  ...,  3.5553e-03,
	行 26640: [1;36m(EngineCore_DP0 pid=51927)[0;0m           8.2031e-02,  4.1260e-02],
	行 26641: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-2.1362e-02,  4.6539e-04, -7.5989e-03,  ...,  2.4872e-03,
	行 26642: [1;36m(EngineCore_DP0 pid=51927)[0;0m           3.6621e-02,  3.0884e-02],
	行 26643: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 1.5259e-02, -4.4922e-02,  3.9795e-02,  ...,  2.6245e-02,
	行 26644: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -4.4922e-02, -1.0352e-01]], device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([9, 7168])
	行 26645: [1;36m(EngineCore_DP0 pid=51927)[0;0m INFO 02-11 16:09:06 [deepseek_v2.py:1012] jcz deepseekv2 layer_idx:5 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0x7f59d8b00750>, afd_tokens_lens=[9], num_of_stages=1) hidden_states:torch.Size([9, 7168])
	行 26646: [1;36m(EngineCore_DP0 pid=51927)[0;0m INFO 02-11 16:09:06 [deepseek_v2.py:1014] jcz deepseekv2 layer_idx:5 start_loc:[0] start_idx:0 end_idx:9 stage_idx:0
	行 26767: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_1: tensor([[ 8.0872e-04, -8.5449e-03,  5.1270e-03,  ...,  3.6774e-03,
	行 26768: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -3.3417e-03,  3.9978e-03],
	行 26769: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-5.6839e-04, -4.6692e-03,  9.3079e-04,  ..., -1.1841e-02,
	行 26770: [1;36m(EngineCore_DP0 pid=51927)[0;0m           4.9744e-03, -9.0027e-04],
	行 26771: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-1.2040e-05, -9.9945e-04,  9.4604e-03,  ..., -2.6978e-02,
	行 26772: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -5.0964e-03, -1.7212e-02],
	行 26773: [1;36m(EngineCore_DP0 pid=51927)[0;0m         ...,
	行 26774: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-1.3962e-03, -4.1389e-04, -1.1597e-03,  ..., -4.9591e-04,
	行 26775: [1;36m(EngineCore_DP0 pid=51927)[0;0m           6.6376e-04, -2.5177e-04],
	行 26776: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-6.0120e-03, -6.5308e-03,  1.0071e-02,  ..., -5.0659e-03,
	行 26777: [1;36m(EngineCore_DP0 pid=51927)[0;0m           4.3945e-03,  8.5354e-05],
	行 26778: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 9.2773e-03, -4.6997e-03,  3.9062e-03,  ..., -7.7515e-03,
	行 26779: [1;36m(EngineCore_DP0 pid=51927)[0;0m           9.0942e-03, -8.9111e-03]], device='npu:0', dtype=torch.bfloat16)
	行 27040: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_2: tensor([[ 0.0304, -0.0294,  0.0354,  ..., -0.0265, -0.0476,  0.0659],
	行 27041: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0552,  0.0596,  0.0006,  ..., -0.0157,  0.0771, -0.1377],
	行 27042: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0339, -0.0040, -0.0366,  ...,  0.0102,  0.0879, -0.2559],
	行 27043: [1;36m(EngineCore_DP0 pid=51927)[0;0m         ...,
	行 27044: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-0.0170, -0.0513,  0.0757,  ...,  0.0068,  0.0850,  0.1226],
	行 27045: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-0.0430, -0.0786,  0.0317,  ..., -0.0018,  0.0498,  0.0742],
	行 27046: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0461, -0.0957,  0.0391,  ...,  0.0187, -0.0254, -0.0923]],
	行 27047: [1;36m(EngineCore_DP0 pid=51927)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 27058: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg send_attn_output layer_idx: 5, hidden_states: tensor([[ 0.0304, -0.0294,  0.0354,  ..., -0.0265, -0.0476,  0.0659],
	行 27059: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0552,  0.0596,  0.0006,  ..., -0.0157,  0.0771, -0.1377],
	行 27060: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0339, -0.0040, -0.0366,  ...,  0.0102,  0.0879, -0.2559],
	行 27061: [1;36m(EngineCore_DP0 pid=51927)[0;0m         ...,
	行 27062: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-0.0170, -0.0513,  0.0757,  ...,  0.0068,  0.0850,  0.1226],
	行 27063: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-0.0430, -0.0786,  0.0317,  ..., -0.0018,  0.0498,  0.0742],
	行 27064: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0461, -0.0957,  0.0391,  ...,  0.0187, -0.0254, -0.0923]],
	行 27065: [1;36m(EngineCore_DP0 pid=51927)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([9, 7168])
	行 27066: [1;36m(EngineCore_DP0 pid=51927)[0;0m INFO 02-11 16:09:06 [deepseek_v2.py:1012] jcz deepseekv2 layer_idx:6 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0x7f59d8b00750>, afd_tokens_lens=[9], num_of_stages=1) hidden_states:torch.Size([9, 7168])
	行 27067: [1;36m(EngineCore_DP0 pid=51927)[0;0m INFO 02-11 16:09:06 [deepseek_v2.py:1014] jcz deepseekv2 layer_idx:6 start_loc:[0] start_idx:0 end_idx:9 stage_idx:0
	行 27188: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 6, hidden_states_1: tensor([[-4.5471e-03, -2.0905e-03,  1.3885e-03,  ..., -8.4839e-03,
	行 27189: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -2.8839e-03, -4.1199e-03],
	行 27190: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-3.3722e-03, -2.5482e-03, -1.5411e-03,  ...,  4.0283e-03,
	行 27191: [1;36m(EngineCore_DP0 pid=51927)[0;0m           6.2866e-03, -7.8201e-04],
	行 27192: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 1.0376e-02,  1.2817e-02,  1.2451e-02,  ...,  3.1738e-02,
	行 27193: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -3.7354e-02, -1.7334e-02],
	行 27194: [1;36m(EngineCore_DP0 pid=51927)[0;0m         ...,
	行 27195: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 4.6082e-03,  1.5030e-03, -6.2256e-03,  ..., -7.9956e-03,
	行 27196: [1;36m(EngineCore_DP0 pid=51927)[0;0m           9.2163e-03, -1.1902e-02],
	行 27197: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 4.1485e-05, -6.6528e-03, -5.7068e-03,  ...,  1.4877e-04,
	行 27198: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -6.4392e-03, -6.4392e-03],
	行 27199: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 6.9275e-03,  4.2725e-03,  1.0986e-02,  ..., -1.7334e-02,
	行 27200: [1;36m(EngineCore_DP0 pid=51927)[0;0m          -8.7891e-03, -9.7656e-03]], device='npu:0', dtype=torch.bfloat16)
	行 27461: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 6, hidden_states_2: tensor([[ 0.0664, -0.0938,  0.0299,  ..., -0.0430, -0.1206,  0.0356],
	行 27462: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0693, -0.0055, -0.0352,  ..., -0.0115,  0.1104, -0.1582],
	行 27463: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0776,  0.0171, -0.0630,  ...,  0.0288,  0.0203, -0.2793],
	行 27464: [1;36m(EngineCore_DP0 pid=51927)[0;0m         ...,
	行 27465: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-0.0688, -0.0732,  0.0933,  ...,  0.0028,  0.0771,  0.1147],
	行 27466: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-0.0747, -0.1748, -0.0317,  ...,  0.0084, -0.0947,  0.0425],
	行 27467: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0962, -0.1377,  0.0723,  ...,  0.0190, -0.1406, -0.1689]],
	行 27468: [1;36m(EngineCore_DP0 pid=51927)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 27479: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg send_attn_output layer_idx: 6, hidden_states: tensor([[ 0.0664, -0.0938,  0.0299,  ..., -0.0430, -0.1206,  0.0356],
	行 27480: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0693, -0.0055, -0.0352,  ..., -0.0115,  0.1104, -0.1582],
	行 27481: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0776,  0.0171, -0.0630,  ...,  0.0288,  0.0203, -0.2793],
	行 27482: [1;36m(EngineCore_DP0 pid=51927)[0;0m         ...,
	行 27483: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-0.0688, -0.0732,  0.0933,  ...,  0.0028,  0.0771,  0.1147],
	行 27484: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [-0.0747, -0.1748, -0.0317,  ...,  0.0084, -0.0947,  0.0425],
	行 27485: [1;36m(EngineCore_DP0 pid=51927)[0;0m         [ 0.0962, -0.1377,  0.0723,  ...,  0.0190, -0.1406, -0.1689]],
	行 27486: [1;36m(EngineCore_DP0 pid=51927)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([9, 7168])
	行 27487: [1;36m(EngineCore_DP0 pid=51927)[0;0m INFO 02-11 16:09:06 [deepseek_v2.py:1012] jcz deepseekv2 layer_idx:7 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0x7f59d8b00750>, afd_tokens_lens=[9], num_of_stages=1) hidden_states:torch.Size([9, 7168])
行 50599: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 0, hidden_states_0: tensor([[ 0.0001, -0.0025,  0.0025,  ..., -0.0045, -0.0007,  0.0035]],
	行 50600: [1;36m(EngineCore_DP0 pid=51927)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50601: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 1, hidden_states_0: tensor([[ 0.0019, -0.0053, -0.0028,  ..., -0.0035,  0.0023,  0.0017]],
	行 50602: [1;36m(EngineCore_DP0 pid=51927)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50603: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 2, hidden_states_0: tensor([[ 0.0050,  0.0002, -0.0032,  ..., -0.0017,  0.0110,  0.0065]],
	行 50604: [1;36m(EngineCore_DP0 pid=51927)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50605: [1;36m(EngineCore_DP0 pid=51927)[0;0m INFO 02-11 16:09:08 [deepseek_v2.py:1012] jcz deepseekv2 layer_idx:3 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0x7f59d8b00750>, afd_tokens_lens=[1], num_of_stages=1) hidden_states:torch.Size([1, 7168])
	行 50606: [1;36m(EngineCore_DP0 pid=51927)[0;0m INFO 02-11 16:09:08 [deepseek_v2.py:1014] jcz deepseekv2 layer_idx:3 start_loc:[0] start_idx:0 end_idx:1 stage_idx:0
	行 50607: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 3, hidden_states_2: tensor([[ 0.0238,  0.0371, -0.0089,  ..., -0.0041,  0.1113, -0.1582]],
	行 50608: [1;36m(EngineCore_DP0 pid=51927)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50609: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg send_attn_output layer_idx: 3, hidden_states: tensor([[ 0.0238,  0.0371, -0.0089,  ..., -0.0041,  0.1113, -0.1582]],
	行 50610: [1;36m(EngineCore_DP0 pid=51927)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 50611: [1;36m(EngineCore_DP0 pid=51927)[0;0m INFO 02-11 16:09:08 [deepseek_v2.py:1012] jcz deepseekv2 layer_idx:4 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0x7f59d8b00750>, afd_tokens_lens=[1], num_of_stages=1) hidden_states:torch.Size([1, 7168])
	行 50612: [1;36m(EngineCore_DP0 pid=51927)[0;0m INFO 02-11 16:09:08 [deepseek_v2.py:1014] jcz deepseekv2 layer_idx:4 start_loc:[0] start_idx:0 end_idx:1 stage_idx:0
	行 50615: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_1: tensor([[ 0.0062, -0.0053,  0.0104,  ...,  0.0060, -0.0011,  0.0114]],
	行 50616: [1;36m(EngineCore_DP0 pid=51927)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50671: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_2: tensor([[ 3.1982e-02,  3.9551e-02,  7.8125e-03,  ..., -8.0109e-05,
	行 50672: [1;36m(EngineCore_DP0 pid=51927)[0;0m           9.2773e-02, -1.4844e-01]], device='npu:0', dtype=torch.bfloat16)
	行 50709: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg send_attn_output layer_idx: 4, hidden_states: tensor([[ 3.1982e-02,  3.9551e-02,  7.8125e-03,  ..., -8.0109e-05,
	行 50710: [1;36m(EngineCore_DP0 pid=51927)[0;0m           9.2773e-02, -1.4844e-01]], device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 50719: [1;36m(EngineCore_DP0 pid=51927)[0;0m INFO 02-11 16:09:08 [deepseek_v2.py:1012] jcz deepseekv2 layer_idx:5 metadata:AFDMetadata(afd_tokens_start_loc=[0], afd_reqs_start_loc=[0], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0x7f59d8b00750>, afd_tokens_lens=[1], num_of_stages=1) hidden_states:torch.Size([1, 7168])
	行 50723: [1;36m(EngineCore_DP0 pid=51927)[0;0m INFO 02-11 16:09:08 [deepseek_v2.py:1014] jcz deepseekv2 layer_idx:5 start_loc:[0] start_idx:0 end_idx:1 stage_idx:0
	行 50747: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_1: tensor([[ 0.0108, -0.0006, -0.0022,  ..., -0.0256, -0.0110,  0.0014]],
	行 50748: [1;36m(EngineCore_DP0 pid=51927)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50805: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_2: tensor([[ 0.0618,  0.0289,  0.0102,  ..., -0.0090,  0.0649, -0.0781]],
	行 50806: [1;36m(EngineCore_DP0 pid=51927)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50859: [1;36m(EngineCore_DP0 pid=51927)[0;0m ttg send_attn_output layer_idx: 5, hidden_states: tensor([[ 0.0618,  0.0289,  0.0102,  ..., -0.0090,  0.0649, -0.0781]],

F侧DP0部分日志： 48126: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
	行 48864: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg recv_attn_output success: 3, hidden_states: tensor([[ 0.1030,  0.0918,  0.0840,  ..., -0.0009, -0.0073, -0.0236],
	行 48865: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-0.0057,  0.0649, -0.0405,  ..., -0.0053, -0.0339, -0.0703],
	行 48866: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-0.0029,  0.0664, -0.0422,  ..., -0.0055, -0.0261, -0.0732],
	行 48867: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 48868: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 48869: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 48870: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 48871: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([ 0,  0,  0, 60,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  1],
	行 48872: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0')
	行 48915: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 48976: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[ 0.1030,  0.0918,  0.0840,  ..., -0.0009, -0.0073, -0.0236],
	行 48977: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-0.0057,  0.0649, -0.0405,  ..., -0.0053, -0.0339, -0.0703],
	行 48978: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-0.0029,  0.0664, -0.0422,  ..., -0.0055, -0.0261, -0.0732],
	行 48979: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 48980: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 48981: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 48982: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 48983: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48993: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0159,  0.0104,  0.0251,  ...,  0.0593,  0.0444,  0.0767],
	行 48994: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0058, -0.0024,  0.0057,  ..., -0.0072, -0.0009,  0.0115],
	行 48995: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0058, -0.0023,  0.0074,  ..., -0.0075, -0.0010,  0.0114],
	行 48996: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 48997: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 48998: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 48999: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 49000: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49001: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 49002: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp branch C
	行 49013: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp  branch C pertoken_scale: tensor([0.0060, 0.0266, 0.0262,  ...,    nan,    nan,    nan], device='npu:0'), group_list: tensor([ 0,  0,  0, 60,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  1],
	行 49014: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0')
	行 49015: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-4.2915e-05,  2.4109e-03, -6.9885e-03,  ..., -4.7302e-03,
	行 49016: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m          -1.3855e-02,  8.9722e-03],
	行 49017: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-6.6376e-04, -3.6774e-03, -3.1128e-02,  ..., -3.3203e-02,
	行 49018: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m           3.3569e-03, -3.4912e-02],
	行 49019: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-5.8365e-04, -1.2131e-03, -3.0396e-02,  ..., -3.3936e-02,
	行 49020: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m           5.4932e-03, -3.2715e-02],
	行 49021: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 49022: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 49023: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m           0.0000e+00,  0.0000e+00],
	行 49024: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 49025: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m           0.0000e+00,  0.0000e+00],
	行 49026: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 49027: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m           0.0000e+00,  0.0000e+00]], device='npu:0', dtype=torch.bfloat16), hidden_states.dtype: torch.bfloat16
	行 49028: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ 0,  0,  0,  ...,  0,  0,  0],
	行 49029: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  2,  ...,  3, -1,  3],
	行 49030: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  2,  ...,  3, -1,  3],
	行 49031: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 49032: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 49033: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 49034: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 49035: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[ 0,  0,  0,  ...,  0,  0,  0],
	行 49036: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  2,  ...,  3, -1,  3],
	行 49037: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  2,  ...,  3, -1,  3],
	行 49038: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 49039: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 49040: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 49041: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 49042: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
	行 49043: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m camm2nconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
	行 49117: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg recv_attn_output success: 4, hidden_states: tensor([[ 0.0586,  0.0618,  0.0138,  ..., -0.0074,  0.0544, -0.1748],
	行 49118: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0018,  0.0176,  0.0332,  ..., -0.0059, -0.0520,  0.0298],
	行 49119: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0684,  0.0815,  0.0630,  ...,  0.0208,  0.0815,  0.1396],
	行 49120: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 49121: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 49122: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 49123: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 49124: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([ 0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  1,  0,  0, 90],
	行 49125: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0')
	行 49153: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 49296: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[ 0.0586,  0.0618,  0.0138,  ..., -0.0074,  0.0544, -0.1748],
	行 49297: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0018,  0.0176,  0.0332,  ..., -0.0059, -0.0520,  0.0298],
	行 49298: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0684,  0.0815,  0.0630,  ...,  0.0208,  0.0815,  0.1396],
	行 49299: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 49300: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 49301: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 49302: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 49303: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49430: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0071, -0.0032, -0.0020,  ..., -0.0070,  0.0003, -0.0015],
	行 49431: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-0.0028, -0.0012, -0.0007,  ..., -0.0010, -0.0011,  0.0023],
	行 49432: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-0.0214, -0.0027, -0.0069,  ..., -0.0029, -0.0194, -0.0096],
	行 49433: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 49434: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 49435: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 49436: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 49437: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49438: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 49449: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp branch C
	行 49524: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp  branch C pertoken_scale: tensor([0.0450, 0.0301, 0.0044,  ...,    nan,    nan,    nan], device='npu:0'), group_list: tensor([ 0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  1,  0,  0, 90],
	行 49525: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0')
	行 49639: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-0.0299,  0.0684, -0.0305,  ..., -0.0635, -0.0442,  0.1099],
	行 49640: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.1934,  0.0227,  0.0167,  ...,  0.1973, -0.0287,  0.0078],
	行 49641: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-0.0058, -0.0240, -0.0089,  ..., -0.0013,  0.0025,  0.0256],
	行 49642: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 49643: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 49644: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 49645: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 49646: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.dtype: torch.bfloat16
	行 49785: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[-1,  1,  0,  ...,  1, -1, -1],
	行 49786: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 7,  0,  0,  ...,  4,  0,  0],
	行 49787: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0, -1,  1,  ...,  0,  1,  1],
	行 49788: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 49789: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 49790: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 49791: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 49905: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[-1,  1,  0,  ...,  1, -1, -1],
	行 49906: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 7,  0,  0,  ...,  4,  0,  0],
	行 49907: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0, -1,  1,  ...,  0,  1,  1],
	行 49908: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 49909: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 49910: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 49911: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 49921: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m cam send_ffn_output success ,layer id is 4,ubatch_idx is 0
	行 49935: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m camm2nconnector recv_attn_output success ,layer id is 5, ubatch_idx is 0
	行 50072: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg recv_attn_output success: 5, hidden_states: tensor([[-0.0013,  0.1201, -0.0479,  ..., -0.0112, -0.0437, -0.0947],
	行 50073: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0021,  0.1230, -0.0500,  ..., -0.0118, -0.0376, -0.0986],
	行 50074: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.1040,  0.1357,  0.0986,  ..., -0.0014, -0.0046, -0.0184],
	行 50075: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 50076: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 50077: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 50078: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 50079: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([ 0,  0,  0,  0,  0, 60,  1,  0,  0,  0,  2,  0, 15,  0,  3,  1],
	行 50080: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0')
	行 50101: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 50218: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0013,  0.1201, -0.0479,  ..., -0.0112, -0.0437, -0.0947],
	行 50219: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0021,  0.1230, -0.0500,  ..., -0.0118, -0.0376, -0.0986],
	行 50220: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.1040,  0.1357,  0.0986,  ..., -0.0014, -0.0046, -0.0184],
	行 50221: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 50222: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 50223: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 50224: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 50225: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50421: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[ 0.0001, -0.0015, -0.0074,  ..., -0.0040,  0.0003, -0.0025],
	行 50422: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-0.0002, -0.0008, -0.0078,  ..., -0.0046,  0.0010, -0.0018],
	行 50423: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0182, -0.0029, -0.0591,  ..., -0.0310, -0.0232, -0.0486],
	行 50424: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 50425: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 50426: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 50427: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 50428: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50429: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 50446: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp branch C
	行 50513: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp  branch C pertoken_scale: tensor([0.0161, 0.0162, 0.0035,  ...,    nan,    nan,    nan], device='npu:0'), group_list: tensor([ 0,  0,  0,  0,  0, 60,  1,  0,  0,  0,  2,  0, 15,  0,  3,  1],
	行 50514: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0')
	行 50667: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-0.0220,  0.0635, -0.0571,  ...,  0.0134, -0.0007,  0.0173],
	行 50668: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-0.0258,  0.0737, -0.0596,  ...,  0.0102, -0.0017,  0.0181],
	行 50669: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0083, -0.0035, -0.1201,  ..., -0.0060,  0.0045, -0.0227],
	行 50670: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 50671: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 50672: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 50673: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 50674: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.dtype: torch.bfloat16
	行 50804: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ 0, 14,  0,  ...,  1,  0, -1],
	行 50805: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0, 18,  0,  ...,  1,  0, -1],
	行 50806: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0, -9,  ...,  0,  0,  2],
	行 50807: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 50808: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 50809: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 50810: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 50840: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[ 0, 14,  0,  ...,  1,  0, -1],
	行 50841: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0, 18,  0,  ...,  1,  0, -1],
	行 50842: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0, -9,  ...,  0,  0,  2],
	行 50843: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 50844: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 50845: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 50846: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 50847: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m cam send_ffn_output success ,layer id is 5,ubatch_idx is 0
	行 50850: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m camm2nconnector recv_attn_output success ,layer id is 6, ubatch_idx is 0
	行 51249: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg recv_attn_output success: 6, hidden_states: tensor([[-0.0347, -0.0437,  0.0461,  ...,  0.0036, -0.1094,  0.1270],
	行 51250: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-0.0688, -0.0732,  0.0933,  ...,  0.0028,  0.0771,  0.1147],
	行 51251: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.1689,  0.2363,  0.1572,  ..., -0.0020, -0.0094, -0.0212],
	行 51252: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 51253: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 51254: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 51255: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 51256: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([ 1,  0,  1,  0,  0, 30, 75,  0,  0,  0,  0,  1,  1,  0,  0,  0],
	行 51257: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0')
	行 51261: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 51466: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0347, -0.0437,  0.0461,  ...,  0.0036, -0.1094,  0.1270],
	行 51467: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-0.0688, -0.0732,  0.0933,  ...,  0.0028,  0.0771,  0.1147],
	行 51468: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.1689,  0.2363,  0.1572,  ..., -0.0020, -0.0094, -0.0212],
	行 51469: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 51470: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 51471: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 51472: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 51473: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 51645: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0021,  0.0015, -0.0012,  ...,  0.0014,  0.0009,  0.0011],
	行 51646: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-0.0018, -0.0020, -0.0011,  ..., -0.0027, -0.0008, -0.0017],
	行 51647: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0040,  0.0137,  0.0097,  ...,  0.0383,  0.0016, -0.0513],
	行 51648: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 51649: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 51650: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 51651: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 51652: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 51669: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 51670: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp branch C
	行 51712: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp  branch C pertoken_scale: tensor([0.0145, 0.0140, 0.0035,  ...,    nan,    nan,    nan], device='npu:0'), group_list: tensor([ 1,  0,  1,  0,  0, 30, 75,  0,  0,  0,  0,  1,  1,  0,  0,  0],
	行 51713: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0')
	行 51723: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[ 0.0030, -0.1328, -0.0287,  ..., -0.0630,  0.0522, -0.1050],
	行 51724: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-0.2422, -0.0143,  0.0219,  ...,  0.0273,  0.0476, -0.1504],
	行 51725: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0306,  0.1079,  0.1143,  ..., -0.2559, -0.0801,  0.2021],
	行 51726: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 51727: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 51728: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 51729: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 51730: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.dtype: torch.bfloat16
	行 51731: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[  0,   9,   1,  ...,   1,   2, -16],
	行 51732: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 13,   0,   1,  ...,   3,   1,   2],
	行 51733: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  3,   6, -16,  ...,  33,  13, -18],
	行 51734: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 51735: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 51736: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 51737: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 51738: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 51739: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[  0,   9,   1,  ...,   1,   2, -16],
	行 51740: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 13,   0,   1,  ...,   3,   1,   2],
	行 51741: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  3,   6, -16,  ...,  33,  13, -18],
	行 51742: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 51743: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 51744: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 51745: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 51746: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 51747: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m cam send_ffn_output success ,layer id is 6,ubatch_idx is 0
	行 51748: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m camm2nconnector recv_attn_output success ,layer id is 7, ubatch_idx is 0
	行 51884: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg recv_attn_output success: 7, hidden_states: tensor([[ 0.1904,  0.2324,  0.1455,  ..., -0.0031, -0.0095, -0.0253],
	行 51885: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.1904,  0.2324,  0.1455,  ..., -0.0031, -0.0095, -0.0253],
	行 51886: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.1904,  0.2324,  0.1455,  ..., -0.0031, -0.0095, -0.0253],
	行 51887: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 51888: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 51889: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 51890: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 51891: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([15,  1, 60,  0, 30,  0,  0,  0,  0,  0,  0,  0,  0,  0, 45,  0],
	行 51892: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0')
	行 51902: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 52122: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[ 0.1904,  0.2324,  0.1455,  ..., -0.0031, -0.0095, -0.0253],
	行 52123: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.1904,  0.2324,  0.1455,  ..., -0.0031, -0.0095, -0.0253],
	行 52124: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.1904,  0.2324,  0.1455,  ..., -0.0031, -0.0095, -0.0253],
	行 52125: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 52126: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 52127: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 52128: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 52129: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 52380: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0391,  0.0056, -0.0018,  ..., -0.0079,  0.0177,  0.0090],
	行 52381: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-0.0391,  0.0056, -0.0018,  ..., -0.0079,  0.0177,  0.0090],
	行 52382: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [-0.0391,  0.0056, -0.0018,  ..., -0.0079,  0.0177,  0.0090],
	行 52383: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 52384: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 52385: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 52386: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 52387: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 52388: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 52397: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp branch C
	行 52518: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp  branch C pertoken_scale: tensor([0.0033, 0.0033, 0.0033,  ...,    nan,    nan,    nan], device='npu:0'), group_list: tensor([15,  1, 60,  0, 30,  0,  0,  0,  0,  0,  0,  0,  0,  0, 45,  0],
	行 52519: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0')
	行 52570: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[ 0.0544,  0.0942, -0.0417,  ..., -0.0228,  0.0737,  0.1289],
	行 52571: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0544,  0.0942, -0.0417,  ..., -0.0228,  0.0737,  0.1289],
	行 52572: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0544,  0.0942, -0.0417,  ..., -0.0228,  0.0737,  0.1289],
	行 52573: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 52574: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 52575: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 52576: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 52577: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.dtype: torch.bfloat16
	行 52578: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[  5,   4,  -1,  ...,   4,   1, -19],
	行 52579: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  5,   4,  -1,  ...,   4,   1, -19],
	行 52580: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  5,   4,  -1,  ...,   4,   1, -19],
	行 52581: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 52582: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 52583: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 52584: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 52585: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 52595: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[  5,   4,  -1,  ...,   4,   1, -19],
	行 52596: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  5,   4,  -1,  ...,   4,   1, -19],
	行 52597: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  5,   4,  -1,  ...,   4,   1, -19],
	行 52598: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         ...,
	行 52599: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 52600: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 52601: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 52602: [1;36m(Worker_TP0_EP0 pid=130437)[0;0m        dtype=torch.int8),  hidden_states.dtype: torch.int8
