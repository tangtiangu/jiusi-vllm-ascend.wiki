F侧EP0处理请求时部分日志：
行 443339: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m cam send_ffn_output success ,layer id is 60,ubatch_idx is 0
	行 443705: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ffn_forward,is_ubatch is False
	行 443717: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
	行 444200: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg recv_attn_output success: 3, hidden_states: tensor([[-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 444201: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 444202: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 444203: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 444204: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 444205: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 444206: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 444207: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 444208: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 444510: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 444511: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 444512: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 444513: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 444514: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 444515: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 444516: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 444517: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 444687: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.1143,  1.9531, -3.8438,  ..., -3.5312, -0.6875, -2.3438],
	行 444688: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.1143,  1.9531, -3.8438,  ..., -3.5312, -0.6875, -2.3438],
	行 444689: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.1143,  1.9531, -3.8438,  ..., -3.5312, -0.6875, -2.3438],
	行 444690: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 444691: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 444692: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 444693: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 444694: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 444695: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 444696: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 444697: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 444698: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 444699: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 444773: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[-3,  4,  3,  ...,  3,  4, -4],
	行 444774: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-3,  4,  3,  ...,  3,  4, -4],
	行 444775: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-3,  4,  3,  ...,  3,  4, -4],
	行 444776: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 444777: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 444778: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 444779: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8)
	行 444780: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp branch C
	行 444832: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-1.7266,  0.0388,  0.5586,  ...,  0.5430, -0.1641,  0.5703],
	行 444833: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 2.0625,  0.5742,  0.1147,  ..., -0.9141, -0.8359, -0.2578],
	行 444834: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0454,  0.8086,  0.6836,  ..., -0.1846,  1.9688,  0.8633],
	行 444835: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 444836: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 444837: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,     nan,     nan,     nan],
	行 444838: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 444839: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 444870: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ 0,  0,  0,  ...,  0,  0,  2],
	行 444871: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-3,  0,  0,  ...,  0,  0,  0],
	行 444872: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0, -2, -1,  ...,  0, -1, -1],
	行 444873: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 444874: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 444875: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 444876: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8)
	行 444920: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[-1.7266,  0.0388,  0.5586,  ...,  2.0156,  2.5156, -1.3750],
	行 444921: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-1.7266,  0.0388,  0.5586,  ...,  2.0156,  2.5156, -1.3750],
	行 444922: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-1.7266,  0.0388,  0.5586,  ...,  2.0156,  2.5156, -1.3750],
	行 444923: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 444924: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 444925: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 444926: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 444927: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 444928: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
	行 444929: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m camm2nconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
	行 445231: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg recv_attn_output success: 4, hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 445232: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 445233: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 445234: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 445235: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 445236: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 445237: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 445238: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 445285: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 445737: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 445738: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 445739: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 445740: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 445741: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 445742: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 445743: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 445744: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 445916: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 445917: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 445918: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 445919: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 445920: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 445921: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 445922: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 445923: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 445924: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 445925: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 445926: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 445927: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 445928: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 445997: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[0, 0, 0,  ..., 0, 0, 0],
	行 445998: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 445999: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 446000: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 446001: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 446002: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 446003: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8)
	行 446004: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp branch C
	行 446061: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 446062: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 446063: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 446064: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 446065: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 446066: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 446067: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 446068: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 446084: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ -2, -18,   1,  ...,   1,  -1,   5],
	行 446085: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ -2, -18,   1,  ...,   1,  -1,   5],
	行 446086: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ -2, -18,   1,  ...,   1,  -1,   5],
	行 446087: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 446088: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 446089: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 446090: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 446091: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        dtype=torch.int8)
	行 446122: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[-0.0007,  0.0005, -0.0011,  ..., -0.0014,  0.0011,  0.0005],
	行 446123: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0007,  0.0005, -0.0011,  ..., -0.0014,  0.0011,  0.0005],
	行 446124: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0007,  0.0005, -0.0011,  ..., -0.0014,  0.0011,  0.0005],
	行 446125: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 446126: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 446127: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 446128: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 446129: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 446130: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m cam send_ffn_output success ,layer id is 4,ubatch_idx is 0
	行 446131: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m camm2nconnector recv_attn_output success ,layer id is 5, ubatch_idx is 0
	行 446356: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg recv_attn_output success: 5, hidden_states: tensor([[-0.0020,  0.0008,  0.0010,  ...,  0.0004,  0.0021,  0.0022],
	行 446357: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0020,  0.0008,  0.0010,  ...,  0.0004,  0.0021,  0.0022],
	行 446358: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 446359: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 446360: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 446361: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 446362: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 446363: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 446372: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 446664: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0020,  0.0008,  0.0010,  ...,  0.0004,  0.0021,  0.0022],
	行 446665: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0020,  0.0008,  0.0010,  ...,  0.0004,  0.0021,  0.0022],
	行 446666: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 446667: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 446668: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 446669: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 446670: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 446671: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 446968: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-3.5286e-04, -2.9182e-04, -2.1820e-03,  ...,  5.3787e-04,
	行 446969: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m          -1.5068e-04, -8.0109e-05],
	行 446970: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-3.5286e-04, -2.9182e-04, -2.1820e-03,  ...,  5.3787e-04,
	行 446971: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m          -1.5068e-04, -8.0109e-05],
	行 446972: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 3.3691e-02, -1.8921e-02,  1.8921e-02,  ...,  5.9814e-03,
	行 446973: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           3.2959e-02,  4.9805e-02],
	行 446974: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 446975: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 446976: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00],
	行 446977: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 446978: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00],
	行 446979: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 446980: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00]], device='npu:0', dtype=torch.bfloat16)
	行 446981: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 446982: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 446983: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 446984: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 446985: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 447057: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[ 0,  0,  0,  ...,  0,  0,  0],
	行 447058: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 447059: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-2,  8,  3,  ...,  4,  1, -4],
	行 447060: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 447061: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 447062: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 447063: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8)
	行 447065: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp branch C
	行 447099: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-0.0016,  0.0077,  0.0022,  ...,  0.0209, -0.0383,  0.0415],
	行 447100: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0038, -0.1216, -0.0481,  ...,  0.0141,  0.0238, -0.0391],
	行 447101: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.3184, -0.1289, -0.2109,  ...,  0.0742,  0.1592,  0.9648],
	行 447102: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 447103: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 447104: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 447105: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 447106: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 447151: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[  0,   3,   1,  ...,  -4,  -2, -19],
	行 447152: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ -1,  49,  27,  ...,   0,  -8, -28],
	行 447153: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ -4,  -3,   0,  ...,   0,  -1,   4],
	行 447154: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 447155: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 447156: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 447157: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 447158: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        dtype=torch.int8)
	行 447212: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[ 5.1117e-04, -4.9591e-04, -1.1063e-04,  ..., -1.1139e-03,
	行 447213: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m          -2.3079e-04,  3.3760e-04],
	行 447214: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-5.4169e-04,  8.6308e-05,  1.6117e-04,  ..., -5.7602e-04,
	行 447215: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           5.0354e-04, -3.4904e-04],
	行 447216: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 1.5287e-33,  2.5230e-32, -2.6792e+36,  ...,  1.4459e-36,
	行 447217: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           1.6339e-36, -2.6792e+36],
	行 447218: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 447219: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 447220: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00],
	行 447221: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 447222: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00],
	行 447223: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 447224: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00]], device='npu:0', dtype=torch.bfloat16)
	行 447226: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m cam send_ffn_output success ,layer id is 5,ubatch_idx is 0
	行 447227: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m camm2nconnector recv_attn_output success ,layer id is 6, ubatch_idx is 0
	行 447295: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg recv_attn_output success: 6, hidden_states: tensor([[-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 447296: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 447297: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 447298: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 447299: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 447300: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 447301: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 447302: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 447325: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 447451: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 447452: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 447453: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 447454: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 447455: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 447456: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 447457: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 447458: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 447618: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0143, -0.3828,  0.0806,  ...,  0.2451, -0.3652,  0.2305],
	行 447619: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0143, -0.3828,  0.0806,  ...,  0.2451, -0.3652,  0.2305],
	行 447620: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0143, -0.3828,  0.0806,  ...,  0.2451, -0.3652,  0.2305],
	行 447621: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 447622: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 447623: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 447624: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 447625: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 447626: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 447627: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 447628: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 447629: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 447630: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 447749: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[0, 1, 0,  ..., 0, 1, 1],
	行 447750: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 1, 0,  ..., 0, 1, 1],
	行 447751: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 1, 0,  ..., 0, 1, 1],
	行 447752: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 447753: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 447754: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 447755: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8)
	行 447756: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp branch C
	行 447837: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[ 0.0486,  0.0454,  0.0500,  ..., -0.0012,  0.0693, -0.0396],
	行 447838: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0486,  0.0454,  0.0500,  ..., -0.0012,  0.0693, -0.0396],
	行 447839: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0486,  0.0454,  0.0500,  ..., -0.0012,  0.0693, -0.0396],
	行 447840: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 447841: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 447842: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 447843: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 447844: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 447928: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ 4, 15, -1,  ...,  0,  9,  8],
	行 447929: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 4, 15, -1,  ...,  0,  9,  8],
	行 447930: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 4, 15, -1,  ...,  0,  9,  8],
	行 447931: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 447932: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 447933: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 447934: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8)
	行 448029: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[-2.8801e-04, -7.7820e-04,  1.6308e-04,  ..., -9.3460e-05,
	行 448030: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           2.6321e-04,  2.4986e-04],
	行 448031: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-2.8801e-04, -7.7820e-04,  1.6308e-04,  ..., -9.3460e-05,
	行 448032: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           2.6321e-04,  2.4986e-04],
	行 448033: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-2.8801e-04, -7.7820e-04,  1.6308e-04,  ..., -9.3460e-05,
	行 448034: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           2.6321e-04,  2.4986e-04],
	行 448035: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 448036: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 448037: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00],
	行 448038: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 448039: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00],
	行 448040: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 448041: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00]], device='npu:0', dtype=torch.bfloat16)
	行 448050: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m cam send_ffn_output success ,layer id is 6,ubatch_idx is 0
	行 448051: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m camm2nconnector recv_attn_output success ,layer id is 7, ubatch_idx is 0
	行 448417: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg recv_attn_output success: 7, hidden_states: tensor([[ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 448418: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00],
	行 448419: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  5.2154e-07,
	行 448420: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00, -1.7014e+38],
	行 448421: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00, -7.6294e-06,  ...,  0.0000e+00,
	行 448422: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00],
	行 448423: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 448424: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 448425: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan],
	行 448426: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 448427: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan],
	行 448428: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 448429: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 448451: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 448545: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 448546: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00],
	行 448547: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  5.2154e-07,
	行 448548: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00, -1.7014e+38],
	行 448549: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000e+00,  0.0000e+00, -7.6294e-06,  ...,  0.0000e+00,
	行 448550: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m           0.0000e+00,  0.0000e+00],
	行 448551: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 448552: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 448553: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan],
	行 448554: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 448555: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan],
	行 448556: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 448557: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 448614: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 448615: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 448616: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 448617: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 448618: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 448619: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 448620: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [nan, nan, nan,  ..., nan, nan, nan]], device='npu:0',
	行 448621: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        dtype=torch.bfloat16)
	行 448622: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 448623: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 448624: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 448625: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 448626: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 448754: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[0, 0, 0,  ..., 0, 0, 0],
	行 448755: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 448756: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 448757: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 448758: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 448759: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 448760: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8)
	行 448761: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp branch C
	行 448807: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 448808: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 448809: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 448810: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 448811: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 448812: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 448813: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [nan, nan, nan,  ..., nan, nan, nan]], device='npu:0',
	行 448814: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        dtype=torch.bfloat16)
	行 448938: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[0, 0, 0,  ..., 0, 0, 0],
	行 448939: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 448940: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 448941: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 448942: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 448943: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 448944: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8)
	行 448960: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 448961: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 448962: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 448963: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 448964: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 448965: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 448966: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [nan, nan, nan,  ..., nan, nan, nan]], device='npu:0',
	行 448967: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        dtype=torch.bfloat16)
	行 448968: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m cam send_ffn_output success ,layer id is 7,ubatch_idx is 0
	行 448976: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m camm2nconnector recv_attn_output success ,layer id is 8, ubatch_idx is 0
	行 449508: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg recv_attn_output success: 8, hidden_states: tensor([[-0.0123, -0.0240,  0.0115,  ...,  0.0066, -0.0332,  0.0513],
	行 449509: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0123, -0.0240,  0.0115,  ...,  0.0066, -0.0332,  0.0513],
	行 449510: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0123, -0.0240,  0.0115,  ...,  0.0066, -0.0332,  0.0513],
	行 449511: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 449512: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 449513: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 449514: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 449515: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 449526: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 449629: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0123, -0.0240,  0.0115,  ...,  0.0066, -0.0332,  0.0513],
	行 449630: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0123, -0.0240,  0.0115,  ...,  0.0066, -0.0332,  0.0513],
	行 449631: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0123, -0.0240,  0.0115,  ...,  0.0066, -0.0332,  0.0513],
	行 449632: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 449633: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 449634: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 449635: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 449636: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 449775: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[ 0.0026,  0.0133, -0.0151,  ..., -0.0393,  0.0082,  0.0199],
	行 449776: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0026,  0.0133, -0.0151,  ..., -0.0393,  0.0082,  0.0199],
	行 449777: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0026,  0.0133, -0.0151,  ..., -0.0393,  0.0082,  0.0199],
	行 449778: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 449779: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 449780: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 449781: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 449782: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 449783: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 449784: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 449785: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 449786: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 449787: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 449845: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[-1, -2,  1,  ...,  1, -3,  4],
	行 449846: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-1, -2,  1,  ...,  1, -3,  4],
	行 449847: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-1, -2,  1,  ...,  1, -3,  4],
	行 449848: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 449849: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 449850: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 449851: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8)
	行 449852: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp branch C
	行 449945: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-0.1191, -0.0034,  0.1328,  ...,  0.2461,  0.1235, -0.0654],
	行 449946: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.1191, -0.0034,  0.1328,  ...,  0.2461,  0.1235, -0.0654],
	行 449947: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.1191, -0.0034,  0.1328,  ...,  0.2461,  0.1235, -0.0654],
	行 449948: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 449949: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 449950: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 449951: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 449952: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 450034: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ -9,   0, -16,  ...,  35, -28, -23],
	行 450035: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ -9,   0, -16,  ...,  35, -28, -23],
	行 450036: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ -9,   0, -16,  ...,  35, -28, -23],
	行 450037: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 450038: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 450039: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 450040: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 450041: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        dtype=torch.int8)
	行 450118: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[ 0.0004,  0.0008,  0.0007,  ..., -0.0029, -0.0042, -0.0037],
	行 450119: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0004,  0.0008,  0.0007,  ..., -0.0029, -0.0042, -0.0037],
	行 450120: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0004,  0.0008,  0.0007,  ..., -0.0029, -0.0042, -0.0037],
	行 450121: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 450122: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 450123: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 450124: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 450125: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 450127: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m cam send_ffn_output success ,layer id is 8,ubatch_idx is 0
	行 450136: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m camm2nconnector recv_attn_output success ,layer id is 9, ubatch_idx is 0
	行 450587: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg recv_attn_output success: 9, hidden_states: tensor([[-0.0133, -0.0234,  0.0107,  ...,  0.0075, -0.0354,  0.0593],
	行 450588: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0133, -0.0234,  0.0107,  ...,  0.0075, -0.0354,  0.0593],
	行 450589: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0133, -0.0234,  0.0107,  ...,  0.0075, -0.0354,  0.0593],
	行 450590: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 450591: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 450592: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 450593: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 450594: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 450611: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 450705: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0133, -0.0234,  0.0107,  ...,  0.0075, -0.0354,  0.0593],
	行 450706: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0133, -0.0234,  0.0107,  ...,  0.0075, -0.0354,  0.0593],
	行 450707: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0133, -0.0234,  0.0107,  ...,  0.0075, -0.0354,  0.0593],
	行 450708: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 450709: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 450710: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 450711: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 450712: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 450838: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0087, -0.0244, -0.0215,  ..., -0.0139,  0.0016,  0.0366],
	行 450839: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0087, -0.0244, -0.0215,  ..., -0.0139,  0.0016,  0.0366],
	行 450840: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0087, -0.0244, -0.0215,  ..., -0.0139,  0.0016,  0.0366],
	行 450841: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 450842: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 450843: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 450844: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 450845: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 450846: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 450847: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 450848: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 450849: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 450850: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 450913: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[-1, -2,  1,  ...,  1, -3,  5],
	行 450914: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-1, -2,  1,  ...,  1, -3,  5],
	行 450915: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-1, -2,  1,  ...,  1, -3,  5],
	行 450916: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 450917: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 450918: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 450919: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8)
	行 450920: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp branch C
	行 451029: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-0.0845, -0.0209,  0.1475,  ..., -0.0405, -0.0461,  0.0112],
	行 451030: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0845, -0.0209,  0.1475,  ..., -0.0405, -0.0461,  0.0112],
	行 451031: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0845, -0.0209,  0.1475,  ..., -0.0405, -0.0461,  0.0112],
	行 451032: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 451033: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 451034: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 451035: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 451036: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 451084: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[-16,   2, -36,  ...,  10,  -8,   0],
	行 451085: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-16,   2, -36,  ...,  10,  -8,   0],
	行 451086: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-16,   2, -36,  ...,  10,  -8,   0],
	行 451087: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 451088: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 451089: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 451090: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 451091: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        dtype=torch.int8)
	行 451136: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[ 0.0038,  0.0008,  0.0035,  ...,  0.0024,  0.0013, -0.0022],
	行 451137: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0038,  0.0008,  0.0035,  ...,  0.0024,  0.0013, -0.0022],
	行 451138: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0038,  0.0008,  0.0035,  ...,  0.0024,  0.0013, -0.0022],
	行 451139: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 451140: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 451141: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 451142: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 451143: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 451165: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m cam send_ffn_output success ,layer id is 9,ubatch_idx is 0
	行 451174: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m camm2nconnector recv_attn_output success ,layer id is 10, ubatch_idx is 0
	行 451671: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg recv_attn_output success: 10, hidden_states: tensor([[ 0.0036,  0.0152, -0.0134,  ..., -0.0464, -0.0023,  0.0107],
	行 451672: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0036,  0.0152, -0.0134,  ..., -0.0464, -0.0023,  0.0107],
	行 451673: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0036,  0.0152, -0.0134,  ..., -0.0464, -0.0023,  0.0107],
	行 451674: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 451675: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 451676: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 451677: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 451678: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 451691: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 451790: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[ 0.0036,  0.0152, -0.0134,  ..., -0.0464, -0.0023,  0.0107],
	行 451791: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0036,  0.0152, -0.0134,  ..., -0.0464, -0.0023,  0.0107],
	行 451792: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0036,  0.0152, -0.0134,  ..., -0.0464, -0.0023,  0.0107],
	行 451793: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 451794: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 451795: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 451796: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 451797: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 451915: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[ 0.0025, -0.0016, -0.0020,  ..., -0.0012,  0.0026, -0.0007],
	行 451916: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0025, -0.0016, -0.0020,  ..., -0.0012,  0.0026, -0.0007],
	行 451917: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0025, -0.0016, -0.0020,  ..., -0.0012,  0.0026, -0.0007],
	行 451918: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 451919: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 451920: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 451921: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 451922: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 451923: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 451924: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 451925: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 451926: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 451927: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 451985: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[  1,   4,  -4,  ..., -13,  -1,   3],
	行 451986: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  1,   4,  -4,  ..., -13,  -1,   3],
	行 451987: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  1,   4,  -4,  ..., -13,  -1,   3],
	行 451988: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 451989: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 451990: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 451991: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 451992: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        dtype=torch.int8)
	行 451993: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp branch C
	行 452048: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 452049: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 452050: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 452051: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 452052: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 452053: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 452054: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)
	行 452110: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[0, 0, 0,  ..., 0, 0, 0],
	行 452111: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 452112: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 452113: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 452114: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 452115: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 452116: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8)
	行 452185: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 452186: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ..., -0.0464, -0.0023,  0.0107],
	行 452187: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0036,  0.0152, -0.0134,  ...,  0.0000,  0.0000,  0.0000],
	行 452188: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 452189: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 452190: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 452191: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 452192: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 452193: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m cam send_ffn_output success ,layer id is 10,ubatch_idx is 0
	行 452221: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m camm2nconnector recv_attn_output success ,layer id is 11, ubatch_idx is 0
	行 452748: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg recv_attn_output success: 11, hidden_states: tensor([[-0.0124, -0.0288,  0.0090,  ...,  0.0099, -0.0369,  0.0649],
	行 452749: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0124, -0.0288,  0.0090,  ...,  0.0099, -0.0369,  0.0649],
	行 452750: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0124, -0.0288,  0.0090,  ...,  0.0099, -0.0369,  0.0649],
	行 452751: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 452752: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 452753: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 452754: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 452755: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 452757: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 452886: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0124, -0.0288,  0.0090,  ...,  0.0099, -0.0369,  0.0649],
	行 452887: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0124, -0.0288,  0.0090,  ...,  0.0099, -0.0369,  0.0649],
	行 452888: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.0124, -0.0288,  0.0090,  ...,  0.0099, -0.0369,  0.0649],
	行 452889: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 452890: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 452891: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 452892: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 452893: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 453002: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[ 0.0154,  0.0469,  0.0259,  ..., -0.0054, -0.0236,  0.0249],
	行 453003: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0154,  0.0469,  0.0259,  ..., -0.0054, -0.0236,  0.0249],
	行 453004: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0154,  0.0469,  0.0259,  ..., -0.0054, -0.0236,  0.0249],
	行 453005: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 453006: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 453007: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 453008: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 453009: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 453010: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 453011: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 453012: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 453013: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 453014: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 453107: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[-1, -2,  1,  ...,  1, -3,  5],
	行 453108: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-1, -2,  1,  ...,  1, -3,  5],
	行 453109: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-1, -2,  1,  ...,  1, -3,  5],
	行 453110: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 453111: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 453112: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 453113: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8)
	行 453121: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp branch C
	行 453211: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-0.1572, -0.0400,  0.0737,  ..., -0.1875,  0.0874,  0.0210],
	行 453212: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.1572, -0.0400,  0.0737,  ..., -0.1875,  0.0874,  0.0210],
	行 453213: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-0.1572, -0.0400,  0.0737,  ..., -0.1875,  0.0874,  0.0210],
	行 453214: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 453215: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 453216: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 453217: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 453218: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 453284: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[-35,  12,  -9,  ..., -33, -21,   1],
	行 453285: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-35,  12,  -9,  ..., -33, -21,   1],
	行 453286: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [-35,  12,  -9,  ..., -33, -21,   1],
	行 453287: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 453288: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 453289: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 453290: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 453291: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        dtype=torch.int8)
	行 453323: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[ 0.0017,  0.0052,  0.0027,  ..., -0.0022, -0.0053,  0.0002],
	行 453324: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0017,  0.0052,  0.0027,  ..., -0.0022, -0.0053,  0.0002],
	行 453325: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [ 0.0017,  0.0052,  0.0027,  ..., -0.0022, -0.0053,  0.0002],
	行 453326: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         ...,
	行 453327: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 453328: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 453329: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 453330: [0;36m(Worker_TP0_EP0 pid=618931)[0;0m        device='npu:0', dtype=torch.bfloat16)