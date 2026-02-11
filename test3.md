A侧处理请求时DP0的部分日志：
行 25118: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 0, hidden_states_0: tensor([[-0.0007,  0.0105,  0.0045,  ..., -0.0085, -0.0107, -0.0034],
	行 25119: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 0.0004,  0.0047, -0.0006,  ..., -0.0020,  0.0026, -0.0055],
	行 25120: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 0.0009,  0.0089, -0.0049,  ...,  0.0055,  0.0080, -0.0081],
	行 25121: [0;36m(EngineCore_DP0 pid=318979)[0;0m         ...,
	行 25122: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-0.0003, -0.0009,  0.0038,  ..., -0.0007,  0.0095, -0.0005],
	行 25123: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-0.0001,  0.0011,  0.0002,  ..., -0.0053,  0.0079,  0.0000],
	行 25124: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 0.0002, -0.0049,  0.0018,  ...,  0.0039, -0.0146, -0.0039]],
	行 25125: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 25126: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 1, hidden_states_0: tensor([[-3.1738e-03,  7.2021e-03,  4.9133e-03,  ..., -6.5918e-03,
	行 25127: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -3.5248e-03, -4.7302e-03],
	行 25128: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 7.5150e-04,  1.1215e-03,  7.8678e-05,  ..., -6.9809e-04,
	行 25129: [0;36m(EngineCore_DP0 pid=318979)[0;0m           3.7575e-04, -3.1738e-03],
	行 25130: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 8.3008e-03,  1.0986e-02, -8.0566e-03,  ...,  7.4158e-03,
	行 25131: [0;36m(EngineCore_DP0 pid=318979)[0;0m           4.1809e-03, -2.5269e-02],
	行 25132: [0;36m(EngineCore_DP0 pid=318979)[0;0m         ...,
	行 25133: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-2.3346e-03, -8.9264e-04,  3.8910e-03,  ..., -3.3188e-04,
	行 25134: [0;36m(EngineCore_DP0 pid=318979)[0;0m           2.9144e-03,  2.2602e-04],
	行 25135: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-5.5313e-04,  3.5858e-04,  1.5068e-04,  ..., -1.2817e-03,
	行 25136: [0;36m(EngineCore_DP0 pid=318979)[0;0m           9.7656e-04,  6.1417e-04],
	行 25137: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 7.4387e-04, -4.0283e-03,  1.8692e-03,  ...,  3.4790e-03,
	行 25138: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -5.1270e-03, -6.7139e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25139: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 2, hidden_states_0: tensor([[-1.4191e-03,  1.5488e-03,  2.3041e-03,  ..., -6.1035e-04,
	行 25140: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -1.4343e-03, -9.6512e-04],
	行 25141: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 5.5695e-04,  2.6703e-04,  3.6240e-05,  ..., -8.1062e-05,
	行 25142: [0;36m(EngineCore_DP0 pid=318979)[0;0m           2.2697e-04, -8.5068e-04],
	行 25143: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 4.0283e-03,  2.3193e-03, -3.7689e-03,  ...,  7.0190e-04,
	行 25144: [0;36m(EngineCore_DP0 pid=318979)[0;0m           1.7090e-03, -5.4932e-03],
	行 25145: [0;36m(EngineCore_DP0 pid=318979)[0;0m         ...,
	行 25146: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-1.2436e-03, -2.8610e-04,  1.9836e-03,  ..., -3.4094e-05,
	行 25147: [0;36m(EngineCore_DP0 pid=318979)[0;0m           1.3580e-03,  4.0054e-05],
	行 25148: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-3.1090e-04,  4.6015e-05,  3.5048e-05,  ..., -1.5545e-04,
	行 25149: [0;36m(EngineCore_DP0 pid=318979)[0;0m           5.3024e-04,  1.4496e-04],
	行 25150: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 4.4632e-04, -1.0452e-03,  8.8882e-04,  ...,  3.7766e-04,
	行 25151: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -2.3651e-03, -1.6174e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25152: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:46:54 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:3 start_loc:[0] stage_idx:0, hidden_states:torch.Size([9, 7168])
	行 25153: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 3, hidden_states_2: tensor([[-1.4572e-03,  1.7014e-03,  1.9989e-03,  ..., -4.3488e-04,
	行 25154: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -1.9989e-03, -1.7776e-03],
	行 25155: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 4.5776e-04,  2.7466e-04,  1.7405e-05,  ..., -7.9632e-05,
	行 25156: [0;36m(EngineCore_DP0 pid=318979)[0;0m           8.2397e-04, -1.8082e-03],
	行 25157: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 3.5400e-03,  2.5482e-03, -3.2806e-03,  ...,  4.5204e-04,
	行 25158: [0;36m(EngineCore_DP0 pid=318979)[0;0m           3.4332e-03, -1.1047e-02],
	行 25159: [0;36m(EngineCore_DP0 pid=318979)[0;0m         ...,
	行 25160: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-1.3885e-03, -4.1580e-04,  1.7700e-03,  ..., -4.1723e-05,
	行 25161: [0;36m(EngineCore_DP0 pid=318979)[0;0m           2.8076e-03,  3.8147e-04],
	行 25162: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-4.9973e-04, -1.8954e-05,  4.0531e-05,  ..., -1.2589e-04,
	行 25163: [0;36m(EngineCore_DP0 pid=318979)[0;0m           1.3351e-03,  5.4169e-04],
	行 25164: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 2.4414e-04, -1.2894e-03,  7.6675e-04,  ...,  2.4319e-04,
	行 25165: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -3.7231e-03, -3.2043e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25166: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg send_attn_output layer_idx: 3, hidden_states: tensor([[-1.4572e-03,  1.7014e-03,  1.9989e-03,  ..., -4.3488e-04,
	行 25167: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -1.9989e-03, -1.7776e-03],
	行 25168: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 4.5776e-04,  2.7466e-04,  1.7405e-05,  ..., -7.9632e-05,
	行 25169: [0;36m(EngineCore_DP0 pid=318979)[0;0m           8.2397e-04, -1.8082e-03],
	行 25170: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 3.5400e-03,  2.5482e-03, -3.2806e-03,  ...,  4.5204e-04,
	行 25171: [0;36m(EngineCore_DP0 pid=318979)[0;0m           3.4332e-03, -1.1047e-02],
	行 25172: [0;36m(EngineCore_DP0 pid=318979)[0;0m         ...,
	行 25173: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-1.3885e-03, -4.1580e-04,  1.7700e-03,  ..., -4.1723e-05,
	行 25174: [0;36m(EngineCore_DP0 pid=318979)[0;0m           2.8076e-03,  3.8147e-04],
	行 25175: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-4.9973e-04, -1.8954e-05,  4.0531e-05,  ..., -1.2589e-04,
	行 25176: [0;36m(EngineCore_DP0 pid=318979)[0;0m           1.3351e-03,  5.4169e-04],
	行 25177: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 2.4414e-04, -1.2894e-03,  7.6675e-04,  ...,  2.4319e-04,
	行 25178: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -3.7231e-03, -3.2043e-03]], device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([9, 7168])
	行 25179: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:46:54 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:4 start_loc:[0] stage_idx:0, hidden_states:torch.Size([9, 7168])
	行 25276: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_1: tensor([[ 4.3392e-05,  1.4191e-03,  7.0953e-04,  ..., -2.7008e-03,
	行 25277: [0;36m(EngineCore_DP0 pid=318979)[0;0m           2.1744e-04,  2.1362e-04],
	行 25278: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-7.4387e-04,  1.4496e-03,  8.6212e-04,  ..., -2.6398e-03,
	行 25279: [0;36m(EngineCore_DP0 pid=318979)[0;0m           9.0027e-04, -1.8501e-04],
	行 25280: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-7.5150e-04,  1.4648e-03,  7.1716e-04,  ..., -2.2736e-03,
	行 25281: [0;36m(EngineCore_DP0 pid=318979)[0;0m           9.6512e-04, -3.8719e-04],
	行 25282: [0;36m(EngineCore_DP0 pid=318979)[0;0m         ...,
	行 25283: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-7.5912e-04,  1.7014e-03,  6.4087e-04,  ..., -2.6855e-03,
	行 25284: [0;36m(EngineCore_DP0 pid=318979)[0;0m           7.6675e-04, -3.4142e-04],
	行 25285: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 2.2030e-04,  5.2261e-04,  7.3624e-04,  ..., -4.6349e-04,
	行 25286: [0;36m(EngineCore_DP0 pid=318979)[0;0m           6.0272e-04,  4.8065e-04],
	行 25287: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-8.1635e-04,  1.5106e-03,  7.2479e-04,  ..., -2.4719e-03,
	行 25288: [0;36m(EngineCore_DP0 pid=318979)[0;0m           9.3842e-04, -4.0627e-04]], device='npu:0', dtype=torch.bfloat16)
	行 25482: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_2: tensor([[-1.8463e-03,  2.4109e-03,  2.2736e-03,  ..., -7.4387e-04,
	行 25483: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -5.2643e-04, -1.3275e-03],
	行 25484: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-2.3556e-04,  7.1716e-04,  1.9455e-04,  ...,  7.1049e-05,
	行 25485: [0;36m(EngineCore_DP0 pid=318979)[0;0m           2.1362e-03, -1.1978e-03],
	行 25486: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 2.1820e-03,  3.4180e-03, -3.1433e-03,  ...,  1.4114e-03,
	行 25487: [0;36m(EngineCore_DP0 pid=318979)[0;0m           5.1270e-03, -9.7046e-03],
	行 25488: [0;36m(EngineCore_DP0 pid=318979)[0;0m         ...,
	行 25489: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-2.0752e-03, -2.3365e-04,  2.0447e-03,  ...,  3.9673e-04,
	行 25490: [0;36m(EngineCore_DP0 pid=318979)[0;0m           4.7302e-03,  1.2894e-03],
	行 25491: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-1.1139e-03,  8.5831e-05,  2.8610e-04,  ...,  2.1648e-04,
	行 25492: [0;36m(EngineCore_DP0 pid=318979)[0;0m           3.1128e-03,  9.1171e-04],
	行 25493: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-5.7220e-04, -1.3199e-03,  1.0529e-03,  ...,  1.0757e-03,
	行 25494: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -1.3428e-03, -2.8839e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25581: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg send_attn_output layer_idx: 4, hidden_states: tensor([[-1.8463e-03,  2.4109e-03,  2.2736e-03,  ..., -7.4387e-04,
	行 25582: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -5.2643e-04, -1.3275e-03],
	行 25583: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-2.3556e-04,  7.1716e-04,  1.9455e-04,  ...,  7.1049e-05,
	行 25584: [0;36m(EngineCore_DP0 pid=318979)[0;0m           2.1362e-03, -1.1978e-03],
	行 25585: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 2.1820e-03,  3.4180e-03, -3.1433e-03,  ...,  1.4114e-03,
	行 25586: [0;36m(EngineCore_DP0 pid=318979)[0;0m           5.1270e-03, -9.7046e-03],
	行 25587: [0;36m(EngineCore_DP0 pid=318979)[0;0m         ...,
	行 25588: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-2.0752e-03, -2.3365e-04,  2.0447e-03,  ...,  3.9673e-04,
	行 25589: [0;36m(EngineCore_DP0 pid=318979)[0;0m           4.7302e-03,  1.2894e-03],
	行 25590: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-1.1139e-03,  8.5831e-05,  2.8610e-04,  ...,  2.1648e-04,
	行 25591: [0;36m(EngineCore_DP0 pid=318979)[0;0m           3.1128e-03,  9.1171e-04],
	行 25592: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-5.7220e-04, -1.3199e-03,  1.0529e-03,  ...,  1.0757e-03,
	行 25593: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -1.3428e-03, -2.8839e-03]], device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([9, 7168])
	行 25594: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:46:54 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:5 start_loc:[0] stage_idx:0, hidden_states:torch.Size([9, 7168])
	行 25683: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_1: tensor([[-6.1417e-04,  1.9989e-03,  2.5511e-05,  ...,  1.0872e-04,
	行 25684: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -7.3242e-04,  2.5749e-04],
	行 25685: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-7.7820e-04,  1.3275e-03,  4.1771e-04,  ...,  5.0354e-04,
	行 25686: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -6.2561e-04,  2.4986e-04],
	行 25687: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-2.8038e-04,  1.5335e-03,  5.8746e-04,  ...,  2.5749e-04,
	行 25688: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -8.9645e-04,  8.9169e-05],
	行 25689: [0;36m(EngineCore_DP0 pid=318979)[0;0m         ...,
	行 25690: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-1.0376e-03,  1.2131e-03,  4.9591e-04,  ...,  5.5313e-04,
	行 25691: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -6.8665e-04,  1.8311e-04],
	行 25692: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-1.0376e-03,  1.4343e-03,  5.0354e-04,  ...,  8.0490e-04,
	行 25693: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -3.9291e-04,  3.5858e-04],
	行 25694: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-7.4387e-04,  1.4877e-03, -1.2779e-04,  ...,  6.3705e-04,
	行 25695: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -7.7438e-04,  4.1008e-05]], device='npu:0', dtype=torch.bfloat16)
	行 25908: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_2: tensor([[-2.4414e-03,  3.4180e-03,  2.8992e-03,  ..., -6.4468e-04,
	行 25909: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -3.1662e-04, -6.4850e-04],
	行 25910: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-3.5858e-04,  9.0408e-04,  3.7956e-04,  ...,  3.1471e-05,
	行 25911: [0;36m(EngineCore_DP0 pid=318979)[0;0m           2.3041e-03, -7.0953e-04],
	行 25912: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 2.6398e-03,  4.6692e-03, -3.9978e-03,  ...,  1.1826e-03,
	行 25913: [0;36m(EngineCore_DP0 pid=318979)[0;0m           5.2185e-03, -9.2773e-03],
	行 25914: [0;36m(EngineCore_DP0 pid=318979)[0;0m         ...,
	行 25915: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-2.9144e-03, -5.9891e-04,  2.9449e-03,  ...,  3.3951e-04,
	行 25916: [0;36m(EngineCore_DP0 pid=318979)[0;0m           4.7607e-03,  1.9531e-03],
	行 25917: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-1.6251e-03, -7.6294e-05,  5.6076e-04,  ...,  1.7166e-04,
	行 25918: [0;36m(EngineCore_DP0 pid=318979)[0;0m           3.2196e-03,  1.5717e-03],
	行 25919: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-8.8882e-04, -1.9989e-03,  1.4877e-03,  ...,  8.8501e-04,
	行 25920: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -9.7656e-04, -2.3804e-03]], device='npu:0', dtype=torch.bfloat16)
	行 25996: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg send_attn_output layer_idx: 5, hidden_states: tensor([[-2.4414e-03,  3.4180e-03,  2.8992e-03,  ..., -6.4468e-04,
	行 25997: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -3.1662e-04, -6.4850e-04],
	行 25998: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-3.5858e-04,  9.0408e-04,  3.7956e-04,  ...,  3.1471e-05,
	行 25999: [0;36m(EngineCore_DP0 pid=318979)[0;0m           2.3041e-03, -7.0953e-04],
	行 26000: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [ 2.6398e-03,  4.6692e-03, -3.9978e-03,  ...,  1.1826e-03,
	行 26001: [0;36m(EngineCore_DP0 pid=318979)[0;0m           5.2185e-03, -9.2773e-03],
	行 26002: [0;36m(EngineCore_DP0 pid=318979)[0;0m         ...,
	行 26003: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-2.9144e-03, -5.9891e-04,  2.9449e-03,  ...,  3.3951e-04,
	行 26004: [0;36m(EngineCore_DP0 pid=318979)[0;0m           4.7607e-03,  1.9531e-03],
	行 26005: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-1.6251e-03, -7.6294e-05,  5.6076e-04,  ...,  1.7166e-04,
	行 26006: [0;36m(EngineCore_DP0 pid=318979)[0;0m           3.2196e-03,  1.5717e-03],
	行 26007: [0;36m(EngineCore_DP0 pid=318979)[0;0m         [-8.8882e-04, -1.9989e-03,  1.4877e-03,  ...,  8.8501e-04,
	行 26008: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -9.7656e-04, -2.3804e-03]], device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([9, 7168])
	行 26009: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:46:54 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:6 start_loc:[0] stage_idx:0, hidden_states:torch.Size([9, 7168])
行 48318: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 0, hidden_states_0: tensor([[ 2.2411e-05,  1.5411e-03, -2.0752e-03,  ..., -7.7209e-03,
	行 48319: [0;36m(EngineCore_DP0 pid=318979)[0;0m           7.3242e-03,  3.5477e-04]], device='npu:0', dtype=torch.bfloat16)
	行 48320: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 1, hidden_states_0: tensor([[-0.0003,  0.0011, -0.0018,  ..., -0.0056,  0.0022,  0.0020]],
	行 48321: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48322: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 2, hidden_states_0: tensor([[-0.0001,  0.0002, -0.0011,  ..., -0.0006,  0.0011,  0.0005]],
	行 48323: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48324: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:47:06 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:3 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48325: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 3, hidden_states_2: tensor([[-0.0003,  0.0002, -0.0010,  ..., -0.0005,  0.0023,  0.0013]],
	行 48326: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48327: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg send_attn_output layer_idx: 3, hidden_states: tensor([[-0.0003,  0.0002, -0.0010,  ..., -0.0005,  0.0023,  0.0013]],
	行 48328: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48329: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:47:06 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:4 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48340: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_1: tensor([[ 0.0003,  0.0005,  0.0008,  ..., -0.0004,  0.0006,  0.0005]],
	行 48341: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48402: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_2: tensor([[-0.0010,  0.0004, -0.0007,  ..., -0.0005,  0.0041,  0.0016]],
	行 48403: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48435: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg send_attn_output layer_idx: 4, hidden_states: tensor([[-0.0010,  0.0004, -0.0007,  ..., -0.0005,  0.0041,  0.0016]],
	行 48436: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48441: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:47:06 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:5 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48452: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_1: tensor([[-0.0008,  0.0016,  0.0003,  ...,  0.0006, -0.0006,  0.0005]],
	行 48453: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48519: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_2: tensor([[-0.0015,  0.0003, -0.0007,  ..., -0.0004,  0.0041,  0.0023]],
	行 48520: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48548: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg send_attn_output layer_idx: 5, hidden_states: tensor([[-0.0015,  0.0003, -0.0007,  ..., -0.0004,  0.0041,  0.0023]],
	行 48549: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48553: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:47:06 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:6 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48572: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 6, hidden_states_1: tensor([[-9.6512e-04,  5.4550e-04, -1.9989e-03,  ..., -5.9843e-05,
	行 48573: [0;36m(EngineCore_DP0 pid=318979)[0;0m          -8.5068e-04, -3.2806e-04]], device='npu:0', dtype=torch.bfloat16)
	行 48639: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 6, hidden_states_2: tensor([[-0.0022,  0.0009, -0.0007,  ..., -0.0004,  0.0084,  0.0026]],
	行 48640: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48662: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg send_attn_output layer_idx: 6, hidden_states: tensor([[-0.0022,  0.0009, -0.0007,  ..., -0.0004,  0.0084,  0.0026]],
	行 48663: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48665: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:47:07 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:7 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48686: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 7, hidden_states_1: tensor([[-0.0006,  0.0017,  0.0024,  ...,  0.0031,  0.0021, -0.0028]],
	行 48687: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48756: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 7, hidden_states_2: tensor([[-0.0049, -0.0008,  0.0009,  ..., -0.0003,  0.0110,  0.0022]],
	行 48757: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48775: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg send_attn_output layer_idx: 7, hidden_states: tensor([[-0.0049, -0.0008,  0.0009,  ..., -0.0003,  0.0110,  0.0022]],
	行 48776: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48777: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:47:07 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:8 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48794: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 8, hidden_states_1: tensor([[-2.6321e-04, -2.3193e-03,  2.2430e-03,  ..., -3.6478e-05,
	行 48795: [0;36m(EngineCore_DP0 pid=318979)[0;0m           2.4261e-03,  1.4801e-03]], device='npu:0', dtype=torch.bfloat16)
	行 48857: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 8, hidden_states_2: tensor([[-0.0108, -0.0013,  0.0024,  ...,  0.0014,  0.0175,  0.0059]],
	行 48858: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48885: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg send_attn_output layer_idx: 8, hidden_states: tensor([[-0.0108, -0.0013,  0.0024,  ...,  0.0014,  0.0175,  0.0059]],
	行 48886: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48889: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:47:07 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:9 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48900: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 9, hidden_states_1: tensor([[ 0.0070, -0.0010, -0.0004,  ..., -0.0025, -0.0020, -0.0050]],
	行 48901: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48968: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 9, hidden_states_2: tensor([[-0.0035, -0.0117, -0.0123,  ...,  0.0022,  0.0325,  0.0011]],
	行 48969: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48995: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg send_attn_output layer_idx: 9, hidden_states: tensor([[-0.0035, -0.0117, -0.0123,  ...,  0.0022,  0.0325,  0.0011]],
	行 48996: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49001: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:47:07 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:10 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49016: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 10, hidden_states_1: tensor([[-0.0084, -0.0058, -0.0006,  ...,  0.0009, -0.0018, -0.0015]],
	行 49017: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49082: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 10, hidden_states_2: tensor([[-0.0066, -0.0128, -0.0107,  ...,  0.0051,  0.0356,  0.0043]],
	行 49083: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49108: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg send_attn_output layer_idx: 10, hidden_states: tensor([[-0.0066, -0.0128, -0.0107,  ...,  0.0051,  0.0356,  0.0043]],
	行 49109: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49112: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:47:08 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:11 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49130: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 11, hidden_states_1: tensor([[-0.0049, -0.0011, -0.0031,  ...,  0.0038, -0.0058, -0.0005]],
	行 49131: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49189: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 11, hidden_states_2: tensor([[ 0.0032, -0.0195, -0.0195,  ...,  0.0142,  0.0469,  0.0013]],
	行 49190: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49218: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg send_attn_output layer_idx: 11, hidden_states: tensor([[ 0.0032, -0.0195, -0.0195,  ...,  0.0142,  0.0469,  0.0013]],
	行 49219: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49224: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:47:08 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:12 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49242: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 12, hidden_states_1: tensor([[-0.0093, -0.0081, -0.0007,  ...,  0.0025, -0.0061, -0.0023]],
	行 49243: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49300: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 12, hidden_states_2: tensor([[ 0.0012, -0.0187, -0.0195,  ...,  0.0189,  0.0552,  0.0088]],
	行 49301: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49330: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg send_attn_output layer_idx: 12, hidden_states: tensor([[ 0.0012, -0.0187, -0.0195,  ...,  0.0189,  0.0552,  0.0088]],
	行 49331: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49337: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:47:08 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:13 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49354: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 13, hidden_states_1: tensor([[0.0032, 0.0039, 0.0040,  ..., 0.0036, 0.0034, 0.0052]],
	行 49355: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49414: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 13, hidden_states_2: tensor([[ 0.0070, -0.0222, -0.0228,  ...,  0.0203,  0.0540,  0.0110]],
	行 49415: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49443: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg send_attn_output layer_idx: 13, hidden_states: tensor([[ 0.0070, -0.0222, -0.0228,  ...,  0.0203,  0.0540,  0.0110]],
	行 49444: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49449: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:47:08 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:14 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49472: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 14, hidden_states_1: tensor([[-0.0089,  0.0044, -0.0029,  ...,  0.0025, -0.0049,  0.0006]],
	行 49473: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49538: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 14, hidden_states_2: tensor([[ 0.0109, -0.0245, -0.0200,  ...,  0.0190,  0.0574,  0.0189]],
	行 49539: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49559: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg send_attn_output layer_idx: 14, hidden_states: tensor([[ 0.0109, -0.0245, -0.0200,  ...,  0.0190,  0.0574,  0.0189]],
	行 49560: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49561: [0;36m(EngineCore_DP0 pid=318979)[0;0m INFO 02-11 12:47:09 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:15 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49576: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 15, hidden_states_1: tensor([[ 0.0027,  0.0005, -0.0040,  ...,  0.0019, -0.0040,  0.0046]],
	行 49577: [0;36m(EngineCore_DP0 pid=318979)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49644: [0;36m(EngineCore_DP0 pid=318979)[0;0m ttg m2n_forward layer.layer_idx: 15, hidden_states_2: tensor([[ 0.0197, -0.0337, -0.0287,  ...,  0.0327,  0.0447,  0.0190]],
F侧部分日志：
行 86151: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg recv_attn_output success: 3, hidden_states: tensor([[-1.4572e-03,  1.7014e-03,  1.9989e-03,  ..., -4.3488e-04,
	行 86152: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m          -1.9989e-03, -1.7776e-03],
	行 86153: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-2.5558e-04,  6.3705e-04,  4.8637e-04,  ..., -8.9169e-05,
	行 86154: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m          -3.0327e-04,  3.8528e-04],
	行 86155: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-2.7812e+00,  4.3750e+00,  3.2031e+00,  ...,  2.5938e+00,
	行 86156: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m           4.3125e+00, -3.8125e+00],
	行 86157: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 86158: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86159: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m                  nan,         nan],
	行 86160: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86161: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m                  nan,         nan],
	行 86162: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86163: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0], device='npu:0')
	行 86213: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 86357: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-1.4572e-03,  1.7014e-03,  1.9989e-03,  ..., -4.3488e-04,
	行 86358: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m          -1.9989e-03, -1.7776e-03],
	行 86359: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-2.5558e-04,  6.3705e-04,  4.8637e-04,  ..., -8.9169e-05,
	行 86360: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m          -3.0327e-04,  3.8528e-04],
	行 86361: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-2.7812e+00,  4.3750e+00,  3.2031e+00,  ...,  2.5938e+00,
	行 86362: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m           4.3125e+00, -3.8125e+00],
	行 86363: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 86364: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86365: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m                  nan,         nan],
	行 86366: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86367: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m                  nan,         nan],
	行 86368: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86369: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 86498: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[ 3.4142e-04,  1.8978e-04,  8.2016e-04,  ..., -7.9155e-05,
	行 86499: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m           2.1076e-04,  9.8419e-04],
	行 86500: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 1.8311e-04,  2.8992e-04,  7.3242e-04,  ..., -2.7275e-04,
	行 86501: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m           2.0599e-04,  8.4305e-04],
	行 86502: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-1.1426e-01,  1.9531e+00, -3.8438e+00,  ..., -3.5312e+00,
	行 86503: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m          -6.8750e-01, -2.3438e+00],
	行 86504: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 86505: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86506: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m                  nan,         nan],
	行 86507: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86508: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m                  nan,         nan],
	行 86509: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86510: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 86511: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 86512: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 86513: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 86514: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 86691: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[ 0,  0,  0,  ...,  0,  0,  0],
	行 86692: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 86693: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-3,  4,  3,  ...,  3,  4, -4],
	行 86694: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 86695: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 86696: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 86697: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8), hidden_states_1.dtype: torch.int8pertoken_scale: tensor([0.0945, 0.0965, 0.9803,  ...,    nan,    nan,    nan], device='npu:0')
	行 86698: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg quant_apply_mlp branch C
	行 86851: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg quant_apply_mlp branch C, bias1: [Parameter containing:
	行 86852: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 86853: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 86854: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 86855: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 86856: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 86857: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 86858: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)], bias2: [Parameter containing:
	行 86859: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 86860: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 86861: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 86862: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 86863: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 86864: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 86865: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)]
	行 86922: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg quant_apply_mlp  branch C pertoken_scale: tensor([0.0945, 0.0965, 0.9803,  ...,    nan,    nan,    nan], device='npu:0'), group_list: tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0], device='npu:0')
	行 87038: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[ 0.0108, -0.0205, -0.0349,  ...,  0.0115,  0.0513, -0.0034],
	行 87039: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0124, -0.0223, -0.0374,  ...,  0.0123,  0.0562, -0.0041],
	行 87040: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0454,  0.8086,  0.6836,  ..., -0.1846,  1.9688,  0.8633],
	行 87041: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 87042: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 87043: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 87044: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 87045: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.dtype: torch.bfloat16
	行 87158: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ 0,  0,  8,  ..., -1,  1,  0],
	行 87159: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0,  0,  9,  ..., -1,  1,  0],
	行 87160: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0, -2, -1,  ...,  0, -1, -1],
	行 87161: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 87162: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 87163: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 87164: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 87278: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[ 6.0081e-05,  1.3471e-05, -4.7684e-04,  ..., -8.8882e-04,
	行 87279: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m          -3.7003e-04, -3.1662e-04],
	行 87280: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 5.8174e-05,  5.5790e-05, -3.9291e-04,  ..., -8.5068e-04,
	行 87281: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m          -4.2534e-04, -2.5940e-04],
	行 87282: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-1.7266e+00,  3.8818e-02,  5.5859e-01,  ...,  2.0156e+00,
	行 87283: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m           2.5156e+00, -1.3750e+00],
	行 87284: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 87285: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 87286: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m                  nan,         nan],
	行 87287: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 87288: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m                  nan,         nan],
	行 87289: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 87290: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16),  hidden_states.dtype: torch.bfloat16
	行 87309: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg send_ffn_output: 3, hidden_states: tensor([[ 4.9210e-04,  2.2316e-04, -3.7003e-04,  ..., -2.3041e-03,
	行 87310: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m          -7.1335e-04,  1.9073e-04],
	行 87311: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 3.2806e-04,  4.2915e-04, -2.5177e-04,  ..., -2.3956e-03,
	行 87312: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m          -8.5449e-04,  1.9455e-04],
	行 87313: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-4.4375e+00,  2.0469e+00, -2.4375e+00,  ...,  1.5000e+00,
	行 87314: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m           5.5938e+00, -5.7812e+00],
	行 87315: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 87316: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 87317: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m                  nan,         nan],
	行 87318: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 87319: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m                  nan,         nan],
	行 87320: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 87321: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168])
	行 87322: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
	行 87323: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m camm2nconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
	行 87845: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg recv_attn_output success: 4, hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 87846: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 87847: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 87848: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 87849: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 87850: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 87851: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 87852: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([  0,   0, 135,   0,   0,   0,   0,   0,   9,   0,   0,   1,   0,   0,
	行 87853: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m           0,   0], device='npu:0')
	行 87854: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 88033: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 88034: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 88035: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 88036: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 88037: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 88038: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 88039: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 88040: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 88207: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 88208: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 88209: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 88210: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 88211: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 88212: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 88213: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 88214: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m        device='npu:0', dtype=torch.bfloat16)

行 171570: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
	行 171618: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg recv_attn_output success: 3, hidden_states: tensor([[-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 171619: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 171620: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 171621: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 171622: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 171623: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 171624: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 171625: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], device='npu:0')
	行 171650: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 171724: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 171725: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 171726: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 171727: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 171728: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 171729: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 171730: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 171731: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 171840: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.1143,  1.9531, -3.8438,  ..., -3.5312, -0.6875, -2.3438],
	行 171841: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-0.1143,  1.9531, -3.8438,  ..., -3.5312, -0.6875, -2.3438],
	行 171842: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-0.1143,  1.9531, -3.8438,  ..., -3.5312, -0.6875, -2.3438],
	行 171843: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 171844: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 171845: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 171846: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 171847: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 171848: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 171849: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 171850: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 171851: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 172040: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[-3,  4,  3,  ...,  3,  4, -4],
	行 172041: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-3,  4,  3,  ...,  3,  4, -4],
	行 172042: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-3,  4,  3,  ...,  3,  4, -4],
	行 172043: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 172044: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 172045: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 172046: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8), hidden_states_1.dtype: torch.int8pertoken_scale: tensor([0.9803, 0.9803, 0.9803,  ..., 0.0000, 0.0000, 0.0000], device='npu:0')
	行 172047: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg quant_apply_mlp branch C
	行 172073: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg quant_apply_mlp branch C, bias1: [Parameter containing:
	行 172074: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 172075: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 172076: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 172077: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 172078: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 172079: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 172080: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)], bias2: [Parameter containing:
	行 172081: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 172082: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 172083: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 172084: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 172085: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 172086: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 172087: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)]
	行 172178: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg quant_apply_mlp  branch C pertoken_scale: tensor([0.9803, 0.9803, 0.9803,  ..., 0.0000, 0.0000, 0.0000], device='npu:0'), group_list: tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], device='npu:0')
	行 172339: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-1.7266,  0.0388,  0.5586,  ...,  0.5430, -0.1641,  0.5703],
	行 172340: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 2.0625,  0.5742,  0.1147,  ..., -0.9141, -0.8359, -0.2578],
	行 172341: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0454,  0.8086,  0.6836,  ..., -0.1846,  1.9688,  0.8633],
	行 172342: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 172343: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 172344: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 172345: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 172346: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.dtype: torch.bfloat16
	行 172408: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ 0,  0,  0,  ...,  0,  0,  2],
	行 172409: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-3,  0,  0,  ...,  0,  0,  0],
	行 172410: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0, -2, -1,  ...,  0, -1, -1],
	行 172411: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 172412: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 172413: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 172414: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 172452: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[-1.7266,  0.0388,  0.5586,  ...,  2.0156,  2.5156, -1.3750],
	行 172453: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-1.7266,  0.0388,  0.5586,  ...,  2.0156,  2.5156, -1.3750],
	行 172454: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-1.7266,  0.0388,  0.5586,  ...,  2.0156,  2.5156, -1.3750],
	行 172455: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 172456: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 172457: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 172458: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 172459: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m        device='npu:0', dtype=torch.bfloat16),  hidden_states.dtype: torch.bfloat16
	行 172571: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg send_ffn_output: 3, hidden_states: tensor([[-4.4375,  2.0469, -2.4375,  ...,  1.5000,  5.5938, -5.7812],
	行 172572: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-4.4375,  2.0469, -2.4375,  ...,  1.5000,  5.5938, -5.7812],
	行 172573: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-4.4375,  2.0469, -2.4375,  ...,  1.5000,  5.5938, -5.7812],
	行 172574: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 172575: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 172576: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 172577: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 172578: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168])
	行 172579: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
	行 172593: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m camm2nconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
	行 173173: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m ttg recv_attn_output success: 4, hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 173174: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 173175: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 173176: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         ...,
	行 173177: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 173178: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 173179: [0;36m(Worker_TP0_EP0 pid=748468)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],