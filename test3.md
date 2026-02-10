A侧处理请求时DP0的部分日志：
行 48114: [0;36m(EngineCore_DP0 pid=266762)[0;0m INFO 02-10 19:29:45 [model_runner_v1.py:748] Running batch with cudagraph_mode: NONE, batch_descriptor: BatchDescriptor(num_tokens=1, num_reqs=None, uniform=False, has_lora=False), should_ubatch: False, num_tokens_across_dp: tensor([1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1], dtype=torch.int32)
	行 48129: [0;36m(EngineCore_DP0 pid=266762)[0;0m INFO 02-10 19:29:45 [model_runner_v1.py:777] afd_connector.rank in prepare input is 16, should_ubatch: False, ubatch_slices: None
	行 48307: [0;36m(EngineCore_DP0 pid=266762)[0;0m ubatch_slices is None
	行 48308: [0;36m(EngineCore_DP0 pid=266762)[0;0m INFO 02-10 19:29:45 [model_runner_v1.py:1606] execute_model ubatch_slices is None
	行 48318: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 0, hidden_states_0: tensor([[ 2.2411e-05,  1.5411e-03, -2.0752e-03,  ..., -7.7209e-03,
	行 48319: [0;36m(EngineCore_DP0 pid=266762)[0;0m           7.3242e-03,  3.5477e-04]], device='npu:0', dtype=torch.bfloat16)
	行 48320: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 1, hidden_states_0: tensor([[-0.0003,  0.0011, -0.0018,  ..., -0.0056,  0.0022,  0.0020]],
	行 48321: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48322: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 2, hidden_states_0: tensor([[-0.0001,  0.0002, -0.0011,  ..., -0.0006,  0.0011,  0.0005]],
	行 48323: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48324: [0;36m(EngineCore_DP0 pid=266762)[0;0m INFO 02-10 19:29:45 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:3 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48325: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 3, hidden_states_2: tensor([[-0.0003,  0.0002, -0.0010,  ..., -0.0005,  0.0023,  0.0013]],
	行 48326: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48327: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg send_attn_output layer_idx: 3, hidden_states: tensor([[-0.0003,  0.0002, -0.0010,  ..., -0.0005,  0.0023,  0.0013]],
	行 48328: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48329: [0;36m(EngineCore_DP0 pid=266762)[0;0m INFO 02-10 19:29:45 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:4 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48354: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_1: tensor([[ 0.0003,  0.0005,  0.0008,  ..., -0.0004,  0.0006,  0.0005]],
	行 48355: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48425: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 4, hidden_states_2: tensor([[-0.0010,  0.0004, -0.0007,  ..., -0.0005,  0.0041,  0.0016]],
	行 48426: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48439: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg send_attn_output layer_idx: 4, hidden_states: tensor([[-0.0010,  0.0004, -0.0007,  ..., -0.0005,  0.0041,  0.0016]],
	行 48440: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48441: [0;36m(EngineCore_DP0 pid=266762)[0;0m INFO 02-10 19:29:45 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:5 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48470: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_1: tensor([[-0.0008,  0.0016,  0.0003,  ...,  0.0006, -0.0006,  0.0005]],
	行 48471: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48548: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 5, hidden_states_2: tensor([[-0.0015,  0.0003, -0.0007,  ..., -0.0004,  0.0041,  0.0023]],
	行 48549: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48551: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg send_attn_output layer_idx: 5, hidden_states: tensor([[-0.0015,  0.0003, -0.0007,  ..., -0.0004,  0.0041,  0.0023]],
	行 48552: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48553: [0;36m(EngineCore_DP0 pid=266762)[0;0m INFO 02-10 19:29:46 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:6 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48582: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 6, hidden_states_1: tensor([[-9.6512e-04,  5.4550e-04, -1.9989e-03,  ..., -5.9843e-05,
	行 48583: [0;36m(EngineCore_DP0 pid=266762)[0;0m          -8.5068e-04, -3.2806e-04]], device='npu:0', dtype=torch.bfloat16)
	行 48653: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 6, hidden_states_2: tensor([[-0.0022,  0.0009, -0.0007,  ..., -0.0004,  0.0084,  0.0026]],
	行 48654: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48663: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg send_attn_output layer_idx: 6, hidden_states: tensor([[-0.0022,  0.0009, -0.0007,  ..., -0.0004,  0.0084,  0.0026]],
	行 48664: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48665: [0;36m(EngineCore_DP0 pid=266762)[0;0m INFO 02-10 19:29:46 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:7 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48696: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 7, hidden_states_1: tensor([[-0.0006,  0.0017,  0.0024,  ...,  0.0031,  0.0021, -0.0028]],
	行 48697: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48772: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 7, hidden_states_2: tensor([[-0.0049, -0.0008,  0.0009,  ..., -0.0003,  0.0110,  0.0022]],
	行 48773: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48775: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg send_attn_output layer_idx: 7, hidden_states: tensor([[-0.0049, -0.0008,  0.0009,  ..., -0.0003,  0.0110,  0.0022]],
	行 48776: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48777: [0;36m(EngineCore_DP0 pid=266762)[0;0m INFO 02-10 19:29:46 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:8 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48806: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 8, hidden_states_1: tensor([[-2.6321e-04, -2.3193e-03,  2.2430e-03,  ..., -3.6478e-05,
	行 48807: [0;36m(EngineCore_DP0 pid=266762)[0;0m           2.4261e-03,  1.4801e-03]], device='npu:0', dtype=torch.bfloat16)
	行 48879: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 8, hidden_states_2: tensor([[-0.0108, -0.0013,  0.0024,  ...,  0.0014,  0.0175,  0.0059]],
	行 48880: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48887: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg send_attn_output layer_idx: 8, hidden_states: tensor([[-0.0108, -0.0013,  0.0024,  ...,  0.0014,  0.0175,  0.0059]],
	行 48888: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 48889: [0;36m(EngineCore_DP0 pid=266762)[0;0m INFO 02-10 19:29:46 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:9 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 48908: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 9, hidden_states_1: tensor([[ 0.0070, -0.0010, -0.0004,  ..., -0.0025, -0.0020, -0.0050]],
	行 48909: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48990: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 9, hidden_states_2: tensor([[-0.0035, -0.0117, -0.0123,  ...,  0.0022,  0.0325,  0.0011]],
	行 48991: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 48999: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg send_attn_output layer_idx: 9, hidden_states: tensor([[-0.0035, -0.0117, -0.0123,  ...,  0.0022,  0.0325,  0.0011]],
	行 49000: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49001: [0;36m(EngineCore_DP0 pid=266762)[0;0m INFO 02-10 19:29:46 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:10 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49028: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 10, hidden_states_1: tensor([[-0.0084, -0.0058, -0.0006,  ...,  0.0009, -0.0018, -0.0015]],
	行 49029: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49103: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 10, hidden_states_2: tensor([[-0.0066, -0.0128, -0.0107,  ...,  0.0051,  0.0356,  0.0043]],
	行 49104: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49111: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg send_attn_output layer_idx: 10, hidden_states: tensor([[-0.0066, -0.0128, -0.0107,  ...,  0.0051,  0.0356,  0.0043]],
	行 49112: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49113: [0;36m(EngineCore_DP0 pid=266762)[0;0m INFO 02-10 19:29:47 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:11 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49142: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 11, hidden_states_1: tensor([[-0.0049, -0.0011, -0.0031,  ...,  0.0038, -0.0058, -0.0005]],
	行 49143: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49215: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 11, hidden_states_2: tensor([[ 0.0032, -0.0195, -0.0195,  ...,  0.0142,  0.0469,  0.0013]],
	行 49216: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49223: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg send_attn_output layer_idx: 11, hidden_states: tensor([[ 0.0032, -0.0195, -0.0195,  ...,  0.0142,  0.0469,  0.0013]],
	行 49224: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([1, 7168])
	行 49225: [0;36m(EngineCore_DP0 pid=266762)[0;0m INFO 02-10 19:29:47 [deepseek_v2.py:1574] forward_m2n deepseek_v2 layer_idx:12 start_loc:[0] stage_idx:0, hidden_states:torch.Size([1, 7168])
	行 49254: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 12, hidden_states_1: tensor([[-0.0093, -0.0081, -0.0007,  ...,  0.0025, -0.0061, -0.0023]],
	行 49255: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 49330: [0;36m(EngineCore_DP0 pid=266762)[0;0m ttg m2n_forward layer.layer_idx: 12, hidden_states_2: tensor([[ 0.0012, -0.0187, -0.0195,  ...,  0.0189,  0.0552,  0.0088]],
	行 49331: [0;36m(EngineCore_DP0 pid=266762)[0;0m        device='npu:0', dtype=torch.bfloat16)