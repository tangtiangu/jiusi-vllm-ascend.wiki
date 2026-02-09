F侧EP0处理请求时部分日志：
行 1619: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
	行 1634: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m camm2nconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
	行 2073: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg recv_attn_output success: 4, hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 2074: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 2075: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 2076: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 2077: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2078: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2079: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 2080: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 2097: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 2286: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 2287: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 2288: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 2289: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 2290: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2291: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2292: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 2293: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 2473: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 2474: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 2475: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 2476: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 2477: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2478: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2479: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 2480: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 2496: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 2504: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 2505: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 2506: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 2507: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 2590: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[0, 0, 0,  ..., 0, 0, 0],
	行 2591: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 2592: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 2593: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 2594: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 2595: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 2596: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8)
	行 2605: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp branch C
	行 2655: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 2656: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 2657: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 2658: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 2659: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2660: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2661: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 2662: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 2700: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ -2, -18,   1,  ...,   1,  -1,   5],
	行 2701: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ -2, -18,   1,  ...,   1,  -1,   5],
	行 2702: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ -2, -18,   1,  ...,   1,  -1,   5],
	行 2703: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 2704: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 2705: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 2706: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 2707: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        dtype=torch.int8)
	行 2727: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[-0.0007,  0.0005, -0.0011,  ..., -0.0014,  0.0011,  0.0005],
	行 2728: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0007,  0.0005, -0.0011,  ..., -0.0014,  0.0011,  0.0005],
	行 2729: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0007,  0.0005, -0.0011,  ..., -0.0014,  0.0011,  0.0005],
	行 2730: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 2731: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 2732: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 2733: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 2734: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 2736: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m cam send_ffn_output success ,layer id is 4,ubatch_idx is 0
	行 2737: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m camm2nconnector recv_attn_output success ,layer id is 5, ubatch_idx is 0
	行 2898: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg recv_attn_output success: 5, hidden_states: tensor([[-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 2899: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 2900: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 2901: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 2902: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2903: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2904: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 2905: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 2924: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 3037: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 3038: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 3039: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 3040: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 3041: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 3042: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 3043: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 3044: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 3194: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[ 0.0337, -0.0189,  0.0189,  ...,  0.0060,  0.0330,  0.0498],
	行 3195: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0337, -0.0189,  0.0189,  ...,  0.0060,  0.0330,  0.0498],
	行 3196: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0337, -0.0189,  0.0189,  ...,  0.0060,  0.0330,  0.0498],
	行 3197: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 3198: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 3199: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 3200: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 3201: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 3202: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 3203: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 3204: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 3205: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 3206: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 3383: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[-2,  8,  3,  ...,  4,  1, -4],
	行 3384: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-2,  8,  3,  ...,  4,  1, -4],
	行 3385: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-2,  8,  3,  ...,  4,  1, -4],
	行 3386: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 3387: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 3388: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 3389: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8)
	行 3390: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp branch C
	行 3514: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-0.3184, -0.1289, -0.2109,  ...,  0.0742,  0.1592,  0.9648],
	行 3515: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.3184, -0.1289, -0.2109,  ...,  0.0742,  0.1592,  0.9648],
	行 3516: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.3184, -0.1289, -0.2109,  ...,  0.0742,  0.1592,  0.9648],
	行 3517: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 3518: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 3519: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 3520: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 3521: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 3628: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[-4, -3,  0,  ...,  0, -1,  4],
	行 3629: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-4, -3,  0,  ...,  0, -1,  4],
	行 3630: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-4, -3,  0,  ...,  0, -1,  4],
	行 3631: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 3632: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 3633: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 3634: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8)
	行 3735: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[ 1.5287e-33,  2.5230e-32, -2.6792e+36,  ...,  1.4459e-36,
	行 3736: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           1.6339e-36, -2.6792e+36],
	行 3737: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 1.5287e-33,  2.5230e-32, -2.6792e+36,  ...,  1.4459e-36,
	行 3738: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           1.6339e-36, -2.6792e+36],
	行 3739: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 1.5287e-33,  2.5230e-32, -2.6792e+36,  ...,  1.4459e-36,
	行 3740: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           1.6339e-36, -2.6792e+36],
	行 3741: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 3742: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 3743: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan],
	行 3744: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 3745: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan],
	行 3746: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 3747: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 3749: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m cam send_ffn_output success ,layer id is 5,ubatch_idx is 0
	行 3750: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m camm2nconnector recv_attn_output success ,layer id is 6, ubatch_idx is 0
	行 4035: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg recv_attn_output success: 6, hidden_states: tensor([[-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 4036: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 4037: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 4038: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 4039: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 4040: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 4041: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 4042: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 4044: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 4233: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 4234: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 4235: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 4236: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 4237: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 4238: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 4239: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 4240: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 4447: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0143, -0.3828,  0.0806,  ...,  0.2451, -0.3652,  0.2305],
	行 4448: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0143, -0.3828,  0.0806,  ...,  0.2451, -0.3652,  0.2305],
	行 4449: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0143, -0.3828,  0.0806,  ...,  0.2451, -0.3652,  0.2305],
	行 4450: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 4451: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 4452: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 4453: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 4454: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)

decode阶段：
行 63146: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m cam send_ffn_output success ,layer id is 60,ubatch_idx is 0
	行 63313: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ffn_forward,is_ubatch is False
	行 63326: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
	行 63431: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg recv_attn_output success: 3, hidden_states: tensor([[-1.4572e-03,  1.7014e-03,  1.9989e-03,  ..., -4.3488e-04,
	行 63432: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m          -1.9989e-03, -1.7776e-03],
	行 63433: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-2.5558e-04,  6.3705e-04,  4.8637e-04,  ..., -8.9169e-05,
	行 63434: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m          -3.0327e-04,  3.8528e-04],
	行 63435: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-2.7812e+00,  4.3750e+00,  3.2031e+00,  ...,  2.5938e+00,
	行 63436: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           4.3125e+00, -3.8125e+00],
	行 63437: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 63438: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 63439: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan],
	行 63440: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 63441: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan],
	行 63442: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 63443: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 63476: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 63573: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-1.4572e-03,  1.7014e-03,  1.9989e-03,  ..., -4.3488e-04,
	行 63574: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m          -1.9989e-03, -1.7776e-03],
	行 63575: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-2.5558e-04,  6.3705e-04,  4.8637e-04,  ..., -8.9169e-05,
	行 63576: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m          -3.0327e-04,  3.8528e-04],
	行 63577: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-2.7812e+00,  4.3750e+00,  3.2031e+00,  ...,  2.5938e+00,
	行 63578: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           4.3125e+00, -3.8125e+00],
	行 63579: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 63580: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 63581: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan],
	行 63582: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 63583: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan],
	行 63584: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 63585: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 63739: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[ 3.4142e-04,  1.8978e-04,  8.2016e-04,  ..., -7.9155e-05,
	行 63740: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           2.1076e-04,  9.8419e-04],
	行 63741: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 1.8311e-04,  2.8992e-04,  7.3242e-04,  ..., -2.7275e-04,
	行 63742: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           2.0599e-04,  8.4305e-04],
	行 63743: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-1.1426e-01,  1.9531e+00, -3.8438e+00,  ..., -3.5312e+00,
	行 63744: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m          -6.8750e-01, -2.3438e+00],
	行 63745: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 63746: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 63747: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan],
	行 63748: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 63749: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan],
	行 63750: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 63751: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 63752: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 63753: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 63754: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 63755: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 63756: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 63890: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[ 0,  0,  0,  ...,  0,  0,  0],
	行 63891: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 63892: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-3,  4,  3,  ...,  3,  4, -4],
	行 63893: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 63894: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 63895: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 63896: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8)
	行 63897: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp branch C
	行 63987: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[ 0.0108, -0.0205, -0.0349,  ...,  0.0115,  0.0513, -0.0034],
	行 63988: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0124, -0.0223, -0.0374,  ...,  0.0123,  0.0562, -0.0041],
	行 63989: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0454,  0.8086,  0.6836,  ..., -0.1846,  1.9688,  0.8633],
	行 63990: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 63991: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 63992: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 63993: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 63994: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 64102: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ 0,  0,  8,  ..., -1,  1,  0],
	行 64103: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  9,  ..., -1,  1,  0],
	行 64104: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0, -2, -1,  ...,  0, -1, -1],
	行 64105: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 64106: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 64107: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 64108: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8)
	行 64210: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[ 6.0081e-05,  1.3471e-05, -4.7684e-04,  ..., -8.8882e-04,
	行 64211: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m          -3.7003e-04, -3.1662e-04],
	行 64212: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 5.8174e-05,  5.5790e-05, -3.9291e-04,  ..., -8.5068e-04,
	行 64213: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m          -4.2534e-04, -2.5940e-04],
	行 64214: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-1.7266e+00,  3.8818e-02,  5.5859e-01,  ...,  2.0156e+00,
	行 64215: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           2.5156e+00, -1.3750e+00],
	行 64216: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 64217: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 64218: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan],
	行 64219: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 64220: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan],
	行 64221: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 64222: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 64233: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
	行 64234: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m camm2nconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
	行 64601: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg recv_attn_output success: 4, hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 64602: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 64603: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 64604: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 64605: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 64606: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 64607: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 64608: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 64626: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 64792: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 64793: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 64794: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 64795: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 64796: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 64797: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 64798: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 64799: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 65040: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 65041: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 65042: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 65043: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 65044: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 65045: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 65046: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 65047: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 65048: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 65049: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 65050: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 65051: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 65052: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 65135: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[0, 0, 0,  ..., 0, 0, 0],
	行 65136: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 65137: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 65138: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 65139: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 65140: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 65141: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8)
	行 65142: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp branch C
	行 65311: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 65312: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 65313: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 65314: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 65315: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 65316: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 65317: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 65318: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 65448: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ -2, -18,   1,  ...,   1,  -1,   5],
	行 65449: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ -2, -18,   1,  ...,   1,  -1,   5],
	行 65450: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ -2, -18,   1,  ...,   1,  -1,   5],
	行 65451: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 65452: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 65453: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 65454: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 65455: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        dtype=torch.int8)
	行 65524: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[-0.0007,  0.0005, -0.0011,  ..., -0.0014,  0.0011,  0.0005],
	行 65525: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0007,  0.0005, -0.0011,  ..., -0.0014,  0.0011,  0.0005],
	行 65526: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0007,  0.0005, -0.0011,  ..., -0.0014,  0.0011,  0.0005],
	行 65527: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 65528: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 65529: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 65530: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 65531: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 65534: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m cam send_ffn_output success ,layer id is 4,ubatch_idx is 0
	行 65564: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m camm2nconnector recv_attn_output success ,layer id is 5, ubatch_idx is 0
	行 65835: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg recv_attn_output success: 5, hidden_states: tensor([[-1.6251e-03, -7.6294e-05,  5.6076e-04,  ...,  1.7166e-04,
	行 65836: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           3.2196e-03,  1.5717e-03],
	行 65837: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 2.6398e-03,  4.6692e-03, -3.9978e-03,  ...,  1.1826e-03,
	行 65838: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           5.2185e-03, -9.2773e-03],
	行 65839: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-1.5640e-03,  1.9989e-03,  2.9449e-03,  ...,  1.4842e-05,
	行 65840: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           9.9182e-04,  4.9744e-03],
	行 65841: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 65842: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 65843: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00],
	行 65844: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 65845: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00],
	行 65846: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 65847: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00]], device='npu:0', dtype=torch.bfloat16)
	行 65881: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 65954: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-1.6251e-03, -7.6294e-05,  5.6076e-04,  ...,  1.7166e-04,
	行 65955: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           3.2196e-03,  1.5717e-03],
	行 65956: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 2.6398e-03,  4.6692e-03, -3.9978e-03,  ...,  1.1826e-03,
	行 65957: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           5.2185e-03, -9.2773e-03],
	行 65958: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-1.5640e-03,  1.9989e-03,  2.9449e-03,  ...,  1.4842e-05,
	行 65959: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           9.9182e-04,  4.9744e-03],
	行 65960: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 65961: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 65962: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00],
	行 65963: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 65964: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00],
	行 65965: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 65966: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00]], device='npu:0', dtype=torch.bfloat16)
	行 66123: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-3.0136e-04, -1.7834e-04, -2.3346e-03,  ...,  3.4332e-04,
	行 66124: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m          -2.3079e-04, -2.0885e-04],
	行 66125: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-3.4523e-04, -1.2493e-04, -2.2888e-03,  ...,  2.8229e-04,
	行 66126: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m          -3.9673e-04, -5.0354e-04],
	行 66127: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-3.0708e-04,  1.2493e-04, -2.1973e-03,  ...,  3.9482e-04,
	行 66128: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m          -2.2221e-04, -8.1539e-05],
	行 66129: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 66130: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 66131: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00],
	行 66132: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 66133: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00],
	行 66134: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 66135: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00]], device='npu:0', dtype=torch.bfloat16)
	行 66136: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 66137: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 66138: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 66139: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 66140: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 66283: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[0, 0, 0,  ..., 0, 0, 0],
	行 66284: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 66285: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 66286: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 66287: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 66288: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 66289: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8)
	行 66290: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp branch C
	行 66392: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-0.0131,  0.0050,  0.0020,  ...,  0.0181, -0.0388,  0.0398],
	行 66393: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0012, -0.1240, -0.0449,  ...,  0.0128,  0.0151, -0.0270],
	行 66394: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0014, -0.1245, -0.0449,  ...,  0.0153,  0.0237, -0.0280],
	行 66395: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 66396: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 66397: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 66398: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 66399: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 66493: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ -3,   2,   1,  ...,  -4,   3, -19],
	行 66494: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  1,  51,  21,  ...,   1,  -5, -18],
	行 66495: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  1,  47,  22,  ...,   1,  -9, -20],
	行 66496: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 66497: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 66498: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 66499: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 66500: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        dtype=torch.int8)