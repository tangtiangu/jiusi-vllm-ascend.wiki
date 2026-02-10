F侧EP0处理请求时部分日志：
行 78650: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
	行 78658: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg recv_attn_output success: 3, hidden_states: tensor([[-1.4572e-03,  1.7014e-03,  1.9989e-03,  ..., -4.3488e-04,
	行 78659: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m          -1.9989e-03, -1.7776e-03],
	行 78660: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [-2.5558e-04,  6.3705e-04,  4.8637e-04,  ..., -8.9169e-05,
	行 78661: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m          -3.0327e-04,  3.8528e-04],
	行 78662: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [-2.7812e+00,  4.3750e+00,  3.2031e+00,  ...,  2.5938e+00,
	行 78663: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m           4.3125e+00, -3.8125e+00],
	行 78664: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 78665: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 78666: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m                  nan,         nan],
	行 78667: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 78668: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m                  nan,         nan],
	行 78669: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 78670: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0], device='npu:0')
	行 78744: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 78820: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-1.4572e-03,  1.7014e-03,  1.9989e-03,  ..., -4.3488e-04,
	行 78821: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m          -1.9989e-03, -1.7776e-03],
	行 78822: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [-2.5558e-04,  6.3705e-04,  4.8637e-04,  ..., -8.9169e-05,
	行 78823: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m          -3.0327e-04,  3.8528e-04],
	行 78824: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [-2.7812e+00,  4.3750e+00,  3.2031e+00,  ...,  2.5938e+00,
	行 78825: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m           4.3125e+00, -3.8125e+00],
	行 78826: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 78827: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 78828: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m                  nan,         nan],
	行 78829: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 78830: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m                  nan,         nan],
	行 78831: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 78832: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 78977: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[ 3.4142e-04,  1.8978e-04,  8.2016e-04,  ..., -7.9155e-05,
	行 78978: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m           2.1076e-04,  9.8419e-04],
	行 78979: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 1.8311e-04,  2.8992e-04,  7.3242e-04,  ..., -2.7275e-04,
	行 78980: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m           2.0599e-04,  8.4305e-04],
	行 78981: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [-1.1426e-01,  1.9531e+00, -3.8438e+00,  ..., -3.5312e+00,
	行 78982: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m          -6.8750e-01, -2.3438e+00],
	行 78983: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 78984: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 78985: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m                  nan,         nan],
	行 78986: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 78987: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m                  nan,         nan],
	行 78988: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 78989: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 78990: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 78991: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 78992: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 78993: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 78994: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 79176: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[ 0,  0,  0,  ...,  0,  0,  0],
	行 79177: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 79178: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [-3,  4,  3,  ...,  3,  4, -4],
	行 79179: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 79180: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 79181: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 79182: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8), hidden_states_1.dtype: torch.int8pertoken_scale: tensor([0.0945, 0.0965, 0.9803,  ...,    nan,    nan,    nan], device='npu:0')
	行 79183: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg quant_apply_mlp branch C
	行 79263: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg quant_apply_mlp branch C, bias1: [Parameter containing:
	行 79264: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 79265: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 79266: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 79267: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 79268: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 79269: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 79270: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)], bias2: [Parameter containing:
	行 79271: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 79272: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 79273: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 79274: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 79275: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 79276: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 79277: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)]
	行 79310: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg quant_apply_mlp  branch C pertoken_scale: tensor([0.0945, 0.0965, 0.9803,  ...,    nan,    nan,    nan], device='npu:0')
	行 79453: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[ 0.0108, -0.0205, -0.0349,  ...,  0.0115,  0.0513, -0.0034],
	行 79454: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0.0124, -0.0223, -0.0374,  ...,  0.0123,  0.0562, -0.0041],
	行 79455: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0.0454,  0.8086,  0.6836,  ..., -0.1846,  1.9688,  0.8633],
	行 79456: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 79457: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 79458: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 79459: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 79460: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.dtype: torch.bfloat16
	行 79551: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ 0,  0,  8,  ..., -1,  1,  0],
	行 79552: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0,  0,  9,  ..., -1,  1,  0],
	行 79553: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0, -2, -1,  ...,  0, -1, -1],
	行 79554: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 79555: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 79556: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 79557: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 79670: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[ 6.0081e-05,  1.3471e-05, -4.7684e-04,  ..., -8.8882e-04,
	行 79671: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m          -3.7003e-04, -3.1662e-04],
	行 79672: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 5.8174e-05,  5.5790e-05, -3.9291e-04,  ..., -8.5068e-04,
	行 79673: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m          -4.2534e-04, -2.5940e-04],
	行 79674: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [-1.7266e+00,  3.8818e-02,  5.5859e-01,  ...,  2.0156e+00,
	行 79675: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m           2.5156e+00, -1.3750e+00],
	行 79676: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 79677: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 79678: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m                  nan,         nan],
	行 79679: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 79680: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m                  nan,         nan],
	行 79681: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 79682: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16),  hidden_states.dtype: torch.bfloat16
	行 79701: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
	行 79725: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m camm2nconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
	行 80217: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg recv_attn_output success: 4, hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 80218: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 80219: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 80220: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 80221: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 80222: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 80223: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 80224: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([  0,   0, 135,   0,   0,   0,   0,   0,   9,   0,   0,   1,   0,   0,
	行 80225: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m           0,   0], device='npu:0')
	行 80226: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 80361: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 80362: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 80363: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 80364: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 80365: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 80366: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 80367: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 80368: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 80539: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 80540: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 80541: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 80542: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 80543: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 80544: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 80545: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 80546: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 80547: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 80548: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 80549: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 80550: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 80551: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 80755: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[0, 0, 0,  ..., 0, 0, 0],
	行 80756: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 80757: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 80758: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 80759: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 80760: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 80761: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8), hidden_states_1.dtype: torch.int8pertoken_scale: tensor([0.0674, 0.0674, 0.0674,  ..., 0.0000, 0.0000, 0.0000], device='npu:0')
	行 80763: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg quant_apply_mlp branch C
	行 81083: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg quant_apply_mlp branch C, bias1: [Parameter containing:
	行 81084: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 81085: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 81086: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 81087: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 81088: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 81089: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 81090: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)], bias2: [Parameter containing:
	行 81091: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 81092: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 81093: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 81094: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 81095: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 81096: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 81097: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)]
	行 81231: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg quant_apply_mlp  branch C pertoken_scale: tensor([0.0674, 0.0674, 0.0674,  ..., 0.0000, 0.0000, 0.0000], device='npu:0')
	行 81374: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 81375: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 81376: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 81377: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 81378: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 81379: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 81380: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 81381: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.dtype: torch.bfloat16
	行 81473: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ -2, -18,   1,  ...,   1,  -1,   5],
	行 81474: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ -2, -18,   1,  ...,   1,  -1,   5],
	行 81475: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [ -2, -18,   1,  ...,   1,  -1,   5],
	行 81476: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         ...,
	行 81477: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 81478: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 81479: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 81480: [0;36m(Worker_TP0_EP0 pid=697818)[0;0m        dtype=torch.int8),  hidden_states.dtype: torch.int8