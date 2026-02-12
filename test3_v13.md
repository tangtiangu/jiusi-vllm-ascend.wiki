F侧处理请求时DP0的部分日志：
行 86082: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
	行 86170: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg recv_attn_output success: 3, hidden_states: tensor([[-1.4572e-03,  1.7014e-03,  1.9989e-03,  ..., -4.3488e-04,
	行 86171: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m          -1.9989e-03, -1.7776e-03],
	行 86172: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-2.5558e-04,  6.3705e-04,  4.8637e-04,  ..., -8.9169e-05,
	行 86173: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m          -3.0327e-04,  3.8528e-04],
	行 86174: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-2.7812e+00,  4.3750e+00,  3.2031e+00,  ...,  2.5938e+00,
	行 86175: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           4.3125e+00, -3.8125e+00],
	行 86176: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 86177: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86178: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m                  nan,         nan],
	行 86179: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86180: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m                  nan,         nan],
	行 86181: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86182: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0], device='npu:0')
	行 86186: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 86310: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-1.4572e-03,  1.7014e-03,  1.9989e-03,  ..., -4.3488e-04,
	行 86311: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m          -1.9989e-03, -1.7776e-03],
	行 86312: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-2.5558e-04,  6.3705e-04,  4.8637e-04,  ..., -8.9169e-05,
	行 86313: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m          -3.0327e-04,  3.8528e-04],
	行 86314: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-2.7812e+00,  4.3750e+00,  3.2031e+00,  ...,  2.5938e+00,
	行 86315: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           4.3125e+00, -3.8125e+00],
	行 86316: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 86317: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86318: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m                  nan,         nan],
	行 86319: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86320: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m                  nan,         nan],
	行 86321: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86322: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 86450: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[ 3.4142e-04,  1.8978e-04,  8.2016e-04,  ..., -7.9155e-05,
	行 86451: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           2.1076e-04,  9.8419e-04],
	行 86452: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 1.8311e-04,  2.8992e-04,  7.3242e-04,  ..., -2.7275e-04,
	行 86453: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           2.0599e-04,  8.4305e-04],
	行 86454: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-1.1426e-01,  1.9531e+00, -3.8438e+00,  ..., -3.5312e+00,
	行 86455: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m          -6.8750e-01, -2.3438e+00],
	行 86456: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 86457: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86458: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m                  nan,         nan],
	行 86459: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86460: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m                  nan,         nan],
	行 86461: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 86462: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 86463: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 86464: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 86465: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 86466: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 86625: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[ 0,  0,  0,  ...,  0,  0,  0],
	行 86626: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 86627: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-3,  4,  3,  ...,  3,  4, -4],
	行 86628: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 86629: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 86630: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 86631: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8), hidden_states_1.dtype: torch.int8pertoken_scale: tensor([0.0945, 0.0965, 0.9803,  ...,    nan,    nan,    nan], device='npu:0')
	行 86632: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp branch C
	行 86722: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp branch C, bias1: [Parameter containing:
	行 86723: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 86724: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 86725: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 86726: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 86727: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 86728: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 86729: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)], bias2: [Parameter containing:
	行 86730: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 86731: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 86732: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 86733: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 86734: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 86735: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 86736: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)]
	行 86808: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp  branch C pertoken_scale: tensor([0.0945, 0.0965, 0.9803,  ...,    nan,    nan,    nan], device='npu:0'), group_list: tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0], device='npu:0')
	行 86929: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[ 0.0108, -0.0205, -0.0349,  ...,  0.0115,  0.0513, -0.0034],
	行 86930: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0124, -0.0223, -0.0374,  ...,  0.0123,  0.0562, -0.0041],
	行 86931: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0454,  0.8086,  0.6836,  ..., -0.1846,  1.9688,  0.8633],
	行 86932: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 86933: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 86934: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 86935: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 86936: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.dtype: torch.bfloat16
	行 87001: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ 0,  0,  8,  ..., -1,  1,  0],
	行 87002: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0,  0,  9,  ..., -1,  1,  0],
	行 87003: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0, -2, -1,  ...,  0, -1, -1],
	行 87004: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 87005: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 87006: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 87007: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 87102: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[ 6.0081e-05,  1.3471e-05, -4.7684e-04,  ..., -8.8882e-04,
	行 87103: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m          -3.7003e-04, -3.1662e-04],
	行 87104: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 5.8174e-05,  5.5790e-05, -3.9291e-04,  ..., -8.5068e-04,
	行 87105: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m          -4.2534e-04, -2.5940e-04],
	行 87106: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-1.7266e+00,  3.8818e-02,  5.5859e-01,  ...,  2.0156e+00,
	行 87107: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           2.5156e+00, -1.3750e+00],
	行 87108: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 87109: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 87110: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m                  nan,         nan],
	行 87111: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 87112: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m                  nan,         nan],
	行 87113: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 87114: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16),  hidden_states.dtype: torch.bfloat16
	行 87220: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg send_ffn_output: 3, hidden_states: tensor([[ 4.9210e-04,  2.2316e-04, -3.7003e-04,  ..., -2.3041e-03,
	行 87221: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m          -7.1335e-04,  1.9073e-04],
	行 87222: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 3.2806e-04,  4.2915e-04, -2.5177e-04,  ..., -2.3956e-03,
	行 87223: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m          -8.5449e-04,  1.9455e-04],
	行 87224: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-4.4375e+00,  2.0469e+00, -2.4375e+00,  ...,  1.5000e+00,
	行 87225: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           5.5938e+00, -5.7812e+00],
	行 87226: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 87227: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 87228: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m                  nan,         nan],
	行 87229: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 87230: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m                  nan,         nan],
	行 87231: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 87232: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168])
	行 87235: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
	行 87260: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m camm2nconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
	行 87792: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg recv_attn_output success: 4, hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 87793: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 87794: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 87795: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 87796: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 87797: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 87798: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 87799: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([  0,   0, 135,   0,   0,   0,   0,   0,   9,   0,   0,   1,   0,   0,
	行 87800: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           0,   0], device='npu:0')
	行 87802: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 87974: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 87975: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 87976: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 87977: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 87978: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 87979: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 87980: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 87981: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 88124: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 88125: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 88126: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 88127: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 88128: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 88129: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 88130: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 88131: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 88132: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 88133: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 88134: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 88135: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 88290: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[0, 0, 0,  ..., 0, 0, 0],
	行 88291: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 88292: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 88293: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 88294: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 88295: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 88296: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8), hidden_states_1.dtype: torch.int8pertoken_scale: tensor([0.0674, 0.0674, 0.0674,  ..., 0.0000, 0.0000, 0.0000], device='npu:0')
	行 88297: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp branch C
	行 88412: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp branch C, bias1: [Parameter containing:
	行 88413: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 88414: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 88415: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 88416: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 88417: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 88418: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 88419: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)], bias2: [Parameter containing:
	行 88420: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 88421: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 88422: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 88423: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 88424: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 88425: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 88426: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)]
	行 88515: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp  branch C pertoken_scale: tensor([0.0674, 0.0674, 0.0674,  ..., 0.0000, 0.0000, 0.0000], device='npu:0'), group_list: tensor([  0,   0, 135,   0,   0,   0,   0,   0,   9,   0,   0,   1,   0,   0,
	行 88516: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           0,   0], device='npu:0')
	行 88724: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 88725: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 88726: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 88727: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 88728: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 88729: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 88730: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 88731: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.dtype: torch.bfloat16
	行 88910: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ -2, -18,   1,  ...,   1,  -1,   5],
	行 88911: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ -2, -18,   1,  ...,   1,  -1,   5],
	行 88912: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ -2, -18,   1,  ...,   1,  -1,   5],
	行 88913: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 88914: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 88915: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 88916: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 88917: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 89052: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[-0.0007,  0.0005, -0.0011,  ..., -0.0014,  0.0011,  0.0005],
	行 89053: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.0007,  0.0005, -0.0011,  ..., -0.0014,  0.0011,  0.0005],
	行 89054: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.0007,  0.0005, -0.0011,  ..., -0.0014,  0.0011,  0.0005],
	行 89055: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 89056: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 89057: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 89058: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 89059: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0', dtype=torch.bfloat16),  hidden_states.dtype: torch.bfloat16
	行 89180: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg send_ffn_output: 4, hidden_states: tensor([[-0.0413,  0.1406,  0.0547,  ...,  0.0630,  0.0293, -0.0757],
	行 89181: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.0413,  0.1406,  0.0547,  ...,  0.0630,  0.0293, -0.0757],
	行 89182: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.0413,  0.1406,  0.0547,  ...,  0.0630,  0.0293, -0.0757],
	行 89183: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 89184: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 89185: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 89186: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 89187: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168])
	行 89188: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m cam send_ffn_output success ,layer id is 4,ubatch_idx is 0
	行 89213: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m camm2nconnector recv_attn_output success ,layer id is 5, ubatch_idx is 0
	行 89531: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg recv_attn_output success: 5, hidden_states: tensor([[-1.6251e-03, -7.6294e-05,  5.6076e-04,  ...,  1.7166e-04,
	行 89532: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           3.2196e-03,  1.5717e-03],
	行 89533: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 2.6398e-03,  4.6692e-03, -3.9978e-03,  ...,  1.1826e-03,
	行 89534: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           5.2185e-03, -9.2773e-03],
	行 89535: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-1.5640e-03,  1.9989e-03,  2.9449e-03,  ...,  1.4842e-05,
	行 89536: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           9.9182e-04,  4.9744e-03],
	行 89537: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 89538: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 89539: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           0.0000e+00,  0.0000e+00],
	行 89540: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 89541: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           0.0000e+00,  0.0000e+00],
	行 89542: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 89543: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           0.0000e+00,  0.0000e+00]], device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([1, 0, 0, 0, 0, 0, 0, 4, 0, 0, 0, 0, 0, 0, 1, 0], device='npu:0')
	行 89547: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 89824: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-1.6251e-03, -7.6294e-05,  5.6076e-04,  ...,  1.7166e-04,
	行 89825: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           3.2196e-03,  1.5717e-03],
	行 89826: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 2.6398e-03,  4.6692e-03, -3.9978e-03,  ...,  1.1826e-03,
	行 89827: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           5.2185e-03, -9.2773e-03],
	行 89828: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-1.5640e-03,  1.9989e-03,  2.9449e-03,  ...,  1.4842e-05,
	行 89829: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           9.9182e-04,  4.9744e-03],
	行 89830: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 89831: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 89832: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           0.0000e+00,  0.0000e+00],
	行 89833: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 89834: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           0.0000e+00,  0.0000e+00],
	行 89835: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 89836: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           0.0000e+00,  0.0000e+00]], device='npu:0', dtype=torch.bfloat16)
	行 90138: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-3.0136e-04, -1.7834e-04, -2.3346e-03,  ...,  3.4332e-04,
	行 90139: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m          -2.3079e-04, -2.0885e-04],
	行 90140: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-3.4523e-04, -1.2493e-04, -2.2888e-03,  ...,  2.8229e-04,
	行 90141: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m          -3.9673e-04, -5.0354e-04],
	行 90142: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-3.0708e-04,  1.2493e-04, -2.1973e-03,  ...,  3.9482e-04,
	行 90143: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m          -2.2221e-04, -8.1539e-05],
	行 90144: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 90145: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 90146: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           0.0000e+00,  0.0000e+00],
	行 90147: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 90148: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           0.0000e+00,  0.0000e+00],
	行 90149: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 90150: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m           0.0000e+00,  0.0000e+00]], device='npu:0', dtype=torch.bfloat16)
	行 90151: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 90152: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 90153: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 90154: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 90441: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[0, 0, 0,  ..., 0, 0, 0],
	行 90442: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 90443: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 90444: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 90445: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 90446: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 90447: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8), hidden_states_1.dtype: torch.int8pertoken_scale: tensor([0.0470, 0.0470, 0.0465,  ..., 0.0000, 0.0000, 0.0000], device='npu:0')
	行 90448: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp branch C
	行 90450: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp branch C, bias1: [Parameter containing:
	行 90451: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 90452: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 90453: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 90454: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 90455: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 90456: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 90457: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)], bias2: [Parameter containing:
	行 90458: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 90459: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 90460: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 90461: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 90462: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 90463: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 90464: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)]
行 171569: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
	行 171592: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg recv_attn_output success: 3, hidden_states: tensor([[-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 171593: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 171594: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 171595: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 171596: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 171597: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 171598: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 171599: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], device='npu:0')
	行 171639: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 171696: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 171697: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 171698: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-2.7812,  4.3750,  3.2031,  ...,  2.5938,  4.3125, -3.8125],
	行 171699: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 171700: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 171701: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 171702: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 171703: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 171868: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.1143,  1.9531, -3.8438,  ..., -3.5312, -0.6875, -2.3438],
	行 171869: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.1143,  1.9531, -3.8438,  ..., -3.5312, -0.6875, -2.3438],
	行 171870: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.1143,  1.9531, -3.8438,  ..., -3.5312, -0.6875, -2.3438],
	行 171871: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 171872: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 171873: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 171874: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 171875: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 171884: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 171885: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 171886: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 171887: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 172016: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[-3,  4,  3,  ...,  3,  4, -4],
	行 172017: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-3,  4,  3,  ...,  3,  4, -4],
	行 172018: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-3,  4,  3,  ...,  3,  4, -4],
	行 172019: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 172020: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 172021: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 172022: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8), hidden_states_1.dtype: torch.int8pertoken_scale: tensor([0.9803, 0.9803, 0.9803,  ..., 0.0000, 0.0000, 0.0000], device='npu:0')
	行 172023: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp branch C
	行 172137: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp branch C, bias1: [Parameter containing:
	行 172138: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 172139: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 172140: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 172141: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 172142: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 172143: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 172144: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)], bias2: [Parameter containing:
	行 172145: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 172146: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 172147: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 172148: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 172149: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 172150: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 172151: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)]
	行 172230: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp  branch C pertoken_scale: tensor([0.9803, 0.9803, 0.9803,  ..., 0.0000, 0.0000, 0.0000], device='npu:0'), group_list: tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], device='npu:0')
	行 172328: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-1.7266,  0.0388,  0.5586,  ...,  0.5430, -0.1641,  0.5703],
	行 172329: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 2.0625,  0.5742,  0.1147,  ..., -0.9141, -0.8359, -0.2578],
	行 172330: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0454,  0.8086,  0.6836,  ..., -0.1846,  1.9688,  0.8633],
	行 172331: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 172332: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 172333: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 172334: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 172335: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.dtype: torch.bfloat16
	行 172397: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ 0,  0,  0,  ...,  0,  0,  2],
	行 172398: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-3,  0,  0,  ...,  0,  0,  0],
	行 172399: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0, -2, -1,  ...,  0, -1, -1],
	行 172400: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 172401: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 172402: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 172403: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8),  hidden_states.dtype: torch.int8
	行 172506: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[-1.7266,  0.0388,  0.5586,  ...,  2.0156,  2.5156, -1.3750],
	行 172507: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-1.7266,  0.0388,  0.5586,  ...,  2.0156,  2.5156, -1.3750],
	行 172508: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-1.7266,  0.0388,  0.5586,  ...,  2.0156,  2.5156, -1.3750],
	行 172509: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 172510: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 172511: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 172512: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 172513: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0', dtype=torch.bfloat16),  hidden_states.dtype: torch.bfloat16
	行 172586: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg send_ffn_output: 3, hidden_states: tensor([[-4.4375,  2.0469, -2.4375,  ...,  1.5000,  5.5938, -5.7812],
	行 172587: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-4.4375,  2.0469, -2.4375,  ...,  1.5000,  5.5938, -5.7812],
	行 172588: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-4.4375,  2.0469, -2.4375,  ...,  1.5000,  5.5938, -5.7812],
	行 172589: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 172590: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 172591: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 172592: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 172593: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168])
	行 172607: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
	行 172629: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m camm2nconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
	行 173247: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg recv_attn_output success: 4, hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 173248: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 173249: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 173250: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 173251: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 173252: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 173253: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 173254: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0', dtype=torch.bfloat16), hidden_states.shape : torch.Size([2560, 7168]), group_list: tensor([ 0,  0, 15,  0,  0,  0,  0,  0,  1,  0,  0,  0,  0,  0,  0,  0],
	行 173255: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0')
	行 173292: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 173414: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 173415: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 173416: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 173417: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 173418: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 173419: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 173420: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 173421: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 173537: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 173538: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 173539: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 173540: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 173541: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 173542: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 173543: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 173544: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 173545: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 173546: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 173547: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 173548: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp: dynamic_scale is None,  hidden_states.dtype: torch.bfloat16
	行 173761: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[0, 0, 0,  ..., 0, 0, 0],
	行 173762: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 173763: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 173764: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         ...,
	行 173765: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 173766: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 173767: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8), hidden_states_1.dtype: torch.int8pertoken_scale: tensor([0.0674, 0.0674, 0.0674,  ..., 0.0000, 0.0000, 0.0000], device='npu:0')
	行 173768: [0;36m(Worker_TP0_EP0 pid=758319)[0;0m ttg quant_apply_mlp branch C
