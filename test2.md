F侧dummy_run节点EP0部分日志：
行 545: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m INFO 02-09 17:47:34 [default_loader.py:308] Loading weights took 15.94 seconds
	行 551: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m INFO 02-09 17:47:45 [model_runner_v1.py:2610] Loading model weights took 41.0052 GB
	行 584: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m INFO 02-09 17:47:46 [worker.py:311] FFN worker loop started
	行 591: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m INFO 02-09 17:47:46 [worker.py:326] FFN server loop started in worker
	行 611: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ffn_forward,is_ubatch is False
	行 671: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
	行 908: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg recv_attn_output success: 3, hidden_states: tensor([[ 3.6734e-37, -4.3865e+37, -2.7990e+33,  ..., -2.1954e+27,
	行 909: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m          -4.3417e+31,  6.7653e-27],
	行 910: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 2.4796e-38,  1.8482e-24,  1.8661e-21,  ..., -9.3461e+35,
	行 911: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m          -1.4386e+26, -2.0720e+09],
	行 912: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-8.7069e+21, -1.2913e+20,  3.0141e-17,  ...,  2.2316e-38,
	行 913: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           3.5853e-37, -2.5155e+30],
	行 914: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 915: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 916: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           0.0000e+00,  0.0000e+00],
	行 917: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 918: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           0.0000e+00,  0.0000e+00],
	行 919: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 920: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           0.0000e+00,  0.0000e+00]], device='npu:0', dtype=torch.bfloat16)
	行 998: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 1508: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[ 3.6734e-37, -4.3865e+37, -2.7990e+33,  ..., -2.1954e+27,
	行 1509: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m          -4.3417e+31,  6.7653e-27],
	行 1510: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 2.4796e-38,  1.8482e-24,  1.8661e-21,  ..., -9.3461e+35,
	行 1511: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m          -1.4386e+26, -2.0720e+09],
	行 1512: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-8.7069e+21, -1.2913e+20,  3.0141e-17,  ...,  2.2316e-38,
	行 1513: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           3.5853e-37, -2.5155e+30],
	行 1514: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 1515: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 1516: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           0.0000e+00,  0.0000e+00],
	行 1517: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 1518: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           0.0000e+00,  0.0000e+00],
	行 1519: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 1520: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           0.0000e+00,  0.0000e+00]], device='npu:0', dtype=torch.bfloat16)
	行 1625: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[nan, nan, nan,  ..., nan, nan, nan],
	行 1626: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 1627: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 1628: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 1629: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 1630: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 1631: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)
	行 1632: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 1633: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 1634: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 1635: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 1636: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 1649: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[0, 0, 0,  ..., 0, 0, 0],
	行 1650: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 1651: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 1652: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 1653: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 1654: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 1655: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8)
	行 1656: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp branch C
	行 1665: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 1666: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 1667: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 1668: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 1669: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 1670: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 1671: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)
	行 1707: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[0, 0, 0,  ..., 0, 0, 0],
	行 1708: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 1709: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 1710: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 1711: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 1712: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 1713: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8)
	行 1721: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 1722: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 1723: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 1724: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 1725: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 1726: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 1727: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.]], device='npu:0', dtype=torch.bfloat16)
	行 1735: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m cam send_ffn_output success ,layer id is 3,ubatch_idx is 0
	行 1752: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m camm2nconnector recv_attn_output success ,layer id is 4, ubatch_idx is 0
	行 2362: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg recv_attn_output success: 4, hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 2363: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 2364: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 2365: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 2366: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2367: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2368: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 2369: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 2386: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 2599: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 2600: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 2601: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0005,  0.0088,  0.0181,  ..., -0.0042,  0.0018,  0.0129],
	行 2602: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 2603: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2604: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2605: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 2606: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 2676: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 2677: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 2678: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 2679: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 2680: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2681: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2682: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 2683: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 2684: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 2685: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 2686: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 2687: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 2688: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 2724: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[0, 0, 0,  ..., 0, 0, 0],
	行 2725: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 2726: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 2727: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 2728: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 2729: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 2730: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8)
	行 2731: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp branch C
	行 2750: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 2751: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 2752: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0566,  0.0884,  0.0097,  ..., -0.0078,  0.0205,  0.0132],
	行 2753: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 2754: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2755: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2756: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 2757: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 2782: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ -2, -18,   1,  ...,   1,  -1,   5],
	行 2783: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ -2, -18,   1,  ...,   1,  -1,   5],
	行 2784: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ -2, -18,   1,  ...,   1,  -1,   5],
	行 2785: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 2786: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 2787: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [  0,   0,   0,  ...,   0,   0,   0],
	行 2788: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [  0,   0,   0,  ...,   0,   0,   0]], device='npu:0',
	行 2789: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        dtype=torch.int8)
	行 2800: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[-0.0007,  0.0005, -0.0011,  ..., -0.0014,  0.0011,  0.0005],
	行 2801: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0007,  0.0005, -0.0011,  ..., -0.0014,  0.0011,  0.0005],
	行 2802: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0007,  0.0005, -0.0011,  ..., -0.0014,  0.0011,  0.0005],
	行 2803: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 2804: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 2805: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 2806: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 2807: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 2808: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m cam send_ffn_output success ,layer id is 4,ubatch_idx is 0
	行 2809: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m camm2nconnector recv_attn_output success ,layer id is 5, ubatch_idx is 0
	行 2861: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg recv_attn_output success: 5, hidden_states: tensor([[-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 2862: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 2863: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 2864: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 2865: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2866: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2867: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 2868: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 2869: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 2982: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 2983: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 2984: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0396,  0.1396,  0.0574,  ...,  0.0664,  0.0266, -0.0771],
	行 2985: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 2986: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2987: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 2988: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 2989: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 3108: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[ 0.0337, -0.0189,  0.0189,  ...,  0.0060,  0.0330,  0.0498],
	行 3109: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0337, -0.0189,  0.0189,  ...,  0.0060,  0.0330,  0.0498],
	行 3110: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0337, -0.0189,  0.0189,  ...,  0.0060,  0.0330,  0.0498],
	行 3111: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 3112: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 3113: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 3114: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 3115: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 3116: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 3125: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 3126: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 3127: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 3128: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 3245: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[-2,  8,  3,  ...,  4,  1, -4],
	行 3246: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-2,  8,  3,  ...,  4,  1, -4],
	行 3247: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-2,  8,  3,  ...,  4,  1, -4],
	行 3248: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 3249: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 3250: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 3251: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8)
	行 3252: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp branch C
	行 3357: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[-0.3184, -0.1289, -0.2109,  ...,  0.0742,  0.1592,  0.9648],
	行 3358: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.3184, -0.1289, -0.2109,  ...,  0.0742,  0.1592,  0.9648],
	行 3359: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.3184, -0.1289, -0.2109,  ...,  0.0742,  0.1592,  0.9648],
	行 3360: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 3361: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 3362: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 3363: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 3364: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 3476: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[-4, -3,  0,  ...,  0, -1,  4],
	行 3477: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-4, -3,  0,  ...,  0, -1,  4],
	行 3478: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-4, -3,  0,  ...,  0, -1,  4],
	行 3479: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 3480: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 3481: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 3482: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8)
	行 3531: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[ 1.5287e-33,  2.5230e-32, -2.6792e+36,  ...,  1.4459e-36,
	行 3532: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           1.6339e-36, -2.6792e+36],
	行 3533: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 1.5287e-33,  2.5230e-32, -2.6792e+36,  ...,  1.4459e-36,
	行 3534: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           1.6339e-36, -2.6792e+36],
	行 3535: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 1.5287e-33,  2.5230e-32, -2.6792e+36,  ...,  1.4459e-36,
	行 3536: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           1.6339e-36, -2.6792e+36],
	行 3537: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 3538: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 3539: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m                  nan,         nan],
	行 3540: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 3541: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m                  nan,         nan],
	行 3542: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 3543: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 3544: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m cam send_ffn_output success ,layer id is 5,ubatch_idx is 0
	行 3553: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m camm2nconnector recv_attn_output success ,layer id is 6, ubatch_idx is 0
	行 3918: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg recv_attn_output success: 6, hidden_states: tensor([[-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 3919: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 3920: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 3921: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 3922: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 3923: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 3924: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 3925: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 3942: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 4070: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 4071: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 4072: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0053,  0.0310, -0.0022,  ..., -0.0032,  0.0173,  0.0175],
	行 4073: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 4074: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 4075: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 4076: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 4077: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 4249: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[-0.0143, -0.3828,  0.0806,  ...,  0.2451, -0.3652,  0.2305],
	行 4250: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0143, -0.3828,  0.0806,  ...,  0.2451, -0.3652,  0.2305],
	行 4251: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0143, -0.3828,  0.0806,  ...,  0.2451, -0.3652,  0.2305],
	行 4252: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 4253: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 4254: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 4255: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 4256: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 4258: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 4263: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 4264: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 4265: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 4266: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 4364: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[0, 1, 0,  ..., 0, 1, 1],
	行 4365: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 1, 0,  ..., 0, 1, 1],
	行 4366: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 1, 0,  ..., 0, 1, 1],
	行 4367: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 4368: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 4369: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 4370: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8)
	行 4371: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp branch C
	行 4467: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[ 0.0486,  0.0454,  0.0500,  ..., -0.0012,  0.0693, -0.0396],
	行 4468: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0486,  0.0454,  0.0500,  ..., -0.0012,  0.0693, -0.0396],
	行 4469: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0486,  0.0454,  0.0500,  ..., -0.0012,  0.0693, -0.0396],
	行 4470: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 4471: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 4472: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
	行 4473: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
	行 4474: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 4591: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[ 4, 15, -1,  ...,  0,  9,  8],
	行 4592: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 4, 15, -1,  ...,  0,  9,  8],
	行 4593: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 4, 15, -1,  ...,  0,  9,  8],
	行 4594: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 4595: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 4596: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0],
	行 4597: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0,  0,  0,  ...,  0,  0,  0]], device='npu:0', dtype=torch.int8)
	行 4683: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[-2.8801e-04, -7.7820e-04,  1.6308e-04,  ..., -9.3460e-05,
	行 4684: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           2.6321e-04,  2.4986e-04],
	行 4685: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-2.8801e-04, -7.7820e-04,  1.6308e-04,  ..., -9.3460e-05,
	行 4686: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           2.6321e-04,  2.4986e-04],
	行 4687: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-2.8801e-04, -7.7820e-04,  1.6308e-04,  ..., -9.3460e-05,
	行 4688: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           2.6321e-04,  2.4986e-04],
	行 4689: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 4690: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 4691: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m                  nan,         nan],
	行 4692: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 4693: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m                  nan,         nan],
	行 4694: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 4695: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 4720: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m cam send_ffn_output success ,layer id is 6,ubatch_idx is 0
	行 4749: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m camm2nconnector recv_attn_output success ,layer id is 7, ubatch_idx is 0
	行 5070: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg recv_attn_output success: 7, hidden_states: tensor([[ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 5071: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           0.0000e+00,  0.0000e+00],
	行 5072: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  5.2154e-07,
	行 5073: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           0.0000e+00, -1.7014e+38],
	行 5074: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0000e+00,  0.0000e+00, -7.6294e-06,  ...,  0.0000e+00,
	行 5075: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           0.0000e+00,  0.0000e+00],
	行 5076: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 5077: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 5078: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m                  nan,         nan],
	行 5079: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 5080: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m                  nan,         nan],
	行 5081: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 5082: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 5098: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 5196: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  0.0000e+00,
	行 5197: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           0.0000e+00,  0.0000e+00],
	行 5198: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0000e+00,  0.0000e+00,  0.0000e+00,  ...,  5.2154e-07,
	行 5199: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           0.0000e+00, -1.7014e+38],
	行 5200: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0000e+00,  0.0000e+00, -7.6294e-06,  ...,  0.0000e+00,
	行 5201: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m           0.0000e+00,  0.0000e+00],
	行 5202: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 5203: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 5204: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m                  nan,         nan],
	行 5205: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 5206: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m                  nan,         nan],
	行 5207: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [        nan,         nan,         nan,  ...,         nan,
	行 5208: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m                  nan,         nan]], device='npu:0', dtype=torch.bfloat16)
	行 5312: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 5313: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 5314: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 5315: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 5316: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 5317: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 5318: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [nan, nan, nan,  ..., nan, nan, nan]], device='npu:0',
	行 5319: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        dtype=torch.bfloat16)
	行 5320: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 5321: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 5322: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 5323: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 5324: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp: dynamic_scale is None
	行 5404: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_1: tensor([[0, 0, 0,  ..., 0, 0, 0],
	行 5405: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 5406: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 5407: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 5408: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 5409: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 5410: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8)
	行 5418: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp branch C
	行 5457: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_2: tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 5458: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 5459: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 5460: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 5461: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 5462: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 5463: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [nan, nan, nan,  ..., nan, nan, nan]], device='npu:0',
	行 5464: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        dtype=torch.bfloat16)
	行 5638: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_3: tensor([[0, 0, 0,  ..., 0, 0, 0],
	行 5639: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 5640: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 5641: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 5642: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 5643: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0],
	行 5644: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0, 0, 0,  ..., 0, 0, 0]], device='npu:0', dtype=torch.int8)
	行 5697: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp hidden_states_4: tensor([[0., 0., 0.,  ..., 0., 0., 0.],
	行 5698: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 5699: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [0., 0., 0.,  ..., 0., 0., 0.],
	行 5700: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 5701: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 5702: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [nan, nan, nan,  ..., nan, nan, nan],
	行 5703: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [nan, nan, nan,  ..., nan, nan, nan]], device='npu:0',
	行 5704: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        dtype=torch.bfloat16)
	行 5714: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m cam send_ffn_output success ,layer id is 7,ubatch_idx is 0
	行 5724: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m camm2nconnector recv_attn_output success ,layer id is 8, ubatch_idx is 0
	行 6135: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg recv_attn_output success: 8, hidden_states: tensor([[-0.0123, -0.0240,  0.0115,  ...,  0.0066, -0.0332,  0.0513],
	行 6136: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0123, -0.0240,  0.0115,  ...,  0.0066, -0.0332,  0.0513],
	行 6137: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0123, -0.0240,  0.0115,  ...,  0.0066, -0.0332,  0.0513],
	行 6138: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 6139: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 6140: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 6141: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 6142: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 6151: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute hidden_states.dtype: torch.bfloat16
	行 6328: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute hidden_states: tensor([[-0.0123, -0.0240,  0.0115,  ...,  0.0066, -0.0332,  0.0513],
	行 6329: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0123, -0.0240,  0.0115,  ...,  0.0066, -0.0332,  0.0513],
	行 6330: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [-0.0123, -0.0240,  0.0115,  ...,  0.0066, -0.0332,  0.0513],
	行 6331: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 6332: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 6333: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 6334: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 6335: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 6430: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute shared_out: tensor([[ 0.0026,  0.0133, -0.0151,  ..., -0.0393,  0.0082,  0.0199],
	行 6431: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0026,  0.0133, -0.0151,  ..., -0.0393,  0.0082,  0.0199],
	行 6432: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [ 0.0026,  0.0133, -0.0151,  ..., -0.0393,  0.0082,  0.0199],
	行 6433: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         ...,
	行 6434: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 6435: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan],
	行 6436: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m         [    nan,     nan,     nan,  ...,     nan,     nan,     nan]],
	行 6437: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m        device='npu:0', dtype=torch.bfloat16)
	行 6438: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
	行 6439: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
	行 6440: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg unified_apply_mlp w1: type=<class 'list'>, is_list=True, dtype=torch.int8
	行 6441: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'list'>
	行 6442: [0;36m(Worker_TP0_EP0 pid=599715)[0;0m ttg quant_apply_mlp: dynamic_scale is None
end_ffn_output success ,layer id is 13,ubatch_idx is 0