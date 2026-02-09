A侧处理请求时DP0的部分日志：
行 24467: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:24 [model_runner_v1.py:748] Running batch with cudagraph_mode: NONE, batch_descriptor: BatchDescriptor(num_tokens=9, num_reqs=None, uniform=False, has_lora=False), should_ubatch: False, num_tokens_across_dp: tensor([9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9, 9], dtype=torch.int32)
	行 24478: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:24 [model_runner_v1.py:777] afd_connector.rank in prepare input is 16, should_ubatch: False, ubatch_slices: None
	行 25118: [0;36m(EngineCore_DP0 pid=184957)[0;0m ubatch_slices is None
	行 25119: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:24 [model_runner_v1.py:1606] execute_model ubatch_slices is None
	行 25120: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 0, hidden_states_0: tensor([[-0.0007,  0.0105,  0.0045,  ..., -0.0085, -0.0107, -0.0034],
	行 25121: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 0.0004,  0.0047, -0.0006,  ..., -0.0020,  0.0026, -0.0055],
	行 25122: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 0.0009,  0.0089, -0.0049,  ...,  0.0055,  0.0080, -0.0081],
	行 25123: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 25124: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0003, -0.0009,  0.0038,  ..., -0.0007,  0.0095, -0.0005],
	行 25125: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0001,  0.0011,  0.0002,  ..., -0.0053,  0.0079,  0.0000],
	行 25126: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 0.0002, -0.0049,  0.0018,  ...,  0.0039, -0.0146, -0.0039]],
	行 25127: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 25128: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 1, hidden_states_0: tensor([[-3.1738e-03,  7.2021e-03,  4.9133e-03,  ..., -6.5918e-03,
	行 25129: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -3.5248e-03, -4.7302e-03],
	行 25130: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 7.5150e-04,  1.1215e-03,  7.8678e-05,  ..., -6.9809e-04,
	行 25131: [0;36m(EngineCore_DP0 pid=184957)[0;0m           3.7575e-04, -3.1738e-03],
	行 25132: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 8.3008e-03,  1.0986e-02, -8.0566e-03,  ...,  7.4158e-03,
	行 25133: [0;36m(EngineCore_DP0 pid=184957)[0;0m           4.1809e-03, -2.5269e-02],
	行 25134: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 25135: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-2.3346e-03, -8.9264e-04,  3.8910e-03,  ..., -3.3188e-04,
	行 25136: [0;36m(EngineCore_DP0 pid=184957)[0;0m           2.9144e-03,  2.2602e-04],
	行 25137: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-5.5313e-04,  3.5858e-04,  1.5068e-04,  ..., -1.2817e-03,
	行 25138: [0;36m(EngineCore_DP0 pid=184957)[0;0m           9.7656e-04,  6.1417e-04],
	行 25139: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 7.4387e-04, -4.0283e-03,  1.8692e-03,  ...,  3.4790e-03,
	行 25140: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -5.1270e-03, -6.7139e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25141: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 2, hidden_states_0: tensor([[-1.4191e-03,  1.5488e-03,  2.3041e-03,  ..., -6.1035e-04,
	行 25142: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -1.4343e-03, -9.6512e-04],
	行 25143: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 5.5695e-04,  2.6703e-04,  3.6240e-05,  ..., -8.1062e-05,
	行 25144: [0;36m(EngineCore_DP0 pid=184957)[0;0m           2.2697e-04, -8.5068e-04],
	行 25145: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 4.0283e-03,  2.3193e-03, -3.7689e-03,  ...,  7.0190e-04,
	行 25146: [0;36m(EngineCore_DP0 pid=184957)[0;0m           1.7090e-03, -5.4932e-03],
	行 25147: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 25148: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.2436e-03, -2.8610e-04,  1.9836e-03,  ..., -3.4094e-05,
	行 25149: [0;36m(EngineCore_DP0 pid=184957)[0;0m           1.3580e-03,  4.0054e-05],
	行 25150: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-3.1090e-04,  4.6015e-05,  3.5048e-05,  ..., -1.5545e-04,
	行 25151: [0;36m(EngineCore_DP0 pid=184957)[0;0m           5.3024e-04,  1.4496e-04],
	行 25152: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 4.4632e-04, -1.0452e-03,  8.8882e-04,  ...,  3.7766e-04,
	行 25153: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -2.3651e-03, -1.6174e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25154: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:24 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:3 start_loc:[0] stage_idx:0, hidden_states:torch.Size([9, 7168])
	行 25155: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 3, hidden_states_2: tensor([[-1.4572e-03,  1.7014e-03,  1.9989e-03,  ..., -4.3488e-04,
	行 25156: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -1.9989e-03, -1.7776e-03],
	行 25157: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 4.5776e-04,  2.7466e-04,  1.7405e-05,  ..., -7.9632e-05,
	行 25158: [0;36m(EngineCore_DP0 pid=184957)[0;0m           8.2397e-04, -1.8082e-03],
	行 25159: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 3.5400e-03,  2.5482e-03, -3.2806e-03,  ...,  4.5204e-04,
	行 25160: [0;36m(EngineCore_DP0 pid=184957)[0;0m           3.4332e-03, -1.1047e-02],
	行 25161: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 25162: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.3885e-03, -4.1580e-04,  1.7700e-03,  ..., -4.1723e-05,
	行 25163: [0;36m(EngineCore_DP0 pid=184957)[0;0m           2.8076e-03,  3.8147e-04],
	行 25164: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-4.9973e-04, -1.8954e-05,  4.0531e-05,  ..., -1.2589e-04,
	行 25165: [0;36m(EngineCore_DP0 pid=184957)[0;0m           1.3351e-03,  5.4169e-04],
	行 25166: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 2.4414e-04, -1.2894e-03,  7.6675e-04,  ...,  2.4319e-04,
	行 25167: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -3.7231e-03, -3.2043e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25168: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 3, hidden_states: tensor([[-1.4572e-03,  1.7014e-03,  1.9989e-03,  ..., -4.3488e-04,
	行 25169: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -1.9989e-03, -1.7776e-03],
	行 25170: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 4.5776e-04,  2.7466e-04,  1.7405e-05,  ..., -7.9632e-05,
	行 25171: [0;36m(EngineCore_DP0 pid=184957)[0;0m           8.2397e-04, -1.8082e-03],
	行 25172: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 3.5400e-03,  2.5482e-03, -3.2806e-03,  ...,  4.5204e-04,
	行 25173: [0;36m(EngineCore_DP0 pid=184957)[0;0m           3.4332e-03, -1.1047e-02],
	行 25174: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 25175: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.3885e-03, -4.1580e-04,  1.7700e-03,  ..., -4.1723e-05,
	行 25176: [0;36m(EngineCore_DP0 pid=184957)[0;0m           2.8076e-03,  3.8147e-04],
	行 25177: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-4.9973e-04, -1.8954e-05,  4.0531e-05,  ..., -1.2589e-04,
	行 25178: [0;36m(EngineCore_DP0 pid=184957)[0;0m           1.3351e-03,  5.4169e-04],
	行 25179: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 2.4414e-04, -1.2894e-03,  7.6675e-04,  ...,  2.4319e-04,
	行 25180: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -3.7231e-03, -3.2043e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25181: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:24 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:4 start_loc:[0] stage_idx:0, hidden_states:torch.Size([9, 7168])
	行 25278: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_1: tensor([[ 4.3392e-05,  1.4191e-03,  7.0953e-04,  ..., -2.7008e-03,
	行 25279: [0;36m(EngineCore_DP0 pid=184957)[0;0m           2.1744e-04,  2.1362e-04],
	行 25280: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-7.4387e-04,  1.4496e-03,  8.6212e-04,  ..., -2.6398e-03,
	行 25281: [0;36m(EngineCore_DP0 pid=184957)[0;0m           9.0027e-04, -1.8501e-04],
	行 25282: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-7.5150e-04,  1.4648e-03,  7.1716e-04,  ..., -2.2736e-03,
	行 25283: [0;36m(EngineCore_DP0 pid=184957)[0;0m           9.6512e-04, -3.8719e-04],
	行 25284: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 25285: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-7.5912e-04,  1.7014e-03,  6.4087e-04,  ..., -2.6855e-03,
	行 25286: [0;36m(EngineCore_DP0 pid=184957)[0;0m           7.6675e-04, -3.4142e-04],
	行 25287: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 2.2030e-04,  5.2261e-04,  7.3624e-04,  ..., -4.6349e-04,
	行 25288: [0;36m(EngineCore_DP0 pid=184957)[0;0m           6.0272e-04,  4.8065e-04],
	行 25289: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-8.1635e-04,  1.5106e-03,  7.2479e-04,  ..., -2.4719e-03,
	行 25290: [0;36m(EngineCore_DP0 pid=184957)[0;0m           9.3842e-04, -4.0627e-04]], device='npu:0', dtype=torch.bfloat16)
	行 25477: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_2: tensor([[-1.8463e-03,  2.4109e-03,  2.2736e-03,  ..., -7.4387e-04,
	行 25478: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -5.2643e-04, -1.3275e-03],
	行 25479: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-2.3556e-04,  7.1716e-04,  1.9455e-04,  ...,  7.1049e-05,
	行 25480: [0;36m(EngineCore_DP0 pid=184957)[0;0m           2.1362e-03, -1.1978e-03],
	行 25481: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 2.1820e-03,  3.4180e-03, -3.1433e-03,  ...,  1.4114e-03,
	行 25482: [0;36m(EngineCore_DP0 pid=184957)[0;0m           5.1270e-03, -9.7046e-03],
	行 25483: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 25484: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-2.0752e-03, -2.3365e-04,  2.0447e-03,  ...,  3.9673e-04,
	行 25485: [0;36m(EngineCore_DP0 pid=184957)[0;0m           4.7302e-03,  1.2894e-03],
	行 25486: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.1139e-03,  8.5831e-05,  2.8610e-04,  ...,  2.1648e-04,
	行 25487: [0;36m(EngineCore_DP0 pid=184957)[0;0m           3.1128e-03,  9.1171e-04],
	行 25488: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-5.7220e-04, -1.3199e-03,  1.0529e-03,  ...,  1.0757e-03,
	行 25489: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -1.3428e-03, -2.8839e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25583: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 4, hidden_states: tensor([[-1.8463e-03,  2.4109e-03,  2.2736e-03,  ..., -7.4387e-04,
	行 25584: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -5.2643e-04, -1.3275e-03],
	行 25585: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-2.3556e-04,  7.1716e-04,  1.9455e-04,  ...,  7.1049e-05,
	行 25586: [0;36m(EngineCore_DP0 pid=184957)[0;0m           2.1362e-03, -1.1978e-03],
	行 25587: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 2.1820e-03,  3.4180e-03, -3.1433e-03,  ...,  1.4114e-03,
	行 25588: [0;36m(EngineCore_DP0 pid=184957)[0;0m           5.1270e-03, -9.7046e-03],
	行 25589: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 25590: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-2.0752e-03, -2.3365e-04,  2.0447e-03,  ...,  3.9673e-04,
	行 25591: [0;36m(EngineCore_DP0 pid=184957)[0;0m           4.7302e-03,  1.2894e-03],
	行 25592: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.1139e-03,  8.5831e-05,  2.8610e-04,  ...,  2.1648e-04,
	行 25593: [0;36m(EngineCore_DP0 pid=184957)[0;0m           3.1128e-03,  9.1171e-04],
	行 25594: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-5.7220e-04, -1.3199e-03,  1.0529e-03,  ...,  1.0757e-03,
	行 25595: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -1.3428e-03, -2.8839e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25596: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:24 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:5 start_loc:[0] stage_idx:0, hidden_states:torch.Size([9, 7168])
	行 25709: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_1: tensor([[-6.1417e-04,  1.9989e-03,  2.5511e-05,  ...,  1.0872e-04,
	行 25710: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -7.3242e-04,  2.5749e-04],
	行 25711: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-7.7820e-04,  1.3275e-03,  4.1771e-04,  ...,  5.0354e-04,
	行 25712: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -6.2561e-04,  2.4986e-04],
	行 25713: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-2.8038e-04,  1.5335e-03,  5.8746e-04,  ...,  2.5749e-04,
	行 25714: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -8.9645e-04,  8.9169e-05],
	行 25715: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 25716: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.0376e-03,  1.2131e-03,  4.9591e-04,  ...,  5.5313e-04,
	行 25717: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -6.8665e-04,  1.8311e-04],
	行 25718: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.0376e-03,  1.4343e-03,  5.0354e-04,  ...,  8.0490e-04,
	行 25719: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -3.9291e-04,  3.5858e-04],
	行 25720: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-7.4387e-04,  1.4877e-03, -1.2779e-04,  ...,  6.3705e-04,
	行 25721: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -7.7438e-04,  4.1008e-05]], device='npu:0', dtype=torch.bfloat16)
	行 25903: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_2: tensor([[-2.4414e-03,  3.4180e-03,  2.8992e-03,  ..., -6.4468e-04,
	行 25904: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -3.1662e-04, -6.4850e-04],
	行 25905: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-3.5858e-04,  9.0408e-04,  3.7956e-04,  ...,  3.1471e-05,
	行 25906: [0;36m(EngineCore_DP0 pid=184957)[0;0m           2.3041e-03, -7.0953e-04],
	行 25907: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 2.6398e-03,  4.6692e-03, -3.9978e-03,  ...,  1.1826e-03,
	行 25908: [0;36m(EngineCore_DP0 pid=184957)[0;0m           5.2185e-03, -9.2773e-03],
	行 25909: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 25910: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-2.9144e-03, -5.9891e-04,  2.9449e-03,  ...,  3.3951e-04,
	行 25911: [0;36m(EngineCore_DP0 pid=184957)[0;0m           4.7607e-03,  1.9531e-03],
	行 25912: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.6251e-03, -7.6294e-05,  5.6076e-04,  ...,  1.7166e-04,
	行 25913: [0;36m(EngineCore_DP0 pid=184957)[0;0m           3.2196e-03,  1.5717e-03],
	行 25914: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-8.8882e-04, -1.9989e-03,  1.4877e-03,  ...,  8.8501e-04,
	行 25915: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -9.7656e-04, -2.3804e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25998: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 5, hidden_states: tensor([[-2.4414e-03,  3.4180e-03,  2.8992e-03,  ..., -6.4468e-04,
	行 25999: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -3.1662e-04, -6.4850e-04],
	行 26000: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-3.5858e-04,  9.0408e-04,  3.7956e-04,  ...,  3.1471e-05,
	行 26001: [0;36m(EngineCore_DP0 pid=184957)[0;0m           2.3041e-03, -7.0953e-04],
	行 26002: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 2.6398e-03,  4.6692e-03, -3.9978e-03,  ...,  1.1826e-03,
	行 26003: [0;36m(EngineCore_DP0 pid=184957)[0;0m           5.2185e-03, -9.2773e-03],
	行 26004: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 26005: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-2.9144e-03, -5.9891e-04,  2.9449e-03,  ...,  3.3951e-04,
	行 26006: [0;36m(EngineCore_DP0 pid=184957)[0;0m           4.7607e-03,  1.9531e-03],
	行 26007: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.6251e-03, -7.6294e-05,  5.6076e-04,  ...,  1.7166e-04,
	行 26008: [0;36m(EngineCore_DP0 pid=184957)[0;0m           3.2196e-03,  1.5717e-03],
	行 26009: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-8.8882e-04, -1.9989e-03,  1.4877e-03,  ...,  8.8501e-04,
	行 26010: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -9.7656e-04, -2.3804e-03]], device='npu:0', dtype=torch.bfloat16)
	行 26011: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:24 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:6 start_loc:[0] stage_idx:0, hidden_states:torch.Size([9, 7168])
	行 26116: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 6, hidden_states_1: tensor([[-7.5531e-04,  1.3065e-04, -1.8463e-03,  ...,  4.9210e-04,
	行 26117: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -6.9427e-04, -6.0272e-04],
	行 26118: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.1749e-03,  3.0708e-04, -2.0752e-03,  ...,  2.5177e-04,
	行 26119: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -9.7275e-04, -3.4142e-04],
	行 26120: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.2054e-03,  5.7220e-04, -2.4567e-03,  ..., -1.0967e-04,
	行 26121: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -4.3488e-04, -6.2180e-04],
	行 26122: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 26123: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.2360e-03,  5.6839e-04, -1.9989e-03,  ..., -1.9646e-04,
	行 26124: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -9.6130e-04, -1.7548e-04],
	行 26125: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.0223e-03,  2.8801e-04, -2.2583e-03,  ..., -4.9973e-04,
	行 26126: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -4.1580e-04, -1.2493e-04],
	行 26127: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-9.8419e-04,  1.3351e-04, -1.8616e-03,  ...,  6.1035e-05,
	行 26128: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -8.7357e-04, -2.3174e-04]], device='npu:0', dtype=torch.bfloat16)
	行 26308: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 6, hidden_states_2: tensor([[-3.0060e-03,  5.3101e-03,  4.6692e-03,  ..., -6.2943e-04,
	行 26309: [0;36m(EngineCore_DP0 pid=184957)[0;0m           2.5368e-04, -3.6621e-04],
	行 26310: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-2.2888e-04,  1.3199e-03,  1.1902e-03,  ...,  1.9646e-04,
	行 26311: [0;36m(EngineCore_DP0 pid=184957)[0;0m           5.0049e-03, -5.8746e-04],
	行 26312: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 3.7994e-03,  7.5989e-03, -5.1270e-03,  ...,  1.6937e-03,
	行 26313: [0;36m(EngineCore_DP0 pid=184957)[0;0m           1.0498e-02, -1.0254e-02],
	行 26314: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 26315: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-4.3335e-03, -9.9945e-04,  4.8828e-03,  ...,  5.6076e-04,
	行 26316: [0;36m(EngineCore_DP0 pid=184957)[0;0m           9.6436e-03,  2.5024e-03],
	行 26317: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-2.4261e-03, -3.6955e-05,  1.5259e-03,  ...,  3.1853e-04,
	行 26318: [0;36m(EngineCore_DP0 pid=184957)[0;0m           7.0190e-03,  1.9684e-03],
	行 26319: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.3657e-03, -2.8076e-03,  2.8839e-03,  ...,  1.2741e-03,
	行 26320: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -6.1417e-04, -2.9297e-03]], device='npu:0', dtype=torch.bfloat16)
	行 26413: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 6, hidden_states: tensor([[-3.0060e-03,  5.3101e-03,  4.6692e-03,  ..., -6.2943e-04,
	行 26414: [0;36m(EngineCore_DP0 pid=184957)[0;0m           2.5368e-04, -3.6621e-04],
	行 26415: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-2.2888e-04,  1.3199e-03,  1.1902e-03,  ...,  1.9646e-04,
	行 26416: [0;36m(EngineCore_DP0 pid=184957)[0;0m           5.0049e-03, -5.8746e-04],
	行 26417: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 3.7994e-03,  7.5989e-03, -5.1270e-03,  ...,  1.6937e-03,
	行 26418: [0;36m(EngineCore_DP0 pid=184957)[0;0m           1.0498e-02, -1.0254e-02],
	行 26419: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 26420: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-4.3335e-03, -9.9945e-04,  4.8828e-03,  ...,  5.6076e-04,
	行 26421: [0;36m(EngineCore_DP0 pid=184957)[0;0m           9.6436e-03,  2.5024e-03],
	行 26422: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-2.4261e-03, -3.6955e-05,  1.5259e-03,  ...,  3.1853e-04,
	行 26423: [0;36m(EngineCore_DP0 pid=184957)[0;0m           7.0190e-03,  1.9684e-03],
	行 26424: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.3657e-03, -2.8076e-03,  2.8839e-03,  ...,  1.2741e-03,
	行 26425: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -6.1417e-04, -2.9297e-03]], device='npu:0', dtype=torch.bfloat16)
	行 26426: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:24 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:7 start_loc:[0] stage_idx:0, hidden_states:torch.Size([9, 7168])
	行 26523: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 7, hidden_states_1: tensor([[ 1.8406e-04,  7.8201e-04,  2.7618e-03,  ...,  3.9062e-03,
	行 26524: [0;36m(EngineCore_DP0 pid=184957)[0;0m           1.2302e-04, -2.3041e-03],
	行 26525: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 5.0354e-04,  1.5869e-03,  2.6093e-03,  ...,  3.6621e-03,
	行 26526: [0;36m(EngineCore_DP0 pid=184957)[0;0m           1.1444e-03, -2.3346e-03],
	行 26527: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.7047e-05,  9.8419e-04,  1.5030e-03,  ...,  2.5635e-03,
	行 26528: [0;36m(EngineCore_DP0 pid=184957)[0;0m           5.6076e-04, -1.2589e-03],
	行 26529: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 26530: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 3.5763e-05,  2.1515e-03,  3.0365e-03,  ...,  2.8687e-03,
	行 26531: [0;36m(EngineCore_DP0 pid=184957)[0;0m           1.1139e-03, -3.0060e-03],
	行 26532: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 6.5231e-04,  1.3733e-03,  2.8839e-03,  ...,  3.5095e-03,
	行 26533: [0;36m(EngineCore_DP0 pid=184957)[0;0m           1.3580e-03, -2.4567e-03],
	行 26534: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 7.0572e-04,  9.0027e-04,  2.5635e-03,  ...,  3.7689e-03,
	行 26535: [0;36m(EngineCore_DP0 pid=184957)[0;0m           1.0681e-03, -2.0599e-03]], device='npu:0', dtype=torch.bfloat16)
	行 26730: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 7, hidden_states_2: tensor([[-0.0053,  0.0028,  0.0072,  ..., -0.0005,  0.0028,  0.0002],
	行 26731: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0016, -0.0007,  0.0029,  ...,  0.0007,  0.0075, -0.0001],
	行 26732: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 0.0027,  0.0062, -0.0038,  ...,  0.0032,  0.0137, -0.0106],
	行 26733: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 26734: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0074, -0.0028,  0.0066,  ...,  0.0013,  0.0125,  0.0026],
	行 26735: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0048, -0.0018,  0.0030,  ...,  0.0009,  0.0095,  0.0018],
	行 26736: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0037, -0.0049,  0.0045,  ...,  0.0024,  0.0015, -0.0038]],
	行 26737: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 26823: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 7, hidden_states: tensor([[-0.0053,  0.0028,  0.0072,  ..., -0.0005,  0.0028,  0.0002],
	行 26824: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0016, -0.0007,  0.0029,  ...,  0.0007,  0.0075, -0.0001],
	行 26825: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 0.0027,  0.0062, -0.0038,  ...,  0.0032,  0.0137, -0.0106],
	行 26826: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 26827: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0074, -0.0028,  0.0066,  ...,  0.0013,  0.0125,  0.0026],
	行 26828: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0048, -0.0018,  0.0030,  ...,  0.0009,  0.0095,  0.0018],
	行 26829: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0037, -0.0049,  0.0045,  ...,  0.0024,  0.0015, -0.0038]],
	行 26830: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 26831: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:25 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:8 start_loc:[0] stage_idx:0, hidden_states:torch.Size([9, 7168])
	行 26952: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 8, hidden_states_1: tensor([[ 6.0654e-04, -2.3346e-03,  2.4414e-03,  ..., -6.5804e-05,
	行 26953: [0;36m(EngineCore_DP0 pid=184957)[0;0m           7.1335e-04,  1.0223e-03],
	行 26954: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 5.7220e-04, -2.5482e-03,  2.3804e-03,  ...,  7.1228e-06,
	行 26955: [0;36m(EngineCore_DP0 pid=184957)[0;0m           2.9602e-03,  1.0757e-03],
	行 26956: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-1.0529e-03, -3.9673e-03,  1.8921e-03,  ...,  5.4598e-05,
	行 26957: [0;36m(EngineCore_DP0 pid=184957)[0;0m           9.8419e-04,  2.4605e-04],
	行 26958: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 26959: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 8.4400e-05, -1.7319e-03,  2.7466e-03,  ..., -1.1597e-03,
	行 26960: [0;36m(EngineCore_DP0 pid=184957)[0;0m           1.4648e-03,  9.1171e-04],
	行 26961: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 5.7602e-04, -1.7090e-03,  1.9989e-03,  ...,  3.7384e-04,
	行 26962: [0;36m(EngineCore_DP0 pid=184957)[0;0m           2.9907e-03,  6.5613e-04],
	行 26963: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 1.9264e-04, -1.4801e-03,  1.6022e-03,  ...,  5.3787e-04,
	行 26964: [0;36m(EngineCore_DP0 pid=184957)[0;0m           1.2054e-03,  2.1210e-03]], device='npu:0', dtype=torch.bfloat16)
	行 27143: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 8, hidden_states_2: tensor([[-0.0121,  0.0015,  0.0103,  ...,  0.0013,  0.0090,  0.0052],
	行 27144: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0070, -0.0013,  0.0049,  ...,  0.0024,  0.0132,  0.0039],
	行 27145: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0030,  0.0059, -0.0032,  ...,  0.0063,  0.0206, -0.0064],
	行 27146: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 27147: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0137, -0.0036,  0.0096,  ...,  0.0035,  0.0194,  0.0065],
	行 27148: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0104, -0.0024,  0.0052,  ...,  0.0029,  0.0157,  0.0053],
	行 27149: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0095, -0.0058,  0.0070,  ...,  0.0051,  0.0069,  0.0001]],
	行 27150: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 27228: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 8, hidden_states: tensor([[-0.0121,  0.0015,  0.0103,  ...,  0.0013,  0.0090,  0.0052],
	行 27229: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0070, -0.0013,  0.0049,  ...,  0.0024,  0.0132,  0.0039],
	行 27230: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0030,  0.0059, -0.0032,  ...,  0.0063,  0.0206, -0.0064],
	行 27231: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 27232: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0137, -0.0036,  0.0096,  ...,  0.0035,  0.0194,  0.0065],
	行 27233: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0104, -0.0024,  0.0052,  ...,  0.0029,  0.0157,  0.0053],
	行 27234: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0095, -0.0058,  0.0070,  ...,  0.0051,  0.0069,  0.0001]],
	行 27235: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 27236: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:25 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:9 start_loc:[0] stage_idx:0, hidden_states:torch.Size([9, 7168])
	行 27349: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 9, hidden_states_1: tensor([[ 6.6528e-03, -1.9989e-03, -1.5163e-04,  ..., -3.0670e-03,
	行 27350: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -3.9368e-03, -1.0223e-03],
	行 27351: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 4.5776e-03, -2.5482e-03, -4.2534e-04,  ..., -5.7602e-04,
	行 27352: [0;36m(EngineCore_DP0 pid=184957)[0;0m           2.4557e-05, -3.5553e-03],
	行 27353: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 7.9956e-03, -6.5613e-03, -7.7057e-04,  ..., -4.0283e-03,
	行 27354: [0;36m(EngineCore_DP0 pid=184957)[0;0m           2.1458e-04, -3.5706e-03],
	行 27355: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 27356: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 6.6833e-03,  7.1335e-04, -1.0395e-04,  ..., -3.2806e-03,
	行 27357: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -5.5542e-03, -6.1646e-03],
	行 27358: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 6.1035e-03, -2.3041e-03, -1.1826e-03,  ..., -1.0223e-03,
	行 27359: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -5.4550e-04, -4.7302e-03],
	行 27360: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 4.2114e-03, -7.1716e-04, -3.7231e-03,  ..., -3.6240e-04,
	行 27361: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -9.4604e-04, -1.7548e-03]], device='npu:0', dtype=torch.bfloat16)
	行 27551: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 9, hidden_states_2: tensor([[-0.0092, -0.0078, -0.0042,  ...,  0.0014,  0.0197,  0.0004],
	行 27552: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0034, -0.0103, -0.0092,  ...,  0.0028,  0.0247,  0.0003],
	行 27553: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 0.0048, -0.0017, -0.0216,  ...,  0.0090,  0.0364, -0.0112],
	行 27554: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 27555: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0088, -0.0137, -0.0031,  ...,  0.0044,  0.0342,  0.0023],
	行 27556: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0057, -0.0126, -0.0074,  ...,  0.0042,  0.0302,  0.0022],
	行 27557: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0034, -0.0176, -0.0067,  ...,  0.0075,  0.0220, -0.0057]],
	行 27558: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 27632: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 9, hidden_states: tensor([[-0.0092, -0.0078, -0.0042,  ...,  0.0014,  0.0197,  0.0004],
	行 27633: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0034, -0.0103, -0.0092,  ...,  0.0028,  0.0247,  0.0003],
	行 27634: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [ 0.0048, -0.0017, -0.0216,  ...,  0.0090,  0.0364, -0.0112],
	行 27635: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 27636: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0088, -0.0137, -0.0031,  ...,  0.0044,  0.0342,  0.0023],
	行 27637: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0057, -0.0126, -0.0074,  ...,  0.0042,  0.0302,  0.0022],
	行 27638: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0034, -0.0176, -0.0067,  ...,  0.0075,  0.0220, -0.0057]],
	行 27639: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 27641: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:25 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:10 start_loc:[0] stage_idx:0, hidden_states:torch.Size([9, 7168])
	行 27730: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 10, hidden_states_1: tensor([[-0.0096, -0.0084, -0.0058,  ...,  0.0045, -0.0023, -0.0016],
	行 27731: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0084, -0.0057, -0.0018,  ...,  0.0025, -0.0007, -0.0039],
	行 27732: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0103, -0.0078, -0.0014,  ...,  0.0003, -0.0030, -0.0042],
	行 27733: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 27734: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0091, -0.0082, -0.0013,  ...,  0.0024, -0.0020, -0.0036],
	行 27735: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0080, -0.0059, -0.0018,  ...,  0.0028,  0.0003, -0.0049],
	行 27736: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0090, -0.0041, -0.0013,  ...,  0.0043, -0.0002, -0.0028]],
	行 27737: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 27938: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 10, hidden_states_2: tensor([[-0.0112, -0.0084, -0.0033,  ...,  0.0053,  0.0175,  0.0076],
	行 27939: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0058, -0.0118, -0.0086,  ...,  0.0061,  0.0256,  0.0042],
	行 27940: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0003, -0.0043, -0.0211,  ...,  0.0135,  0.0396, -0.0070],
	行 27941: [0;36m(EngineCore_DP0 pid=184957)[0;0m         ...,
	行 27942: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0108, -0.0156, -0.0004,  ...,  0.0078,  0.0366,  0.0040],
	行 27943: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0080, -0.0147, -0.0054,  ...,  0.0075,  0.0337,  0.0042],
	行 27944: [0;36m(EngineCore_DP0 pid=184957)[0;0m         [-0.0057, -0.0184, -0.0050,  ...,  0.0119,  0.0240, -0.0031]],
	行 27945: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)

decode阶段：
行 48112: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:34 [model_runner_v1.py:748] Running batch with cudagraph_mode: NONE, batch_descriptor: BatchDescriptor(num_tokens=1, num_reqs=None, uniform=False, has_lora=False), should_ubatch: False, num_tokens_across_dp: tensor([1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1], dtype=torch.int32)
	行 48124: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:34 [model_runner_v1.py:777] afd_connector.rank in prepare input is 16, should_ubatch: False, ubatch_slices: None
	行 48272: [0;36m(EngineCore_DP0 pid=184957)[0;0m ubatch_slices is None
	行 48273: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:34 [model_runner_v1.py:1606] execute_model ubatch_slices is None
	行 48320: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 0, hidden_states_0: tensor([[ 2.2411e-05,  1.5411e-03, -2.0752e-03,  ..., -7.7209e-03,
	行 48321: [0;36m(EngineCore_DP0 pid=184957)[0;0m           7.3242e-03,  3.5477e-04]], device='npu:0', dtype=torch.bfloat16)
	行 48322: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 1, hidden_states_0: tensor([[-0.0003,  0.0011, -0.0018,  ..., -0.0056,  0.0022,  0.0020]],
	行 48323: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48324: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 2, hidden_states_0: tensor([[-0.0001,  0.0002, -0.0011,  ..., -0.0006,  0.0011,  0.0005]],
	行 48325: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48326: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:34 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:3 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48327: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 3, hidden_states_2: tensor([[-0.0003,  0.0002, -0.0010,  ..., -0.0005,  0.0023,  0.0013]],
	行 48328: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48329: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 3, hidden_states: tensor([[-0.0003,  0.0002, -0.0010,  ..., -0.0005,  0.0023,  0.0013]],
	行 48330: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48331: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:34 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:4 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48352: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_1: tensor([[ 0.0003,  0.0005,  0.0008,  ..., -0.0004,  0.0006,  0.0005]],
	行 48353: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48414: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_2: tensor([[-0.0010,  0.0004, -0.0007,  ..., -0.0005,  0.0041,  0.0016]],
	行 48415: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48437: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 4, hidden_states: tensor([[-0.0010,  0.0004, -0.0007,  ..., -0.0005,  0.0041,  0.0016]],
	行 48438: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48442: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:34 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:5 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48464: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_1: tensor([[-0.0008,  0.0016,  0.0003,  ...,  0.0006, -0.0006,  0.0005]],
	行 48465: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48527: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_2: tensor([[-0.0015,  0.0003, -0.0007,  ..., -0.0004,  0.0041,  0.0023]],
	行 48528: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48549: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 5, hidden_states: tensor([[-0.0015,  0.0003, -0.0007,  ..., -0.0004,  0.0041,  0.0023]],
	行 48550: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48554: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:34 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:6 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48574: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 6, hidden_states_1: tensor([[-9.6512e-04,  5.4550e-04, -1.9989e-03,  ..., -5.9843e-05,
	行 48575: [0;36m(EngineCore_DP0 pid=184957)[0;0m          -8.5068e-04, -3.2806e-04]], device='npu:0', dtype=torch.bfloat16)
	行 48638: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 6, hidden_states_2: tensor([[-0.0022,  0.0009, -0.0007,  ..., -0.0004,  0.0084,  0.0026]],
	行 48639: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48662: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 6, hidden_states: tensor([[-0.0022,  0.0009, -0.0007,  ..., -0.0004,  0.0084,  0.0026]],
	行 48663: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48667: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:34 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:7 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48682: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 7, hidden_states_1: tensor([[-0.0006,  0.0017,  0.0024,  ...,  0.0031,  0.0021, -0.0028]],
	行 48683: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48754: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 7, hidden_states_2: tensor([[-0.0049, -0.0008,  0.0009,  ..., -0.0003,  0.0110,  0.0022]],
	行 48755: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48776: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 7, hidden_states: tensor([[-0.0049, -0.0008,  0.0009,  ..., -0.0003,  0.0110,  0.0022]],
	行 48777: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48779: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:34 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:8 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48794: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 8, hidden_states_1: tensor([[-2.6321e-04, -2.3193e-03,  2.2430e-03,  ..., -3.6478e-05,
	行 48795: [0;36m(EngineCore_DP0 pid=184957)[0;0m           2.4261e-03,  1.4801e-03]], device='npu:0', dtype=torch.bfloat16)
	行 48860: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 8, hidden_states_2: tensor([[-0.0108, -0.0013,  0.0024,  ...,  0.0014,  0.0175,  0.0059]],
	行 48861: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48888: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 8, hidden_states: tensor([[-0.0108, -0.0013,  0.0024,  ...,  0.0014,  0.0175,  0.0059]],
	行 48889: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48891: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:34 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:9 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48906: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 9, hidden_states_1: tensor([[ 0.0070, -0.0010, -0.0004,  ..., -0.0025, -0.0020, -0.0050]],
	行 48907: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48969: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 9, hidden_states_2: tensor([[-0.0035, -0.0117, -0.0123,  ...,  0.0022,  0.0325,  0.0011]],
	行 48970: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48997: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 9, hidden_states: tensor([[-0.0035, -0.0117, -0.0123,  ...,  0.0022,  0.0325,  0.0011]],
	行 48998: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49002: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:35 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:10 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49010: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 10, hidden_states_1: tensor([[-0.0084, -0.0058, -0.0006,  ...,  0.0009, -0.0018, -0.0015]],
	行 49011: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49072: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 10, hidden_states_2: tensor([[-0.0066, -0.0128, -0.0107,  ...,  0.0051,  0.0356,  0.0043]],
	行 49073: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49098: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 10, hidden_states: tensor([[-0.0066, -0.0128, -0.0107,  ...,  0.0051,  0.0356,  0.0043]],
	行 49099: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49108: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:35 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:11 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49128: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 11, hidden_states_1: tensor([[-0.0049, -0.0011, -0.0031,  ...,  0.0038, -0.0058, -0.0005]],
	行 49129: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49194: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 11, hidden_states_2: tensor([[ 0.0032, -0.0195, -0.0195,  ...,  0.0142,  0.0469,  0.0013]],
	行 49195: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49221: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 11, hidden_states: tensor([[ 0.0032, -0.0195, -0.0195,  ...,  0.0142,  0.0469,  0.0013]],
	行 49222: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49226: [0;36m(EngineCore_DP0 pid=184957)[0;0m INFO 02-09 19:46:35 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:12 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49244: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 12, hidden_states_1: tensor([[-0.0093, -0.0081, -0.0007,  ...,  0.0025, -0.0061, -0.0023]],
	行 49245: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49305: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg m2n_forward layer.layer_idx: 12, hidden_states_2: tensor([[ 0.0012, -0.0187, -0.0195,  ...,  0.0189,  0.0552,  0.0088]],
	行 49306: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49333: [0;36m(EngineCore_DP0 pid=184957)[0;0m ttg send_attn_output layer_idx: 12, hidden_states: tensor([[ 0.0012, -0.0187, -0.0195,  ...,  0.0189,  0.0552,  0.0088]],
	行 49334: [0;36m(EngineCore_DP0 pid=184957)[0;0m        device='npu:0', dtype=torch.bfloat16)