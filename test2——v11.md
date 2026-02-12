F侧EP0处理请求时部分日志：
行 68527: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
	行 69290: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg recv_attn_output success: 3, hidden_states: tensor([[ 0.1030,  0.0918,  0.0840,  ..., -0.0009, -0.0073, -0.0236],
	行 69291: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [-0.0057,  0.0649, -0.0405,  ..., -0.0053, -0.0339, -0.0703],
	行 69292: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [-0.0029,  0.0664, -0.0422,  ..., -0.0055, -0.0261, -0.0732],
	行 69293: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 69294: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 69295: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 69296: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 69297: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([ 0,  0,  0, 60,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  1],
	行 69298: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0')
	行 69324: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 69419: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[ 0.1030,  0.0918,  0.0840,  ..., -0.0009, -0.0073, -0.0236],
	行 69420: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [-0.0057,  0.0649, -0.0405,  ..., -0.0053, -0.0339, -0.0703],
	行 69421: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [-0.0029,  0.0664, -0.0422,  ..., -0.0055, -0.0261, -0.0732],
	行 69422: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 69423: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 69424: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 69425: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 69426: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 69562: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0159,  0.0104,  0.0251,  ...,  0.0593,  0.0444,  0.0767],
	行 69563: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0058, -0.0024,  0.0057,  ..., -0.0072, -0.0009,  0.0115],
	行 69564: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0058, -0.0023,  0.0074,  ..., -0.0075, -0.0010,  0.0114],
	行 69565: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 69566: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 69567: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 69568: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 69569: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 69570: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 69659: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[17, 15, 14,  ...,  0, -1, -4],
	行 69660: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  2, -2,  ...,  0, -1, -3],
	行 69661: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  3, -2,  ...,  0, -1, -3],
	行 69662: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 69663: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 69664: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 69665: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8), hidden_states_1.dtype: torch.int8pertoken_scale: tensor([0.0060, 0.0266, 0.0262,  ...,    nan,    nan,    nan], device='npu:0')
	行 69666: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp branch C
	行 69729: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp branch C, bias1: [Parameter containing:
	行 69730: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 69731: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 69732: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 69733: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 69734: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 69735: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 69736: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)], bias2: [Parameter containing:
	行 69737: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 69738: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 69739: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 69740: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 69741: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 69742: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 69743: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)]
	行 69769: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp  branch C pertoken_scale: tensor([0.0060, 0.0266, 0.0262,  ...,    nan,    nan,    nan], device='npu:0'), group_list: tensor([ 0,  0,  0, 60,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  1],
	行 69770: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0')
	行 69783: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-4.2915e-05,  2.4109e-03, -6.9885e-03,  ..., -4.7302e-03,
	行 69784: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m          -1.3855e-02,  8.9722e-03],
	行 69785: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [-6.6376e-04, -3.6774e-03, -3.1128e-02,  ..., -3.3203e-02,
	行 69786: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m           3.3569e-03, -3.4912e-02],
	行 69787: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [-5.8365e-04, -1.2131e-03, -3.0396e-02,  ..., -3.3936e-02,
	行 69788: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m           5.4932e-03, -3.2715e-02],
	行 69789: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 69790: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 69791: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m           0.0000e+00,  0.0000e+00],
	行 69792: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 69793: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m           0.0000e+00,  0.0000e+00],
	行 69794: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 69795: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m           0.0000e+00,  0.0000e+00]], device='npu:0', dtype=torch.bfloat16), hidden_states.dtype: torch.bfloat16
	行 69796: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ 0,  0,  0,  ...,  0,  0,  0],
	行 69797: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  2,  ...,  3, -1,  3],
	行 69798: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  2,  ...,  3, -1,  3],
	行 69799: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 69800: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 69801: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 69802: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 69803: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[ 0,  0,  0,  ...,  0,  0,  0],
	行 69804: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  2,  ...,  3, -1,  3],
	行 69805: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  2,  ...,  3, -1,  3],
	行 69806: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 69807: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 69808: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 69809: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 69810: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
	行 69811: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m camm2nconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
	行 69938: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg recv_attn_output success: 4, hidden_states: tensor([[ 0.0586,  0.0618,  0.0138,  ..., -0.0074,  0.0544, -0.1748],
	行 69939: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0018,  0.0176,  0.0332,  ..., -0.0059, -0.0520,  0.0298],
	行 69940: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0684,  0.0815,  0.0630,  ...,  0.0208,  0.0815,  0.1396],
	行 69941: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 69942: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 69943: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 69944: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 69945: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([ 0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  1,  0,  0, 90],
	行 69946: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0')
	行 69965: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 70101: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[ 0.0586,  0.0618,  0.0138,  ..., -0.0074,  0.0544, -0.1748],
	行 70102: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0018,  0.0176,  0.0332,  ..., -0.0059, -0.0520,  0.0298],
	行 70103: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0684,  0.0815,  0.0630,  ...,  0.0208,  0.0815,  0.1396],
	行 70104: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 70105: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 70106: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 70107: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 70108: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 70281: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0071, -0.0032, -0.0020,  ..., -0.0070,  0.0003, -0.0015],
	行 70282: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [-0.0028, -0.0012, -0.0007,  ..., -0.0010, -0.0011,  0.0023],
	行 70283: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [-0.0214, -0.0027, -0.0069,  ..., -0.0029, -0.0194, -0.0096],
	行 70284: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 70285: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 70286: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 70287: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 70288: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 70289: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 70556: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[ 1,  1,  0,  ...,  0,  1, -4],
	行 70557: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  1,  1,  ...,  0, -2,  1],
	行 70558: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [16, 19, 14,  ...,  5, 19, 32],
	行 70559: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 70560: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 70561: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 70562: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8), hidden_states_1.dtype: torch.int8pertoken_scale: tensor([0.0450, 0.0301, 0.0044,  ...,    nan,    nan,    nan], device='npu:0')
	行 70563: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp branch C
	行 70717: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp branch C, bias1: [Parameter containing:
	行 70718: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 70719: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 70720: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 70721: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 70722: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 70723: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 70724: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)], bias2: [Parameter containing:
	行 70725: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 70726: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 70727: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 70728: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 70729: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 70730: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 70731: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)]
	行 70897: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp  branch C pertoken_scale: tensor([0.0450, 0.0301, 0.0044,  ...,    nan,    nan,    nan], device='npu:0'), group_list: tensor([ 0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  1,  0,  1,  0,  0, 90],
	行 70898: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0')
	行 71032: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-0.0299,  0.0684, -0.0305,  ..., -0.0635, -0.0442,  0.1099],
	行 71033: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.1934,  0.0227,  0.0167,  ...,  0.1973, -0.0287,  0.0078],
	行 71034: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [-0.0058, -0.0240, -0.0089,  ..., -0.0013,  0.0025,  0.0256],
	行 71035: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 71036: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 71037: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 71038: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 71039: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.dtype: torch.bfloat16
	行 71061: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[-1,  1,  0,  ...,  1, -1, -1],
	行 71062: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 7,  0,  0,  ...,  4,  0,  0],
	行 71063: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0, -1,  1,  ...,  0,  1,  1],
	行 71064: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 71065: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 71066: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 71067: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 71069: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[-1,  1,  0,  ...,  1, -1, -1],
	行 71070: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 7,  0,  0,  ...,  4,  0,  0],
	行 71071: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0, -1,  1,  ...,  0,  1,  1],
	行 71072: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 71073: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 71074: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 71075: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 71076: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m cam send_ffn_output success ,layer id is 4,ubatch_idx is 0
	行 71077: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m camm2nconnector recv_attn_output success ,layer id is 5, ubatch_idx is 0
	行 71205: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg recv_attn_output success: 5, hidden_states: tensor([[-0.0013,  0.1201, -0.0479,  ..., -0.0112, -0.0437, -0.0947],
	行 71206: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0021,  0.1230, -0.0500,  ..., -0.0118, -0.0376, -0.0986],
	行 71207: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.1040,  0.1357,  0.0986,  ..., -0.0014, -0.0046, -0.0184],
	行 71208: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 71209: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 71210: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 71211: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 71212: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([ 0,  0,  0,  0,  0, 60,  1,  0,  0,  0,  2,  0, 15,  0,  3,  1],
	行 71213: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0')
	行 71223: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 71449: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0013,  0.1201, -0.0479,  ..., -0.0112, -0.0437, -0.0947],
	行 71450: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0021,  0.1230, -0.0500,  ..., -0.0118, -0.0376, -0.0986],
	行 71451: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.1040,  0.1357,  0.0986,  ..., -0.0014, -0.0046, -0.0184],
	行 71452: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 71453: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 71454: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 71455: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 71456: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 71745: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[ 0.0001, -0.0015, -0.0074,  ..., -0.0040,  0.0003, -0.0025],
	行 71746: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [-0.0002, -0.0008, -0.0078,  ..., -0.0046,  0.0010, -0.0018],
	行 71747: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0182, -0.0029, -0.0591,  ..., -0.0310, -0.0232, -0.0486],
	行 71748: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 71749: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 71750: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 71751: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 71752: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 71753: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 71987: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[ 0,  7, -3,  ..., -1, -3, -6],
	行 71988: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  8, -3,  ..., -1, -2, -6],
	行 71989: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [30, 39, 28,  ...,  0, -1, -5],
	行 71990: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 71991: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 71992: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 71993: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8), hidden_states_1.dtype: torch.int8pertoken_scale: tensor([0.0161, 0.0162, 0.0035,  ...,    nan,    nan,    nan], device='npu:0')
	行 71994: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp branch C
	行 72141: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp branch C, bias1: [Parameter containing:
	行 72142: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 72143: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 72144: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 72145: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 72146: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 72147: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 72148: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)], bias2: [Parameter containing:
	行 72149: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 72150: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 72151: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 72152: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 72153: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 72154: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 72155: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)]
	行 72213: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp  branch C pertoken_scale: tensor([0.0161, 0.0162, 0.0035,  ...,    nan,    nan,    nan], device='npu:0'), group_list: tensor([ 0,  0,  0,  0,  0, 60,  1,  0,  0,  0,  2,  0, 15,  0,  3,  1],
	行 72214: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0')
	行 72267: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-0.0220,  0.0635, -0.0571,  ...,  0.0134, -0.0007,  0.0173],
	行 72268: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [-0.0258,  0.0737, -0.0596,  ...,  0.0102, -0.0017,  0.0181],
	行 72269: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0083, -0.0035, -0.1201,  ..., -0.0060,  0.0045, -0.0227],
	行 72270: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 72271: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 72272: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 72273: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 72274: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.dtype: torch.bfloat16
	行 72300: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ 0, 14,  0,  ...,  1,  0, -1],

行 141711: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
	行 141802: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg recv_attn_output success: 3, hidden_states: tensor([[ 0.0238,  0.0371, -0.0089,  ..., -0.0041,  0.1113, -0.1582],
	行 141803: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.5117,  0.1445, -0.4434,  ...,  0.0342,  0.2109, -0.1367],
	行 141804: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.5117,  0.1445, -0.4434,  ...,  0.0342,  0.2109, -0.1367],
	行 141805: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 141806: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 141807: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 141808: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 141809: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], device='npu:0')
	行 141829: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 141938: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[ 0.0238,  0.0371, -0.0089,  ..., -0.0041,  0.1113, -0.1582],
	行 141939: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.5117,  0.1445, -0.4434,  ...,  0.0342,  0.2109, -0.1367],
	行 141940: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.5117,  0.1445, -0.4434,  ...,  0.0342,  0.2109, -0.1367],
	行 141941: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 141942: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 141943: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 141944: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 141945: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 142075: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0015, -0.0020,  0.0104,  ...,  0.0078,  0.0017,  0.0045],
	行 142076: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [-0.1533, -0.1963,  0.2402,  ..., -0.3945,  0.2168,  0.0569],
	行 142077: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [-0.1533, -0.1963,  0.2402,  ..., -0.3945,  0.2168,  0.0569],
	行 142078: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 142079: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 142080: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 142081: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 142082: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 142083: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 142190: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[  1,   2,   0,  ...,   0,   5,  -7],
	行 142191: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 26,   7, -23,  ...,   2,  11,  -7],
	行 142192: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 26,   7, -23,  ...,   2,  11,  -7],
	行 142193: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 142194: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 142195: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 142196: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 142197: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        dtype=torch.int8), hidden_states_1.dtype: torch.int8pertoken_scale: tensor([0.0212, 0.0196, 0.0196,  ...,    nan,    nan,    nan], device='npu:0')
	行 142198: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp branch C
	行 142367: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp branch C, bias1: [Parameter containing:
	行 142368: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 142369: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 142370: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 142371: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 142372: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 142373: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 142374: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)], bias2: [Parameter containing:
	行 142375: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 142376: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 142377: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 142378: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 142379: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 142380: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 142381: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)]
	行 142454: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp  branch C pertoken_scale: tensor([0.0212, 0.0196, 0.0196,  ...,    nan,    nan,    nan], device='npu:0'), group_list: tensor([0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], device='npu:0')
	行 142581: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-6.8359e-02,  4.1199e-03,  1.8555e-02,  ...,  3.4424e-02,
	行 142582: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m           4.8828e-02,  1.9409e-02],
	行 142583: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 142584: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m           0.0000e+00,  0.0000e+00],
	行 142585: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 6.0426e-33,  1.4258e-01, -2.5636e+10,  ...,  3.3725e-26,
	行 142586: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m           4.7763e-31,  4.2860e-19],
	行 142587: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 142588: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 142589: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m           0.0000e+00,  0.0000e+00],
	行 142590: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 142591: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m           0.0000e+00,  0.0000e+00],
	行 142592: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 142593: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m           0.0000e+00,  0.0000e+00]], device='npu:0', dtype=torch.bfloat16), hidden_states.dtype: torch.bfloat16
	行 142703: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ 5,  0,  1,  ...,  3, -4,  0],
	行 142704: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 142705: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 142706: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 142707: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 142708: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 142709: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 142822: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[ 5,  0,  1,  ...,  3, -4,  0],
	行 142823: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 142824: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 142825: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 142826: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 142827: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 142828: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 142832: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
	行 142841: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m camm2nconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
	行 143131: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg recv_attn_output success: 4, hidden_states: tensor([[0.0540, 0.0771, 0.0762,  ..., 0.0212, 0.0938, 0.1416],
	行 143132: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0.0540, 0.0771, 0.0762,  ..., 0.0212, 0.0938, 0.1416],
	行 143133: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0.0540, 0.0771, 0.0762,  ..., 0.0212, 0.0938, 0.1416],
	行 143134: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 143135: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [   nan,    nan,    nan,  ...,    nan,    nan,    nan],
	行 143136: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [   nan,    nan,    nan,  ...,    nan,    nan,    nan],
	行 143137: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [   nan,    nan,    nan,  ...,    nan,    nan,    nan]],
	行 143138: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([ 0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0,  0, 15],
	行 143139: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0')
	行 143143: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 143296: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[0.0540, 0.0771, 0.0762,  ..., 0.0212, 0.0938, 0.1416],
	行 143297: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0.0540, 0.0771, 0.0762,  ..., 0.0212, 0.0938, 0.1416],
	行 143298: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0.0540, 0.0771, 0.0762,  ..., 0.0212, 0.0938, 0.1416],
	行 143299: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 143300: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [   nan,    nan,    nan,  ...,    nan,    nan,    nan],
	行 143301: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [   nan,    nan,    nan,  ...,    nan,    nan,    nan],
	行 143302: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [   nan,    nan,    nan,  ...,    nan,    nan,    nan]],
	行 143303: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 143461: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0093, -0.0087, -0.0019,  ...,  0.0054, -0.0176, -0.0084],
	行 143462: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [-0.0093, -0.0087, -0.0019,  ...,  0.0054, -0.0176, -0.0084],
	行 143463: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [-0.0093, -0.0087, -0.0019,  ...,  0.0054, -0.0176, -0.0084],
	行 143464: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 143465: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 143466: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 143467: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 143468: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 143469: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 143619: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[16, 22, 22,  ...,  6, 27, 41],
	行 143620: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [16, 22, 22,  ...,  6, 27, 41],
	行 143621: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [16, 22, 22,  ...,  6, 27, 41],
	行 143622: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 143623: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 143624: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 143625: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8), hidden_states_1.dtype: torch.int8pertoken_scale: tensor([0.0034, 0.0034, 0.0034,  ...,    nan,    nan,    nan], device='npu:0')
	行 143626: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp branch C
	行 143791: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m ttg quant_apply_mlp branch C, bias1: [Parameter containing:
	行 143792: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 143793: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 143794: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 143795: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 143796: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 143797: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 143798: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)], bias2: [Parameter containing:
	行 143799: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 143800: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 143801: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 143802: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         ...,
	行 143803: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 143804: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 143805: [1;36m(Worker_TP0_EP0 pid=166690)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)]
