A侧处理请求时DP0的部分日志：
batch_descriptor: BatchDescriptor(num_tokens=9, num_reqs=None, uniform=False, has_lora=False), should_ubatch: False, num_tokens_across_dp: tensor([9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9], dtype=torch.int32)
	行 24470: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:06 [model_runner_v1.py:777] afd_connector.rank in prepare input is 16, should_ubatch: False, ubatch_slices: None
	行 25116: [0;36m(EngineCore_DP0 pid=333572)[0;0m ubatch_slices is None
	行 25117: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:06 [model_runner_v1.py:1606] execute_model ubatch_slices is None
	行 25118: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 0, hidden_states_0: tensor([[-0.0007,  0.0105,  0.0045,  ..., -0.0085, -0.0107, -0.0034],
	行 25119: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 0.0004,  0.0047, -0.0006,  ..., -0.0020,  0.0026, -0.0055],
	行 25120: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 0.0009,  0.0089, -0.0049,  ...,  0.0055,  0.0080, -0.0081],
	行 25121: [0;36m(EngineCore_DP0 pid=333572)[0;0m         ...,
	行 25122: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-0.0003, -0.0009,  0.0038,  ..., -0.0007,  0.0095, -0.0005],
	行 25123: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-0.0001,  0.0011,  0.0002,  ..., -0.0053,  0.0079,  0.0000],
	行 25124: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 0.0002, -0.0049,  0.0018,  ...,  0.0039, -0.0146, -0.0039]],
	行 25125: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 25126: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 1, hidden_states_0: tensor([[-3.1738e-03,  7.2021e-03,  4.9133e-03,  ..., -6.5918e-03,
	行 25127: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -3.5248e-03, -4.7302e-03],
	行 25128: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 7.5150e-04,  1.1215e-03,  7.8678e-05,  ..., -6.9809e-04,
	行 25129: [0;36m(EngineCore_DP0 pid=333572)[0;0m           3.7575e-04, -3.1738e-03],
	行 25130: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 8.3008e-03,  1.0986e-02, -8.0566e-03,  ...,  7.4158e-03,
	行 25131: [0;36m(EngineCore_DP0 pid=333572)[0;0m           4.1809e-03, -2.5269e-02],
	行 25132: [0;36m(EngineCore_DP0 pid=333572)[0;0m         ...,
	行 25133: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-2.3346e-03, -8.9264e-04,  3.8910e-03,  ..., -3.3188e-04,
	行 25134: [0;36m(EngineCore_DP0 pid=333572)[0;0m           2.9144e-03,  2.2602e-04],
	行 25135: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-5.5313e-04,  3.5858e-04,  1.5068e-04,  ..., -1.2817e-03,
	行 25136: [0;36m(EngineCore_DP0 pid=333572)[0;0m           9.7656e-04,  6.1417e-04],
	行 25137: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 7.4387e-04, -4.0283e-03,  1.8692e-03,  ...,  3.4790e-03,
	行 25138: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -5.1270e-03, -6.7139e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25139: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 2, hidden_states_0: tensor([[-1.4191e-03,  1.5488e-03,  2.3041e-03,  ..., -6.1035e-04,
	行 25140: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -1.4343e-03, -9.6512e-04],
	行 25141: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 5.5695e-04,  2.6703e-04,  3.6240e-05,  ..., -8.1062e-05,
	行 25142: [0;36m(EngineCore_DP0 pid=333572)[0;0m           2.2697e-04, -8.5068e-04],
	行 25143: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 4.0283e-03,  2.3193e-03, -3.7689e-03,  ...,  7.0190e-04,
	行 25144: [0;36m(EngineCore_DP0 pid=333572)[0;0m           1.7090e-03, -5.4932e-03],
	行 25145: [0;36m(EngineCore_DP0 pid=333572)[0;0m         ...,
	行 25146: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-1.2436e-03, -2.8610e-04,  1.9836e-03,  ..., -3.4094e-05,
	行 25147: [0;36m(EngineCore_DP0 pid=333572)[0;0m           1.3580e-03,  4.0054e-05],
	行 25148: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-3.1090e-04,  4.6015e-05,  3.5048e-05,  ..., -1.5545e-04,
	行 25149: [0;36m(EngineCore_DP0 pid=333572)[0;0m           5.3024e-04,  1.4496e-04],
	行 25150: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 4.4632e-04, -1.0452e-03,  8.8882e-04,  ...,  3.7766e-04,
	行 25151: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -2.3651e-03, -1.6174e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25152: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:06 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:3 start_loc:[0] stage_idx:0, hidden_states:torch.Size([9, 7168])
	行 25153: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 3, hidden_states_2: tensor([[-1.4572e-03,  1.7014e-03,  1.9989e-03,  ..., -4.3488e-04,
	行 25154: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -1.9989e-03, -1.7776e-03],
	行 25155: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 4.5776e-04,  2.7466e-04,  1.7405e-05,  ..., -7.9632e-05,
	行 25156: [0;36m(EngineCore_DP0 pid=333572)[0;0m           8.2397e-04, -1.8082e-03],
	行 25157: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 3.5400e-03,  2.5482e-03, -3.2806e-03,  ...,  4.5204e-04,
	行 25158: [0;36m(EngineCore_DP0 pid=333572)[0;0m           3.4332e-03, -1.1047e-02],
	行 25159: [0;36m(EngineCore_DP0 pid=333572)[0;0m         ...,
	行 25160: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-1.3885e-03, -4.1580e-04,  1.7700e-03,  ..., -4.1723e-05,
	行 25161: [0;36m(EngineCore_DP0 pid=333572)[0;0m           2.8076e-03,  3.8147e-04],
	行 25162: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-4.9973e-04, -1.8954e-05,  4.0531e-05,  ..., -1.2589e-04,
	行 25163: [0;36m(EngineCore_DP0 pid=333572)[0;0m           1.3351e-03,  5.4169e-04],
	行 25164: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 2.4414e-04, -1.2894e-03,  7.6675e-04,  ...,  2.4319e-04,
	行 25165: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -3.7231e-03, -3.2043e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25166: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 3, hidden_states: tensor([[-1.4572e-03,  1.7014e-03,  1.9989e-03,  ..., -4.3488e-04,
	行 25167: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -1.9989e-03, -1.7776e-03],
	行 25168: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 4.5776e-04,  2.7466e-04,  1.7405e-05,  ..., -7.9632e-05,
	行 25169: [0;36m(EngineCore_DP0 pid=333572)[0;0m           8.2397e-04, -1.8082e-03],
	行 25170: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 3.5400e-03,  2.5482e-03, -3.2806e-03,  ...,  4.5204e-04,
	行 25171: [0;36m(EngineCore_DP0 pid=333572)[0;0m           3.4332e-03, -1.1047e-02],
	行 25172: [0;36m(EngineCore_DP0 pid=333572)[0;0m         ...,
	行 25173: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-1.3885e-03, -4.1580e-04,  1.7700e-03,  ..., -4.1723e-05,
	行 25174: [0;36m(EngineCore_DP0 pid=333572)[0;0m           2.8076e-03,  3.8147e-04],
	行 25175: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-4.9973e-04, -1.8954e-05,  4.0531e-05,  ..., -1.2589e-04,
	行 25176: [0;36m(EngineCore_DP0 pid=333572)[0;0m           1.3351e-03,  5.4169e-04],
	行 25177: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 2.4414e-04, -1.2894e-03,  7.6675e-04,  ...,  2.4319e-04,
	行 25178: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -3.7231e-03, -3.2043e-03]], device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([9, 7168])
	行 25179: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:06 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:4 start_loc:[0] stage_idx:0, hidden_states:torch.Size([9, 7168])
	行 25228: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_1: tensor([[ 4.3392e-05,  1.4191e-03,  7.0953e-04,  ..., -2.7008e-03,
	行 25229: [0;36m(EngineCore_DP0 pid=333572)[0;0m           2.1744e-04,  2.1362e-04],
	行 25230: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-7.4387e-04,  1.4496e-03,  8.6212e-04,  ..., -2.6398e-03,
	行 25231: [0;36m(EngineCore_DP0 pid=333572)[0;0m           9.0027e-04, -1.8501e-04],
	行 25232: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-7.5150e-04,  1.4648e-03,  7.1716e-04,  ..., -2.2736e-03,
	行 25233: [0;36m(EngineCore_DP0 pid=333572)[0;0m           9.6512e-04, -3.8719e-04],
	行 25234: [0;36m(EngineCore_DP0 pid=333572)[0;0m         ...,
	行 25235: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-7.5912e-04,  1.7014e-03,  6.4087e-04,  ..., -2.6855e-03,
	行 25236: [0;36m(EngineCore_DP0 pid=333572)[0;0m           7.6675e-04, -3.4142e-04],
	行 25237: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 2.2030e-04,  5.2261e-04,  7.3624e-04,  ..., -4.6349e-04,
	行 25238: [0;36m(EngineCore_DP0 pid=333572)[0;0m           6.0272e-04,  4.8065e-04],
	行 25239: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-8.1635e-04,  1.5106e-03,  7.2479e-04,  ..., -2.4719e-03,
	行 25240: [0;36m(EngineCore_DP0 pid=333572)[0;0m           9.3842e-04, -4.0627e-04]], device='npu:0', dtype=torch.bfloat16)
	行 25433: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_2: tensor([[-1.8463e-03,  2.4109e-03,  2.2736e-03,  ..., -7.4387e-04,
	行 25434: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -5.2643e-04, -1.3275e-03],
	行 25435: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-2.3556e-04,  7.1716e-04,  1.9455e-04,  ...,  7.1049e-05,
	行 25436: [0;36m(EngineCore_DP0 pid=333572)[0;0m           2.1362e-03, -1.1978e-03],
	行 25437: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 2.1820e-03,  3.4180e-03, -3.1433e-03,  ...,  1.4114e-03,
	行 25438: [0;36m(EngineCore_DP0 pid=333572)[0;0m           5.1270e-03, -9.7046e-03],
	行 25439: [0;36m(EngineCore_DP0 pid=333572)[0;0m         ...,
	行 25440: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-2.0752e-03, -2.3365e-04,  2.0447e-03,  ...,  3.9673e-04,
	行 25441: [0;36m(EngineCore_DP0 pid=333572)[0;0m           4.7302e-03,  1.2894e-03],
	行 25442: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-1.1139e-03,  8.5831e-05,  2.8610e-04,  ...,  2.1648e-04,
	行 25443: [0;36m(EngineCore_DP0 pid=333572)[0;0m           3.1128e-03,  9.1171e-04],
	行 25444: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-5.7220e-04, -1.3199e-03,  1.0529e-03,  ...,  1.0757e-03,
	行 25445: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -1.3428e-03, -2.8839e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25580: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 4, hidden_states: tensor([[-1.8463e-03,  2.4109e-03,  2.2736e-03,  ..., -7.4387e-04,
	行 25581: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -5.2643e-04, -1.3275e-03],
	行 25582: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-2.3556e-04,  7.1716e-04,  1.9455e-04,  ...,  7.1049e-05,
	行 25583: [0;36m(EngineCore_DP0 pid=333572)[0;0m           2.1362e-03, -1.1978e-03],
	行 25584: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 2.1820e-03,  3.4180e-03, -3.1433e-03,  ...,  1.4114e-03,
	行 25585: [0;36m(EngineCore_DP0 pid=333572)[0;0m           5.1270e-03, -9.7046e-03],
	行 25586: [0;36m(EngineCore_DP0 pid=333572)[0;0m         ...,
	行 25587: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-2.0752e-03, -2.3365e-04,  2.0447e-03,  ...,  3.9673e-04,
	行 25588: [0;36m(EngineCore_DP0 pid=333572)[0;0m           4.7302e-03,  1.2894e-03],
	行 25589: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-1.1139e-03,  8.5831e-05,  2.8610e-04,  ...,  2.1648e-04,
	行 25590: [0;36m(EngineCore_DP0 pid=333572)[0;0m           3.1128e-03,  9.1171e-04],
	行 25591: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-5.7220e-04, -1.3199e-03,  1.0529e-03,  ...,  1.0757e-03,
	行 25592: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -1.3428e-03, -2.8839e-03]], device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([9, 7168])
	行 25594: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:06 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:5 start_loc:[0] stage_idx:0, hidden_states:torch.Size([9, 7168])
	行 25651: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_1: tensor([[-6.1417e-04,  1.9989e-03,  2.5511e-05,  ...,  1.0872e-04,
	行 25652: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -7.3242e-04,  2.5749e-04],
	行 25653: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-7.7820e-04,  1.3275e-03,  4.1771e-04,  ...,  5.0354e-04,
	行 25654: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -6.2561e-04,  2.4986e-04],
	行 25655: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-2.8038e-04,  1.5335e-03,  5.8746e-04,  ...,  2.5749e-04,
	行 25656: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -8.9645e-04,  8.9169e-05],
	行 25657: [0;36m(EngineCore_DP0 pid=333572)[0;0m         ...,
	行 25658: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-1.0376e-03,  1.2131e-03,  4.9591e-04,  ...,  5.5313e-04,
	行 25659: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -6.8665e-04,  1.8311e-04],
	行 25660: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-1.0376e-03,  1.4343e-03,  5.0354e-04,  ...,  8.0490e-04,
	行 25661: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -3.9291e-04,  3.5858e-04],
	行 25662: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-7.4387e-04,  1.4877e-03, -1.2779e-04,  ...,  6.3705e-04,
	行 25663: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -7.7438e-04,  4.1008e-05]], device='npu:0', dtype=torch.bfloat16)
	行 25848: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_2: tensor([[-2.4414e-03,  3.4180e-03,  2.8992e-03,  ..., -6.4468e-04,
	行 25849: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -3.1662e-04, -6.4850e-04],
	行 25850: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-3.5858e-04,  9.0408e-04,  3.7956e-04,  ...,  3.1471e-05,
	行 25851: [0;36m(EngineCore_DP0 pid=333572)[0;0m           2.3041e-03, -7.0953e-04],
	行 25852: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 2.6398e-03,  4.6692e-03, -3.9978e-03,  ...,  1.1826e-03,
	行 25853: [0;36m(EngineCore_DP0 pid=333572)[0;0m           5.2185e-03, -9.2773e-03],
	行 25854: [0;36m(EngineCore_DP0 pid=333572)[0;0m         ...,
	行 25855: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-2.9144e-03, -5.9891e-04,  2.9449e-03,  ...,  3.3951e-04,
	行 25856: [0;36m(EngineCore_DP0 pid=333572)[0;0m           4.7607e-03,  1.9531e-03],
	行 25857: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-1.6251e-03, -7.6294e-05,  5.6076e-04,  ...,  1.7166e-04,
	行 25858: [0;36m(EngineCore_DP0 pid=333572)[0;0m           3.2196e-03,  1.5717e-03],
	行 25859: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-8.8882e-04, -1.9989e-03,  1.4877e-03,  ...,  8.8501e-04,
	行 25860: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -9.7656e-04, -2.3804e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25995: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 5, hidden_states: tensor([[-2.4414e-03,  3.4180e-03,  2.8992e-03,  ..., -6.4468e-04,
	行 25996: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -3.1662e-04, -6.4850e-04],
	行 25997: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-3.5858e-04,  9.0408e-04,  3.7956e-04,  ...,  3.1471e-05,
	行 25998: [0;36m(EngineCore_DP0 pid=333572)[0;0m           2.3041e-03, -7.0953e-04],
	行 25999: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 2.6398e-03,  4.6692e-03, -3.9978e-03,  ...,  1.1826e-03,
	行 26000: [0;36m(EngineCore_DP0 pid=333572)[0;0m           5.2185e-03, -9.2773e-03],
	行 26001: [0;36m(EngineCore_DP0 pid=333572)[0;0m         ...,
	行 26002: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-2.9144e-03, -5.9891e-04,  2.9449e-03,  ...,  3.3951e-04,
	行 26003: [0;36m(EngineCore_DP0 pid=333572)[0;0m           4.7607e-03,  1.9531e-03],
	行 26004: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-1.6251e-03, -7.6294e-05,  5.6076e-04,  ...,  1.7166e-04,
	行 26005: [0;36m(EngineCore_DP0 pid=333572)[0;0m           3.2196e-03,  1.5717e-03],
	行 26006: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-8.8882e-04, -1.9989e-03,  1.4877e-03,  ...,  8.8501e-04,
	行 26007: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -9.7656e-04, -2.3804e-03]], device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([9, 7168])
	行 26009: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:06 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:6 start_loc:[0] stage_idx:0, hidden_states:torch.Size([9, 7168])
	行 26074: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 6, hidden_states_1: tensor([[-7.5531e-04,  1.3065e-04, -1.8463e-03,  ...,  4.9210e-04,
	行 26075: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -6.9427e-04, -6.0272e-04],
	行 26076: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-1.1749e-03,  3.0708e-04, -2.0752e-03,  ...,  2.5177e-04,
	行 26077: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -9.7275e-04, -3.4142e-04],
	行 26078: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-1.2054e-03,  5.7220e-04, -2.4567e-03,  ..., -1.0967e-04,
	行 26079: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -4.3488e-04, -6.2180e-04],
	行 26080: [0;36m(EngineCore_DP0 pid=333572)[0;0m         ...,
	行 26081: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-1.2360e-03,  5.6839e-04, -1.9989e-03,  ..., -1.9646e-04,
	行 26082: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -9.6130e-04, -1.7548e-04],
	行 26083: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-1.0223e-03,  2.8801e-04, -2.2583e-03,  ..., -4.9973e-04,
	行 26084: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -4.1580e-04, -1.2493e-04],
	行 26085: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-9.8419e-04,  1.3351e-04, -1.8616e-03,  ...,  6.1035e-05,
	行 26086: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -8.7357e-04, -2.3174e-04]], device='npu:0', dtype=torch.bfloat16)
	行 26247: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 6, hidden_states_2: tensor([[-3.0060e-03,  5.3101e-03,  4.6692e-03,  ..., -6.2943e-04,
	行 26248: [0;36m(EngineCore_DP0 pid=333572)[0;0m           2.5368e-04, -3.6621e-04],
	行 26249: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-2.2888e-04,  1.3199e-03,  1.1902e-03,  ...,  1.9646e-04,
	行 26250: [0;36m(EngineCore_DP0 pid=333572)[0;0m           5.0049e-03, -5.8746e-04],
	行 26251: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 3.7994e-03,  7.5989e-03, -5.1270e-03,  ...,  1.6937e-03,
	行 26252: [0;36m(EngineCore_DP0 pid=333572)[0;0m           1.0498e-02, -1.0254e-02],
	行 26253: [0;36m(EngineCore_DP0 pid=333572)[0;0m         ...,
	行 26254: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-4.3335e-03, -9.9945e-04,  4.8828e-03,  ...,  5.6076e-04,
	行 26255: [0;36m(EngineCore_DP0 pid=333572)[0;0m           9.6436e-03,  2.5024e-03],
	行 26256: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-2.4261e-03, -3.6955e-05,  1.5259e-03,  ...,  3.1853e-04,
	行 26257: [0;36m(EngineCore_DP0 pid=333572)[0;0m           7.0190e-03,  1.9684e-03],
	行 26258: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-1.3657e-03, -2.8076e-03,  2.8839e-03,  ...,  1.2741e-03,
	行 26259: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -6.1417e-04, -2.9297e-03]], device='npu:0', dtype=torch.bfloat16)
	行 26391: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 6, hidden_states: tensor([[-3.0060e-03,  5.3101e-03,  4.6692e-03,  ..., -6.2943e-04,
	行 26392: [0;36m(EngineCore_DP0 pid=333572)[0;0m           2.5368e-04, -3.6621e-04],
	行 26393: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-2.2888e-04,  1.3199e-03,  1.1902e-03,  ...,  1.9646e-04,
	行 26394: [0;36m(EngineCore_DP0 pid=333572)[0;0m           5.0049e-03, -5.8746e-04],
	行 26395: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [ 3.7994e-03,  7.5989e-03, -5.1270e-03,  ...,  1.6937e-03,
	行 26396: [0;36m(EngineCore_DP0 pid=333572)[0;0m           1.0498e-02, -1.0254e-02],
	行 26397: [0;36m(EngineCore_DP0 pid=333572)[0;0m         ...,
	行 26398: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-4.3335e-03, -9.9945e-04,  4.8828e-03,  ...,  5.6076e-04,
	行 26399: [0;36m(EngineCore_DP0 pid=333572)[0;0m           9.6436e-03,  2.5024e-03],
	行 26400: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-2.4261e-03, -3.6955e-05,  1.5259e-03,  ...,  3.1853e-04,
	行 26401: [0;36m(EngineCore_DP0 pid=333572)[0;0m           7.0190e-03,  1.9684e-03],
	行 26402: [0;36m(EngineCore_DP0 pid=333572)[0;0m         [-1.3657e-03, -2.8076e-03,  2.8839e-03,  ...,  1.2741e-03,
	行 26403: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -6.1417e-04, -2.9297e-03]], device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([9, 7168])
行 48318: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 0, hidden_states_0: tensor([[ 2.2411e-05,  1.5411e-03, -2.0752e-03,  ..., -7.7209e-03,
	行 48319: [0;36m(EngineCore_DP0 pid=333572)[0;0m           7.3242e-03,  3.5477e-04]], device='npu:0', dtype=torch.bfloat16)
	行 48320: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 1, hidden_states_0: tensor([[-0.0003,  0.0011, -0.0018,  ..., -0.0056,  0.0022,  0.0020]],
	行 48321: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48322: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 2, hidden_states_0: tensor([[-0.0001,  0.0002, -0.0011,  ..., -0.0006,  0.0011,  0.0005]],
	行 48323: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48324: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:16 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:3 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48325: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 3, hidden_states_2: tensor([[-0.0003,  0.0002, -0.0010,  ..., -0.0005,  0.0023,  0.0013]],
	行 48326: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48327: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 3, hidden_states: tensor([[-0.0003,  0.0002, -0.0010,  ..., -0.0005,  0.0023,  0.0013]],
	行 48328: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48329: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:16 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:4 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48334: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_1: tensor([[ 0.0003,  0.0005,  0.0008,  ..., -0.0004,  0.0006,  0.0005]],
	行 48335: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48400: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_2: tensor([[-0.0010,  0.0004, -0.0007,  ..., -0.0005,  0.0041,  0.0016]],
	行 48401: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48433: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 4, hidden_states: tensor([[-0.0010,  0.0004, -0.0007,  ..., -0.0005,  0.0041,  0.0016]],
	行 48434: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48440: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:16 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:5 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48458: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_1: tensor([[-0.0008,  0.0016,  0.0003,  ...,  0.0006, -0.0006,  0.0005]],
	行 48459: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48512: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_2: tensor([[-0.0015,  0.0003, -0.0007,  ..., -0.0004,  0.0041,  0.0023]],
	行 48513: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48546: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 5, hidden_states: tensor([[-0.0015,  0.0003, -0.0007,  ..., -0.0004,  0.0041,  0.0023]],
	行 48547: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48552: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:17 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:6 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48572: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 6, hidden_states_1: tensor([[-9.6512e-04,  5.4550e-04, -1.9989e-03,  ..., -5.9843e-05,
	行 48573: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -8.5068e-04, -3.2806e-04]], device='npu:0', dtype=torch.bfloat16)
	行 48639: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 6, hidden_states_2: tensor([[-0.0022,  0.0009, -0.0007,  ..., -0.0004,  0.0084,  0.0026]],
	行 48640: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48658: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 6, hidden_states: tensor([[-0.0022,  0.0009, -0.0007,  ..., -0.0004,  0.0084,  0.0026]],
	行 48659: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48662: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:17 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:7 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48689: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 7, hidden_states_1: tensor([[-0.0006,  0.0017,  0.0024,  ...,  0.0031,  0.0021, -0.0028]],
	行 48690: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48752: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 7, hidden_states_2: tensor([[-0.0049, -0.0008,  0.0009,  ..., -0.0003,  0.0110,  0.0022]],
	行 48753: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48774: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 7, hidden_states: tensor([[-0.0049, -0.0008,  0.0009,  ..., -0.0003,  0.0110,  0.0022]],
	行 48775: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48778: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:17 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:8 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48799: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 8, hidden_states_1: tensor([[-2.6321e-04, -2.3193e-03,  2.2430e-03,  ..., -3.6478e-05,
	行 48800: [0;36m(EngineCore_DP0 pid=333572)[0;0m           2.4261e-03,  1.4801e-03]], device='npu:0', dtype=torch.bfloat16)
	行 48855: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 8, hidden_states_2: tensor([[-0.0108, -0.0013,  0.0024,  ...,  0.0014,  0.0175,  0.0059]],
	行 48856: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48886: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 8, hidden_states: tensor([[-0.0108, -0.0013,  0.0024,  ...,  0.0014,  0.0175,  0.0059]],
	行 48887: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48888: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:17 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:9 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48911: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 9, hidden_states_1: tensor([[ 0.0070, -0.0010, -0.0004,  ..., -0.0025, -0.0020, -0.0050]],
	行 48912: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48974: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 9, hidden_states_2: tensor([[-0.0035, -0.0117, -0.0123,  ...,  0.0022,  0.0325,  0.0011]],
	行 48975: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48998: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 9, hidden_states: tensor([[-0.0035, -0.0117, -0.0123,  ...,  0.0022,  0.0325,  0.0011]],
	行 48999: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49002: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:17 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:10 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49009: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 10, hidden_states_1: tensor([[-0.0084, -0.0058, -0.0006,  ...,  0.0009, -0.0018, -0.0015]],
	行 49010: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49071: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 10, hidden_states_2: tensor([[-0.0066, -0.0128, -0.0107,  ...,  0.0051,  0.0356,  0.0043]],
	行 49072: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49108: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 10, hidden_states: tensor([[-0.0066, -0.0128, -0.0107,  ...,  0.0051,  0.0356,  0.0043]],
	行 49109: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49114: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:17 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:11 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49133: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 11, hidden_states_1: tensor([[-0.0049, -0.0011, -0.0031,  ...,  0.0038, -0.0058, -0.0005]],
	行 49134: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49191: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 11, hidden_states_2: tensor([[ 0.0032, -0.0195, -0.0195,  ...,  0.0142,  0.0469,  0.0013]],
	行 49192: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49221: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 11, hidden_states: tensor([[ 0.0032, -0.0195, -0.0195,  ...,  0.0142,  0.0469,  0.0013]],
	行 49222: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49224: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:18 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:12 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49227: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 12, hidden_states_1: tensor([[-0.0093, -0.0081, -0.0007,  ...,  0.0025, -0.0061, -0.0023]],
	行 49228: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49295: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 12, hidden_states_2: tensor([[ 0.0012, -0.0187, -0.0195,  ...,  0.0189,  0.0552,  0.0088]],
	行 49296: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49328: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 12, hidden_states: tensor([[ 0.0012, -0.0187, -0.0195,  ...,  0.0189,  0.0552,  0.0088]],
	行 49329: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49335: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:18 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:13 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49355: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 13, hidden_states_1: tensor([[0.0032, 0.0039, 0.0040,  ..., 0.0036, 0.0034, 0.0052]],
	行 49356: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49403: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 13, hidden_states_2: tensor([[ 0.0070, -0.0222, -0.0228,  ...,  0.0203,  0.0540,  0.0110]],
	行 49404: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49437: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 13, hidden_states: tensor([[ 0.0070, -0.0222, -0.0228,  ...,  0.0203,  0.0540,  0.0110]],
	行 49438: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49445: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:18 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:14 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49465: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 14, hidden_states_1: tensor([[-0.0089,  0.0044, -0.0029,  ...,  0.0025, -0.0049,  0.0006]],
	行 49466: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49525: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 14, hidden_states_2: tensor([[ 0.0109, -0.0245, -0.0200,  ...,  0.0190,  0.0574,  0.0189]],
	行 49526: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49554: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 14, hidden_states: tensor([[ 0.0109, -0.0245, -0.0200,  ...,  0.0190,  0.0574,  0.0189]],
	行 49555: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49559: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:18 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:15 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49581: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 15, hidden_states_1: tensor([[ 0.0027,  0.0005, -0.0040,  ...,  0.0019, -0.0040,  0.0046]],
	行 49582: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49642: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 15, hidden_states_2: tensor([[ 0.0197, -0.0337, -0.0287,  ...,  0.0327,  0.0447,  0.0190]],
	行 49643: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49669: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 15, hidden_states: tensor([[ 0.0197, -0.0337, -0.0287,  ...,  0.0327,  0.0447,  0.0190]],
	行 49670: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49674: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:18 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:16 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49699: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 16, hidden_states_1: tensor([[-0.0010, -0.0044, -0.0020,  ..., -0.0015, -0.0038, -0.0033]],
	行 49700: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49764: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 16, hidden_states_2: tensor([[ 0.0154, -0.0574, -0.0444,  ...,  0.0437,  0.0574,  0.0151]],
	行 49765: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49784: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 16, hidden_states: tensor([[ 0.0154, -0.0574, -0.0444,  ...,  0.0437,  0.0574,  0.0151]],
	行 49785: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49786: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:18 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:17 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49801: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 17, hidden_states_1: tensor([[-0.0006,  0.0032, -0.0038,  ..., -0.0039,  0.0032, -0.0027]],
	行 49802: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49855: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 17, hidden_states_2: tensor([[ 0.0077, -0.0693, -0.0962,  ...,  0.0410,  0.0698,  0.0031]],
	行 49856: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49888: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 17, hidden_states: tensor([[ 0.0077, -0.0693, -0.0962,  ...,  0.0410,  0.0698,  0.0031]],
	行 49889: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49896: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:19 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:18 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49917: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 18, hidden_states_1: tensor([[-0.0070,  0.0036, -0.0027,  ..., -0.0086, -0.0101, -0.0031]],
	行 49918: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49973: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 18, hidden_states_2: tensor([[ 0.0234, -0.0776, -0.1328,  ...,  0.0522,  0.0447,  0.0154]],
	行 49974: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50000: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 18, hidden_states: tensor([[ 0.0234, -0.0776, -0.1328,  ...,  0.0522,  0.0447,  0.0154]],
	行 50001: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 50008: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:19 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:19 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 50031: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 19, hidden_states_1: tensor([[-6.2256e-03, -7.1411e-03,  1.1047e-02,  ..., -8.4305e-04,
	行 50032: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -1.1215e-03,  7.7724e-05]], device='npu:0', dtype=torch.bfloat16)
	行 50085: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 19, hidden_states_2: tensor([[ 0.0041, -0.0889, -0.1709,  ...,  0.0742,  0.0184,  0.0205]],
	行 50086: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50116: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 19, hidden_states: tensor([[ 0.0041, -0.0889, -0.1709,  ...,  0.0742,  0.0184,  0.0205]],
	行 50117: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 50122: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:19 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:20 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 50145: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 20, hidden_states_1: tensor([[ 0.0018,  0.0022,  0.0010,  ..., -0.0124, -0.0088, -0.0056]],
	行 50146: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50197: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 20, hidden_states_2: tensor([[ 0.0052, -0.1299, -0.2139,  ...,  0.0674,  0.0486, -0.0181]],
	行 50198: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50226: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 20, hidden_states: tensor([[ 0.0052, -0.1299, -0.2139,  ...,  0.0674,  0.0486, -0.0181]],
	行 50227: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 50232: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:19 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:21 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 50255: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 21, hidden_states_1: tensor([[ 2.8534e-03,  3.8300e-03,  1.6235e-02,  ...,  8.2970e-05,
	行 50256: [0;36m(EngineCore_DP0 pid=333572)[0;0m          -1.2085e-02,  2.7618e-03]], device='npu:0', dtype=torch.bfloat16)
	行 50313: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 21, hidden_states_2: tensor([[-0.0317, -0.1484, -0.1650,  ...,  0.0918,  0.0204, -0.0505]],
	行 50314: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50340: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 21, hidden_states: tensor([[-0.0317, -0.1484, -0.1650,  ...,  0.0918,  0.0204, -0.0505]],
	行 50341: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 50346: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:19 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:22 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 50367: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 22, hidden_states_1: tensor([[ 0.0154,  0.0236,  0.0398,  ..., -0.0093,  0.0127,  0.0118]],
	行 50368: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50425: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 22, hidden_states_2: tensor([[-0.0334, -0.1592, -0.1846,  ...,  0.0679,  0.0068, -0.0732]],
	行 50426: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50452: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 22, hidden_states: tensor([[-0.0334, -0.1592, -0.1846,  ...,  0.0679,  0.0068, -0.0732]],
	行 50453: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 50458: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:19 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:23 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 50481: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 23, hidden_states_1: tensor([[ 0.0095, -0.0034,  0.0248,  ..., -0.0217,  0.0165, -0.0104]],
	行 50482: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50537: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 23, hidden_states_2: tensor([[-0.0027, -0.1309, -0.2041,  ...,  0.0571, -0.0156, -0.1367]],
	行 50538: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50564: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 23, hidden_states: tensor([[-0.0027, -0.1309, -0.2041,  ...,  0.0571, -0.0156, -0.1367]],
	行 50565: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 50570: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:20 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:24 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 50587: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 24, hidden_states_1: tensor([[-0.0020,  0.0166,  0.0259,  ..., -0.0378, -0.0055,  0.0092]],
	行 50588: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50647: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 24, hidden_states_2: tensor([[ 0.0247, -0.1348, -0.2305,  ...,  0.0474,  0.0017, -0.1396]],
	行 50648: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50674: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 24, hidden_states: tensor([[ 0.0247, -0.1348, -0.2305,  ...,  0.0474,  0.0017, -0.1396]],
	行 50675: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 50681: [0;36m(EngineCore_DP0 pid=333572)[0;0m INFO 02-11 17:08:20 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:25 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 50703: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 25, hidden_states_1: tensor([[ 0.0031, -0.0161,  0.0184,  ..., -0.0002,  0.0356, -0.0120]],
	行 50704: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50759: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg m2n_forward layer.layer_idx: 25, hidden_states_2: tensor([[ 0.0352, -0.1357, -0.2451,  ...,  0.0161,  0.0276, -0.1592]],
	行 50760: [0;36m(EngineCore_DP0 pid=333572)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 50788: [0;36m(EngineCore_DP0 pid=333572)[0;0m ttg send_attn_output layer_idx: 25, hidden_states: tensor([[ 0.0352, -0.1357, -0.2451,  ...,  0.0161,  0.0276, -0.1592]],
