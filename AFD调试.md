F侧日志：
(Worker_TP1_EP1 pid=19297) INFO 03-06 17:10:19 [worker.py:311] FFN worker loop started
(Worker_TP0_EP0 pid=19294) INFO 03-06 17:10:19 [worker.py:311] FFN worker loop started
(Worker_TP1_EP1 pid=19297) INFO 03-06 17:10:19 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=19294) INFO 03-06 17:10:19 [worker.py:326] FFN server loop started in worker
(Worker_TP0_EP0 pid=19294) ffn_forward,is_ubatch is False
(Worker_TP1_EP1 pid=19297) ffn_forward,is_ubatch is False
(Worker_TP0_EP0 pid=19294) camp2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP1_EP1 pid=19297) camp2pconnector recv_attn_output success ,layer id is 1, ubatch_idx is 0
(Worker_TP0_EP0 pid=19294) ##DEBUG before afd_ffn_compute -----
(Worker_TP1_EP1 pid=19297) ##DEBUG before afd_ffn_compute -----
[rank0]:[W306 17:10:24.412674487 ToKernelNpu.cpp:164] Warning: Device do not support double dtype now, dtype cast replace with fl
oat. (function operator())
[rank1]:[W306 17:10:24.412984141 ToKernelNpu.cpp:164] Warning: Device do not support double dtype now, dtype cast replace with fl
oat. (function operator())
(Worker_TP0_EP0 pid=19294) ##DEBUG## group_ep group_name_afd_moe
(Worker_TP0_EP0 pid=19294) ttg exec unquant_apply_mlp
(Worker_TP0_EP0 pid=19294) ttg start npu_grouped_matmul 1
(Worker_TP0_EP0 pid=19294) ttg npu_swiglu
(Worker_TP0_EP0 pid=19294) ttg start npu_grouped_matmul 2
(Worker_TP0_EP0 pid=19294) mlp_output: shape=torch.Size([320, 2048]), dtype=torch.bfloat16
(Worker_TP0_EP0 pid=19294) topk_ids: shape=torch.Size([20, 8]), dtype=torch.int32, topk_ids: tensor([[ 4, 26, 25, 56, 55, 57, 24,
 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP0_EP0 pid=19294)         [ 4, 26, 25, 56, 55, 57, 24, 13]], device='npu:0', dtype=torch.int32)
(Worker_TP0_EP0 pid=19294) topk_weights: shape=torch.Size([20, 8]), dtype=torch.float32
(Worker_TP0_EP0 pid=19294) x_active_mask: shape=torch.Size([20]), dtype=torch.bool
(Worker_TP0_EP0 pid=19294) assist_info_for_combine: shape=torch.Size([40960]), dtype=torch.int32
(Worker_TP0_EP0 pid=19294) ep_recv_counts: shape=torch.Size([64]), dtype=torch.int32, ep_recv_counts: =tensor([  0,   0,   0,   0
,   0,   0,   0,   0,  20,  40,  40,  40,  40,  40,
(Worker_TP0_EP0 pid=19294)          40,  40,  40,  40,  40,  40,  40,  40,  40,  40,  40,  40,  60,  80,
(Worker_TP0_EP0 pid=19294)          80,  80,  80,  80,  80,  80,  80,  80,  80,  80,  80,  80,  80,  80,
(Worker_TP0_EP0 pid=19294)          80,  80,  80,  80,  80,  80, 100, 120, 140, 160, 180, 200, 200, 200,
(Worker_TP0_EP0 pid=19294)         200, 200, 200, 200, 200, 200, 200, 200], device='npu:0',
(Worker_TP0_EP0 pid=19294)        dtype=torch.int32)
(Worker_TP0_EP0 pid=19294) tp_recv_counts: shape=torch.Size([1]), dtype=torch.int32, tp_recv_counts: =tensor([1043938799], device
='npu:0', dtype=torch.int32)
(Worker_TP0_EP0 pid=19294) expand_scales: shape=torch.Size([320]), dtype=torch.float32
(Worker_TP0_EP0 pid=19294) expand_x:=tensor([[ 0.2168, -0.1309,  0.0591,  ..., -0.0830,  0.1777, -0.3770],
(Worker_TP0_EP0 pid=19294)         [ 0.2168, -0.1309,  0.0591,  ..., -0.0830,  0.1777, -0.3770],
(Worker_TP0_EP0 pid=19294)         [ 0.2168, -0.1309,  0.0591,  ..., -0.0830,  0.1777, -0.3770],
(Worker_TP0_EP0 pid=19294)         ...,
(Worker_TP0_EP0 pid=19294)         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
(Worker_TP0_EP0 pid=19294)         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
(Worker_TP0_EP0 pid=19294)         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
(Worker_TP0_EP0 pid=19294)        device='npu:0', dtype=torch.bfloat16), dtype=torch.bfloat16
(Worker_TP0_EP0 pid=19294) ##DEBUG after afd_ffn_compute -----
(Worker_TP0_EP0 pid=19294) cam send_ffn_output success ,layer id is 1,ubatch_idx is 0
(Worker_TP0_EP0 pid=19294) camp2pconnector recv_attn_output success ,layer id is 2, ubatch_idx is 0
(Worker_TP1_EP1 pid=19297) ##DEBUG## group_ep group_name_afd_moe
(Worker_TP1_EP1 pid=19297) ttg exec unquant_apply_mlp
(Worker_TP1_EP1 pid=19297) ttg start npu_grouped_matmul 1
(Worker_TP1_EP1 pid=19297) ttg npu_swiglu
(Worker_TP1_EP1 pid=19297) ttg start npu_grouped_matmul 2
(Worker_TP1_EP1 pid=19297) mlp_output: shape=torch.Size([320, 2048]), dtype=torch.bfloat16
(Worker_TP1_EP1 pid=19297) topk_ids: shape=torch.Size([20, 8]), dtype=torch.int32, topk_ids: tensor([[ 4, 26, 25, 56, 55, 57, 24,
 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13],
(Worker_TP1_EP1 pid=19297)         [ 4, 26, 25, 56, 55, 57, 24, 13]], device='npu:1', dtype=torch.int32)
(Worker_TP1_EP1 pid=19297) topk_weights: shape=torch.Size([20, 8]), dtype=torch.float32
(Worker_TP1_EP1 pid=19297) x_active_mask: shape=torch.Size([20]), dtype=torch.bool
(Worker_TP1_EP1 pid=19297) assist_info_for_combine: shape=torch.Size([40960]), dtype=torch.int32
(Worker_TP1_EP1 pid=19297) ep_recv_counts: shape=torch.Size([64]), dtype=torch.int32, ep_recv_counts: =tensor([  0,   0,   0,   0
,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
(Worker_TP1_EP1 pid=19297)           0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
(Worker_TP1_EP1 pid=19297)           0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,   0,
(Worker_TP1_EP1 pid=19297)           0,   0,   0,   0,  20,  40,  60,  80, 100, 120, 120, 120, 120, 120,
(Worker_TP1_EP1 pid=19297)         120, 120, 120, 120, 120, 120, 120, 120], device='npu:1',
(Worker_TP1_EP1 pid=19297)        dtype=torch.int32)
(Worker_TP1_EP1 pid=19297) tp_recv_counts: shape=torch.Size([1]), dtype=torch.int32, tp_recv_counts: =tensor([1043938799], device
='npu:1', dtype=torch.int32)
(Worker_TP1_EP1 pid=19297) expand_scales: shape=torch.Size([320]), dtype=torch.float32
(Worker_TP1_EP1 pid=19297) expand_x:=tensor([[ 0.2168, -0.1309,  0.0591,  ..., -0.0830,  0.1777, -0.3770],
(Worker_TP1_EP1 pid=19297)         [ 0.2168, -0.1309,  0.0591,  ..., -0.0830,  0.1777, -0.3770],
(Worker_TP1_EP1 pid=19297)         [ 0.2168, -0.1309,  0.0591,  ..., -0.0830,  0.1777, -0.3770],
(Worker_TP1_EP1 pid=19297)         ...,
(Worker_TP1_EP1 pid=19297)         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
(Worker_TP1_EP1 pid=19297)         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
(Worker_TP1_EP1 pid=19297)         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
(Worker_TP1_EP1 pid=19297)        device='npu:1', dtype=torch.bfloat16), dtype=torch.bfloat16
(Worker_TP1_EP1 pid=19297) ##DEBUG after afd_ffn_compute -----
(Worker_TP1_EP1 pid=19297) cam send_ffn_output success ,layer id is 1,ubatch_idx is 0
(Worker_TP1_EP1 pid=19297) camp2pconnector recv_attn_output success ,layer id is 2, ubatch_idx is 0
(Worker_TP0_EP0 pid=19294) ##DEBUG before afd_ffn_compute -----
(Worker_TP0_EP0 pid=19294) ##DEBUG## group_ep group_name_afd_moe
(Worker_TP0_EP0 pid=19294) ttg exec unquant_apply_mlp
(Worker_TP0_EP0 pid=19294) ttg start npu_grouped_matmul 1
(Worker_TP0_EP0 pid=19294) ttg npu_swiglu
(Worker_TP0_EP0 pid=19294) ttg start npu_grouped_matmul 2
(Worker_TP0_EP0 pid=19294) mlp_output: shape=torch.Size([320, 2048]), dtype=torch.bfloat16
(Worker_TP0_EP0 pid=19294) topk_ids: shape=torch.Size([20, 8]), dtype=torch.int32, topk_ids: tensor([[19,  8, 46, 35, 58, 60, 57,
  0],
(Worker_TP0_EP0 pid=19294)         [19,  8, 46, 35, 58, 60, 57,  0],
(Worker_TP0_EP0 pid=19294)         [19,  8, 46, 35, 58, 60, 57,  0],
(Worker_TP0_EP0 pid=19294)         [19,  8, 46, 35, 58, 60, 57,  0],
(Worker_TP0_EP0 pid=19294)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP0_EP0 pid=19294)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP0_EP0 pid=19294)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP0_EP0 pid=19294)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP0_EP0 pid=19294)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP0_EP0 pid=19294)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP0_EP0 pid=19294)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP0_EP0 pid=19294)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP0_EP0 pid=19294)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP0_EP0 pid=19294)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP0_EP0 pid=19294)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP0_EP0 pid=19294)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP0_EP0 pid=19294)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP0_EP0 pid=19294)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP0_EP0 pid=19294)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP0_EP0 pid=19294)         [46, 19,  8,  0, 38, 51, 57, 62]], device='npu:0', dtype=torch.int32)
(Worker_TP0_EP0 pid=19294) topk_weights: shape=torch.Size([20, 8]), dtype=torch.float32
(Worker_TP0_EP0 pid=19294) x_active_mask: shape=torch.Size([20]), dtype=torch.bool
(Worker_TP0_EP0 pid=19294) assist_info_for_combine: shape=torch.Size([40960]), dtype=torch.int32
(Worker_TP0_EP0 pid=19294) ep_recv_counts: shape=torch.Size([64]), dtype=torch.int32, ep_recv_counts: =tensor([ 20,  40,  40,  40
,  40,  40,  40,  40,  40,  40,  40,  40,  40,  40,
(Worker_TP0_EP0 pid=19294)          40,  40,  60,  80,  80,  80,  80,  80,  80,  80,  80,  80,  80,  80,
(Worker_TP0_EP0 pid=19294)          80,  80,  80,  80,  80,  80,  80,  80,  80,  80, 100, 120, 120, 120,
(Worker_TP0_EP0 pid=19294)         120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120, 120,
(Worker_TP0_EP0 pid=19294)         120, 120, 120, 120, 120, 120, 120, 120], device='npu:0',
(Worker_TP0_EP0 pid=19294)        dtype=torch.int32)
(Worker_TP0_EP0 pid=19294) tp_recv_counts: shape=torch.Size([1]), dtype=torch.int32, tp_recv_counts: =tensor([1045773361], device
='npu:0', dtype=torch.int32)
(Worker_TP0_EP0 pid=19294) expand_scales: shape=torch.Size([320]), dtype=torch.float32
(Worker_TP0_EP0 pid=19294) expand_x:=tensor([[ 0.3359, -0.0342,  0.4141,  ...,  0.0067,  0.0569, -0.5312],
(Worker_TP0_EP0 pid=19294)         [ 0.3359, -0.0342,  0.4141,  ...,  0.0067,  0.0569, -0.5312],
(Worker_TP0_EP0 pid=19294)         [ 0.3359, -0.0342,  0.4141,  ...,  0.0067,  0.0569, -0.5312],
(Worker_TP0_EP0 pid=19294)         ...,
(Worker_TP0_EP0 pid=19294)         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
(Worker_TP0_EP0 pid=19294)         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
(Worker_TP0_EP0 pid=19294)         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
(Worker_TP0_EP0 pid=19294)        device='npu:0', dtype=torch.bfloat16), dtype=torch.bfloat16
(Worker_TP0_EP0 pid=19294) ##DEBUG after afd_ffn_compute -----
(Worker_TP0_EP0 pid=19294) cam send_ffn_output success ,layer id is 2,ubatch_idx is 0
(Worker_TP0_EP0 pid=19294) camp2pconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP1_EP1 pid=19297) ##DEBUG before afd_ffn_compute -----
(Worker_TP1_EP1 pid=19297) ##DEBUG## group_ep group_name_afd_moe
(Worker_TP1_EP1 pid=19297) ttg exec unquant_apply_mlp
(Worker_TP1_EP1 pid=19297) ttg start npu_grouped_matmul 1
(Worker_TP1_EP1 pid=19297) ttg npu_swiglu
(Worker_TP1_EP1 pid=19297) ttg start npu_grouped_matmul 2
(Worker_TP1_EP1 pid=19297) mlp_output: shape=torch.Size([320, 2048]), dtype=torch.bfloat16
(Worker_TP1_EP1 pid=19297) topk_ids: shape=torch.Size([20, 8]), dtype=torch.int32, topk_ids: tensor([[19,  8, 46, 35, 58, 60, 57,
  0],
(Worker_TP1_EP1 pid=19297)         [19,  8, 46, 35, 58, 60, 57,  0],
(Worker_TP1_EP1 pid=19297)         [19,  8, 46, 35, 58, 60, 57,  0],
(Worker_TP1_EP1 pid=19297)         [19,  8, 46, 35, 58, 60, 57,  0],
(Worker_TP1_EP1 pid=19297)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP1_EP1 pid=19297)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP1_EP1 pid=19297)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP1_EP1 pid=19297)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP1_EP1 pid=19297)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP1_EP1 pid=19297)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP1_EP1 pid=19297)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP1_EP1 pid=19297)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP1_EP1 pid=19297)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP1_EP1 pid=19297)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP1_EP1 pid=19297)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP1_EP1 pid=19297)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP1_EP1 pid=19297)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP1_EP1 pid=19297)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP1_EP1 pid=19297)         [46, 19,  8,  0, 38, 51, 57, 62],
(Worker_TP1_EP1 pid=19297)         [46, 19,  8,  0, 38, 51, 57, 62]], device='npu:1', dtype=torch.int32)
(Worker_TP1_EP1 pid=19297) topk_weights: shape=torch.Size([20, 8]), dtype=torch.float32
(Worker_TP1_EP1 pid=19297) x_active_mask: shape=torch.Size([20]), dtype=torch.bool
(Worker_TP1_EP1 pid=19297) assist_info_for_combine: shape=torch.Size([40960]), dtype=torch.int32
(Worker_TP1_EP1 pid=19297) ep_recv_counts: shape=torch.Size([64]), dtype=torch.int32, ep_recv_counts: =tensor([  0,   0,   0,   0
,   0,   0,   4,   8,   8,   8,   8,   8,  24,  40,
(Worker_TP1_EP1 pid=19297)          40,  40,  40,  40,  40,  40,  40,  40,  40,  40,  40,  40,  40,  40,
(Worker_TP1_EP1 pid=19297)          60,  80,  80,  80,  80,  80,  80,  80,  80,  80,  96, 112, 112, 112,
(Worker_TP1_EP1 pid=19297)         112, 112, 112, 112, 112, 112, 112, 112, 132, 152, 156, 160, 160, 160,
(Worker_TP1_EP1 pid=19297)         164, 168, 168, 168, 184, 200, 200, 200], device='npu:1',
(Worker_TP1_EP1 pid=19297)        dtype=torch.int32)
(Worker_TP1_EP1 pid=19297) tp_recv_counts: shape=torch.Size([1]), dtype=torch.int32, tp_recv_counts: =tensor([1016937917], device
='npu:1', dtype=torch.int32)
(Worker_TP1_EP1 pid=19297) expand_scales: shape=torch.Size([320]), dtype=torch.float32
(Worker_TP1_EP1 pid=19297) expand_x:=tensor([[ 0.3359, -0.0342,  0.4141,  ...,  0.0067,  0.0569, -0.5312],
(Worker_TP1_EP1 pid=19297)         [ 0.3359, -0.0342,  0.4141,  ...,  0.0067,  0.0569, -0.5312],
(Worker_TP1_EP1 pid=19297)         [ 0.3359, -0.0342,  0.4141,  ...,  0.0067,  0.0569, -0.5312],
(Worker_TP1_EP1 pid=19297)         ...,
(Worker_TP1_EP1 pid=19297)         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
(Worker_TP1_EP1 pid=19297)         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000],
(Worker_TP1_EP1 pid=19297)         [ 0.0000,  0.0000,  0.0000,  ...,  0.0000,  0.0000,  0.0000]],
(Worker_TP1_EP1 pid=19297)        device='npu:1', dtype=torch.bfloat16), dtype=torch.bfloat16
(Worker_TP1_EP1 pid=19297) ##DEBUG after afd_ffn_compute -----
(Worker_TP1_EP1 pid=19297) cam send_ffn_output success ,layer id is 2,ubatch_idx is 0
(Worker_TP1_EP1 pid=19297) camp2pconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP1_EP1 pid=19297) ##DEBUG before afd_ffn_compute -----
(Worker_TP1_EP1 pid=19297) ##DEBUG## group_ep group_name_afd_moe
(Worker_TP1_EP1 pid=19297) ttg exec unquant_apply_mlp
(Worker_TP1_EP1 pid=19297) ttg start npu_grouped_matmul 1
(Worker_TP1_EP1 pid=19297) ttg npu_swiglu
(Worker_TP1_EP1 pid=19297) ttg start npu_grouped_matmul 2
(Worker_TP1_EP1 pid=19297) mlp_output: shape=torch.Size([320, 2048]), dtype=torch.bfloat16
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320] FFN worker loop error: Error computing FFN: operator():torch_npu/
csrc/aten/common/LocalScalarDenseNpu.cpp:47 NPU function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), err
or code is 507015
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320] [ERROR] 2026-03-06-17:10:30 (PID:19297, Device:1, RankID:-1) ERR0
0100 PTA call acl api failed
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320] [Error]: The aicore execution is abnormal.
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320]         Rectify the fault based on the error information in the a
scend log.
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320] EZ9999: Inner Error!
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320] EZ9999[PID: 19297] 2026-03-06-17:10:30.229.671 (EZ9999):  The err
or from device(chipId:3, dieId:1), serial number is 8, there is an exception of fftsplus aicore error, core id is 2, error code =
 0x800000, dump info: pc start: 0x12c6ec425000, current: 0x12c6ec4279b4, vec error info: 0, mte error info: 0x9e03000057, ifu err
or info: 0xee3a1e399ac0, ccu error info: 0xe4afa00d2f088f15, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00
028c, para base: 0x12c04056a840.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:333]
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320]        The extend info: errcode:(0x800000, 0, 0) errorStr: The DD
R address of the MTE instruction is out of range. fixp_error0 info: 0x3000057, fixp_error1 info: 0x9e, fsmId:0, tslot:2, thread:0
, ctxid:0, blk:17, sublk:0, subErrType:4.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:353]
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320]        Kernel task happen error, retCode=0x26, [aicore exception]
.[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1555]
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320]        AICORE Kernel task happen error, retCode=0x26.[FUNC:GetErr
or][FILE:stream.cc][LINE:1191]
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320]        [AIC_INFO] after execute:args print end[FUNC:GetError][FIL
E:stream.cc][LINE:1191]
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320]        [AIC_INFO] after execute:mixCtx print end[FUNC:GetError][F
ILE:stream.cc][LINE:1191]
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320]        Aicore kernel execute failed, device_id=7, stream_id=286,
report_stream_id=286, task_id=771, flip_num=0, fault kernel_name=GroupedMatmul_0d2d43751f81d7f29646a862147967c9_0, fault kernel i
nfo ext=none, program id=28, hash=13103746113164715197.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320]        rtStreamSynchronizeWithTimeout execute failed, reason=[aic
ore exception][FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320]        synchronize stream with timeout failed, runtime result = 5
07015[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:162]
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320]        Failed to submit task, retCode=0x7150026, device id=7[FUNC
:SyncGetDevMsg][FILE:api_impl.cc][LINE:6236]
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320]        Sync get device msg failed, retCode=0x7150026.[FUNC:GetDev
ErrMsg][FILE:api_impl.cc][LINE:6258]
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320]        rtGetDevMsg execute failed, reason=[aicore exception][FUNC
:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
(Worker_TP1_EP1 pid=19297) ERROR 03-06 17:10:30 [worker.py:320]
(Worker_TP1_EP1 pid=19297) Exception in thread Thread-2 (ffn_worker_loop):
(Worker_TP1_EP1 pid=19297) Traceback (most recent call last):
(Worker_TP1_EP1 pid=19297)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 1
70, in execute_model
(Worker_TP1_EP1 pid=19297)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch)
(Worker_TP1_EP1 pid=19297)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 4
40, in _ffn_forward
(Worker_TP1_EP1 pid=19297)     rank_ffn_output = self._run_ffn_computation(
(Worker_TP1_EP1 pid=19297)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 4
95, in _run_ffn_computation
(Worker_TP1_EP1 pid=19297)     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=19297)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1859, in com
pute_ffn_output
(Worker_TP1_EP1 pid=19297)     hidden_states = self.model.compute_ffn_output(
(Worker_TP1_EP1 pid=19297)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1687, in com
pute_ffn_output
(Worker_TP1_EP1 pid=19297)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP1_EP1 pid=19297)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1439, in com
pute_ffn_output
(Worker_TP1_EP1 pid=19297)     hidden_states = self.mlp.afd_forward(
(Worker_TP1_EP1 pid=19297)                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_
forward
(Worker_TP1_EP1 pid=19297)     fused_moe_out = afd_connector.compute_moe(
(Worker_TP1_EP1 pid=19297)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 2
23, in compute_moe
(Worker_TP1_EP1 pid=19297)     return experts.afd_m2n_ffn_compute(
(Worker_TP1_EP1 pid=19297)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 758, in
afd_m2n_ffn_compute
(Worker_TP1_EP1 pid=19297)     mlp_output = self.fused_experts1(
(Worker_TP1_EP1 pid=19297)                  ^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 692, in
fused_experts1
(Worker_TP1_EP1 pid=19297)     print(f"topk_ids: shape={topk_ids.shape}, dtype={topk_ids.dtype}, topk_ids: {topk_ids}")
(Worker_TP1_EP1 pid=19297)           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor.py", line 1130, in __forma
t__
(Worker_TP1_EP1 pid=19297)     return object.__format__(self, format_spec)
(Worker_TP1_EP1 pid=19297)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor.py", line 590, in __repr__
(Worker_TP1_EP1 pid=19297)     return torch._tensor_str._str(self, tensor_contents=tensor_contents)
(Worker_TP1_EP1 pid=19297)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py", line 726, in _str
(Worker_TP1_EP1 pid=19297)     return _str_intern(self, tensor_contents=tensor_contents)
(Worker_TP1_EP1 pid=19297)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py", line 647, in _str
_intern
(Worker_TP1_EP1 pid=19297)     tensor_str = _tensor_str(self, indent)
(Worker_TP1_EP1 pid=19297)                  ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py", line 379, in _ten
sor_str
(Worker_TP1_EP1 pid=19297)     formatter = _Formatter(get_summarized_data(self) if summarize else self)
(Worker_TP1_EP1 pid=19297)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py", line 142, in __in
it__
(Worker_TP1_EP1 pid=19297)     value_str = f"{value}"
(Worker_TP1_EP1 pid=19297)                 ^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor.py", line 1129, in __forma
t__
(Worker_TP1_EP1 pid=19297)     return self.detach().item().__format__(format_spec)
(Worker_TP1_EP1 pid=19297)            ^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297) RuntimeError: operator():torch_npu/csrc/aten/common/LocalScalarDenseNpu.cpp:47 NPU function error: c10
_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507015
(Worker_TP1_EP1 pid=19297) [ERROR] 2026-03-06-17:10:30 (PID:19297, Device:1, RankID:-1) ERR00100 PTA call acl api failed
(Worker_TP1_EP1 pid=19297) [Error]: The aicore execution is abnormal.
(Worker_TP1_EP1 pid=19297)         Rectify the fault based on the error information in the ascend log.
(Worker_TP1_EP1 pid=19297) EZ9999: Inner Error!
(Worker_TP1_EP1 pid=19297) EZ9999[PID: 19297] 2026-03-06-17:10:30.229.671 (EZ9999):  The error from device(chipId:3, dieId:1), se
rial number is 8, there is an exception of fftsplus aicore error, core id is 2, error code = 0x800000, dump info: pc start: 0x12c
6ec425000, current: 0x12c6ec4279b4, vec error info: 0, mte error info: 0x9e03000057, ifu error info: 0xee3a1e399ac0, ccu error in
fo: 0xe4afa00d2f088f15, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c04056a840.[FUNC
:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:333]
(Worker_TP1_EP1 pid=19297)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=19297)        The extend info: errcode:(0x800000, 0, 0) errorStr: The DDR address of the MTE instruction is o
ut of range. fixp_error0 info: 0x3000057, fixp_error1 info: 0x9e, fsmId:0, tslot:2, thread:0, ctxid:0, blk:17, sublk:0, subErrTyp
e:4.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:353]
(Worker_TP1_EP1 pid=19297)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_
kernel_task.cc][LINE:1555]
(Worker_TP1_EP1 pid=19297)        AICORE Kernel task happen error, retCode=0x26.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP1_EP1 pid=19297)        [AIC_INFO] after execute:args print end[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP1_EP1 pid=19297)        [AIC_INFO] after execute:mixCtx print end[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP1_EP1 pid=19297)        Aicore kernel execute failed, device_id=7, stream_id=286, report_stream_id=286, task_id=771, fl
ip_num=0, fault kernel_name=GroupedMatmul_0d2d43751f81d7f29646a862147967c9_0, fault kernel info ext=none, program id=28, hash=131
03746113164715197.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP1_EP1 pid=19297)        rtStreamSynchronizeWithTimeout execute failed, reason=[aicore exception][FUNC:FuncErrorReason][
FILE:error_message_manage.cc][LINE:53]
(Worker_TP1_EP1 pid=19297)        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCallError][FILE:log_
inner.cpp][LINE:162]
(Worker_TP1_EP1 pid=19297)        Failed to submit task, retCode=0x7150026, device id=7[FUNC:SyncGetDevMsg][FILE:api_impl.cc][LIN
E:6236]
(Worker_TP1_EP1 pid=19297)        Sync get device msg failed, retCode=0x7150026.[FUNC:GetDevErrMsg][FILE:api_impl.cc][LINE:6258]
(Worker_TP1_EP1 pid=19297)        rtGetDevMsg execute failed, reason=[aicore exception][FUNC:FuncErrorReason][FILE:error_message_
manage.cc][LINE:53]
(Worker_TP1_EP1 pid=19297)
(Worker_TP1_EP1 pid=19297)
(Worker_TP1_EP1 pid=19297) The above exception was the direct cause of the following exception:
(Worker_TP1_EP1 pid=19297)
(Worker_TP1_EP1 pid=19297) Traceback (most recent call last):
(Worker_TP1_EP1 pid=19297)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP1_EP1 pid=19297)     self.run()
(Worker_TP1_EP1 pid=19297)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 982, in run
(Worker_TP1_EP1 pid=19297)     self._target(*self._args, **self._kwargs)
(Worker_TP1_EP1 pid=19297)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 318, in ffn_worker
_loop
(Worker_TP1_EP1 pid=19297)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP1_EP1 pid=19297)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, i
n decorate_context
(Worker_TP1_EP1 pid=19297)     return func(*args, **kwargs)
(Worker_TP1_EP1 pid=19297)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=19297)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 1
73, in execute_model
(Worker_TP1_EP1 pid=19297)     raise ValueError(
(Worker_TP1_EP1 pid=19297) ValueError: Error computing FFN: operator():torch_npu/csrc/aten/common/LocalScalarDenseNpu.cpp:47 NPU
function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507015
(Worker_TP1_EP1 pid=19297) [ERROR] 2026-03-06-17:10:30 (PID:19297, Device:1, RankID:-1) ERR00100 PTA call acl api failed
(Worker_TP1_EP1 pid=19297) [Error]: The aicore execution is abnormal.
(Worker_TP1_EP1 pid=19297)         Rectify the fault based on the error information in the ascend log.
(Worker_TP1_EP1 pid=19297) EZ9999: Inner Error!
(Worker_TP1_EP1 pid=19297) EZ9999[PID: 19297] 2026-03-06-17:10:30.229.671 (EZ9999):  The error from device(chipId:3, dieId:1), se
rial number is 8, there is an exception of fftsplus aicore error, core id is 2, error code = 0x800000, dump info: pc start: 0x12c
6ec425000, current: 0x12c6ec4279b4, vec error info: 0, mte error info: 0x9e03000057, ifu error info: 0xee3a1e399ac0, ccu error in
fo: 0xe4afa00d2f088f15, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c04056a840.[FUNC
:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:333]
(Worker_TP1_EP1 pid=19297)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=19297)        The extend info: errcode:(0x800000, 0, 0) errorStr: The DDR address of the MTE instruction is o
ut of range. fixp_error0 info: 0x3000057, fixp_error1 info: 0x9e, fsmId:0, tslot:2, thread:0, ctxid:0, blk:17, sublk:0, subErrTyp
e:4.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:353]
(Worker_TP1_EP1 pid=19297)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_
kernel_task.cc][LINE:1555]
(Worker_TP1_EP1 pid=19297)        AICORE Kernel task happen error, retCode=0x26.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP1_EP1 pid=19297)        [AIC_INFO] after execute:args print end[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP1_EP1 pid=19297)        [AIC_INFO] after execute:mixCtx print end[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP1_EP1 pid=19297)        Aicore kernel execute failed, device_id=7, stream_id=286, report_stream_id=286, task_id=771, fl
ip_num=0, fault kernel_name=GroupedMatmul_0d2d43751f81d7f29646a862147967c9_0, fault kernel info ext=none, program id=28, hash=131
03746113164715197.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP1_EP1 pid=19297)        rtStreamSynchronizeWithTimeout execute failed, reason=[aicore exception][FUNC:FuncErrorReason][
FILE:error_message_manage.cc][LINE:53]
(Worker_TP1_EP1 pid=19297)        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCallError][FILE:log_
inner.cpp][LINE:162]
(Worker_TP1_EP1 pid=19297)        Failed to submit task, retCode=0x7150026, device id=7[FUNC:SyncGetDevMsg][FILE:api_impl.cc][LIN
E:6236]
(Worker_TP1_EP1 pid=19297)        Sync get device msg failed, retCode=0x7150026.[FUNC:GetDevErrMsg][FILE:api_impl.cc][LINE:6258]
(Worker_TP1_EP1 pid=19297)        rtGetDevMsg execute failed, reason=[aicore exception][FUNC:FuncErrorReason][FILE:error_message_
manage.cc][LINE:53]
(Worker_TP1_EP1 pid=19297)
(Worker_TP0_EP0 pid=19294) ##DEBUG before afd_ffn_compute -----
(Worker_TP0_EP0 pid=19294) ##DEBUG## group_ep group_name_afd_moe
(Worker_TP0_EP0 pid=19294) ttg exec unquant_apply_mlp
(Worker_TP0_EP0 pid=19294) ttg start npu_grouped_matmul 1
(Worker_TP0_EP0 pid=19294) ttg npu_swiglu
(Worker_TP0_EP0 pid=19294) ttg start npu_grouped_matmul 2
(Worker_TP0_EP0 pid=19294) mlp_output: shape=torch.Size([320, 2048]), dtype=torch.bfloat16
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320] FFN worker loop error: Error computing FFN: operator():torch_npu/
csrc/aten/common/LocalScalarDenseNpu.cpp:47 NPU function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), err
or code is 507015
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320] [ERROR] 2026-03-06-17:10:30 (PID:19294, Device:0, RankID:-1) ERR0
0100 PTA call acl api failed
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320] [Error]: The aicore execution is abnormal.
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320]         Rectify the fault based on the error information in the a
scend log.
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320] EZ9999: Inner Error!
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320] EZ9999[PID: 19294] 2026-03-06-17:10:30.494.131 (EZ9999):  The err
or from device(chipId:3, dieId:0), serial number is 8, there is an exception of fftsplus aicore error, core id is 0, error code =
 0x800000, dump info: pc start: 0x12c6ec425000, current: 0x12c6ec4279b4, vec error info: 0, mte error info: 0x9e03000057, ifu err
or info: 0x2962b5000880, ccu error info: 0x1217fdf20d824d67, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00
028c, para base: 0x12c04056a840.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:333]
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320]        The extend info: errcode:(0x800000, 0, 0) errorStr: The DD
R address of the MTE instruction is out of range. fixp_error0 info: 0x3000057, fixp_error1 info: 0x9e, fsmId:0, tslot:1, thread:0
, ctxid:0, blk:21, sublk:0, subErrType:4.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:353]
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320]        Kernel task happen error, retCode=0x26, [aicore exception]
.[FUNC:PreCheckTaskErr][FILE:davinci_kernel_task.cc][LINE:1555]
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320]        AICORE Kernel task happen error, retCode=0x26.[FUNC:GetErr
or][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320]        [AIC_INFO] after execute:args print end[FUNC:GetError][FIL
E:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320]        [AIC_INFO] after execute:mixCtx print end[FUNC:GetError][F
ILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320]        Aicore kernel execute failed, device_id=6, stream_id=286,
report_stream_id=286, task_id=771, flip_num=0, fault kernel_name=GroupedMatmul_0d2d43751f81d7f29646a862147967c9_0, fault kernel i
nfo ext=none, program id=28, hash=13103746113164715197.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320]        rtStreamSynchronizeWithTimeout execute failed, reason=[aic
ore exception][FUNC:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320]        synchronize stream with timeout failed, runtime result = 5
07015[FUNC:ReportCallError][FILE:log_inner.cpp][LINE:162]
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320]        Failed to submit task, retCode=0x7150026, device id=6[FUNC
:SyncGetDevMsg][FILE:api_impl.cc][LINE:6236]
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320]        Sync get device msg failed, retCode=0x7150026.[FUNC:GetDev
ErrMsg][FILE:api_impl.cc][LINE:6258]
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320]        rtGetDevMsg execute failed, reason=[aicore exception][FUNC
:FuncErrorReason][FILE:error_message_manage.cc][LINE:53]
(Worker_TP0_EP0 pid=19294) ERROR 03-06 17:10:30 [worker.py:320]
(Worker_TP0_EP0 pid=19294) Exception in thread Thread-2 (ffn_worker_loop):
(Worker_TP0_EP0 pid=19294) Traceback (most recent call last):
(Worker_TP0_EP0 pid=19294)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 1
70, in execute_model
(Worker_TP0_EP0 pid=19294)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch)
(Worker_TP0_EP0 pid=19294)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 4
40, in _ffn_forward
(Worker_TP0_EP0 pid=19294)     rank_ffn_output = self._run_ffn_computation(
(Worker_TP0_EP0 pid=19294)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 4
95, in _run_ffn_computation
(Worker_TP0_EP0 pid=19294)     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=19294)                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1859, in com
pute_ffn_output
(Worker_TP0_EP0 pid=19294)     hidden_states = self.model.compute_ffn_output(
(Worker_TP0_EP0 pid=19294)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1687, in com
pute_ffn_output
(Worker_TP0_EP0 pid=19294)     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP0_EP0 pid=19294)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1439, in com
pute_ffn_output
(Worker_TP0_EP0 pid=19294)     hidden_states = self.mlp.afd_forward(
(Worker_TP0_EP0 pid=19294)                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_
forward
(Worker_TP0_EP0 pid=19294)     fused_moe_out = afd_connector.compute_moe(
(Worker_TP0_EP0 pid=19294)                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConnector.py", line 2
23, in compute_moe
(Worker_TP0_EP0 pid=19294)     return experts.afd_m2n_ffn_compute(
(Worker_TP0_EP0 pid=19294)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 758, in
afd_m2n_ffn_compute
(Worker_TP0_EP0 pid=19294)     mlp_output = self.fused_experts1(
(Worker_TP0_EP0 pid=19294)                  ^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 692, in
fused_experts1
(Worker_TP0_EP0 pid=19294)     print(f"topk_ids: shape={topk_ids.shape}, dtype={topk_ids.dtype}, topk_ids: {topk_ids}")
(Worker_TP0_EP0 pid=19294)           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor.py", line 1130, in __forma
t__
(Worker_TP0_EP0 pid=19294)     return object.__format__(self, format_spec)
(Worker_TP0_EP0 pid=19294)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor.py", line 590, in __repr__
(Worker_TP0_EP0 pid=19294)     return torch._tensor_str._str(self, tensor_contents=tensor_contents)
(Worker_TP0_EP0 pid=19294)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py", line 726, in _str
(Worker_TP0_EP0 pid=19294)     return _str_intern(self, tensor_contents=tensor_contents)
(Worker_TP0_EP0 pid=19294)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py", line 647, in _str
_intern
(Worker_TP0_EP0 pid=19294)     tensor_str = _tensor_str(self, indent)
(Worker_TP0_EP0 pid=19294)                  ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py", line 379, in _ten
sor_str
(Worker_TP0_EP0 pid=19294)     formatter = _Formatter(get_summarized_data(self) if summarize else self)
(Worker_TP0_EP0 pid=19294)                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor_str.py", line 142, in __in
it__
(Worker_TP0_EP0 pid=19294)     value_str = f"{value}"
(Worker_TP0_EP0 pid=19294)                 ^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_tensor.py", line 1129, in __forma
t__
(Worker_TP0_EP0 pid=19294)     return self.detach().item().__format__(format_spec)
(Worker_TP0_EP0 pid=19294)            ^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294) RuntimeError: operator():torch_npu/csrc/aten/common/LocalScalarDenseNpu.cpp:47 NPU function error: c10
_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507015
(Worker_TP0_EP0 pid=19294) [ERROR] 2026-03-06-17:10:30 (PID:19294, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(Worker_TP0_EP0 pid=19294) [Error]: The aicore execution is abnormal.
(Worker_TP0_EP0 pid=19294)         Rectify the fault based on the error information in the ascend log.
(Worker_TP0_EP0 pid=19294) EZ9999: Inner Error!
(Worker_TP0_EP0 pid=19294) EZ9999[PID: 19294] 2026-03-06-17:10:30.494.131 (EZ9999):  The error from device(chipId:3, dieId:0), se
rial number is 8, there is an exception of fftsplus aicore error, core id is 0, error code = 0x800000, dump info: pc start: 0x12c
6ec425000, current: 0x12c6ec4279b4, vec error info: 0, mte error info: 0x9e03000057, ifu error info: 0x2962b5000880, ccu error in
fo: 0x1217fdf20d824d67, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c04056a840.[FUNC
:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:333]
(Worker_TP0_EP0 pid=19294)         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=19294)        The extend info: errcode:(0x800000, 0, 0) errorStr: The DDR address of the MTE instruction is o
ut of range. fixp_error0 info: 0x3000057, fixp_error1 info: 0x9e, fsmId:0, tslot:1, thread:0, ctxid:0, blk:21, sublk:0, subErrTyp
e:4.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:353]
(Worker_TP0_EP0 pid=19294)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_
kernel_task.cc][LINE:1555]
(Worker_TP0_EP0 pid=19294)        AICORE Kernel task happen error, retCode=0x26.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=19294)        [AIC_INFO] after execute:args print end[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=19294)        [AIC_INFO] after execute:mixCtx print end[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=19294)        Aicore kernel execute failed, device_id=6, stream_id=286, report_stream_id=286, task_id=771, fl
ip_num=0, fault kernel_name=GroupedMatmul_0d2d43751f81d7f29646a862147967c9_0, fault kernel info ext=none, program id=28, hash=131
03746113164715197.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=19294)        rtStreamSynchronizeWithTimeout execute failed, reason=[aicore exception][FUNC:FuncErrorReason][
FILE:error_message_manage.cc][LINE:53]
(Worker_TP0_EP0 pid=19294)        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCallError][FILE:log_
inner.cpp][LINE:162]
(Worker_TP0_EP0 pid=19294)        Failed to submit task, retCode=0x7150026, device id=6[FUNC:SyncGetDevMsg][FILE:api_impl.cc][LIN
E:6236]
(Worker_TP0_EP0 pid=19294)        Sync get device msg failed, retCode=0x7150026.[FUNC:GetDevErrMsg][FILE:api_impl.cc][LINE:6258]
(Worker_TP0_EP0 pid=19294)        rtGetDevMsg execute failed, reason=[aicore exception][FUNC:FuncErrorReason][FILE:error_message_
manage.cc][LINE:53]
(Worker_TP0_EP0 pid=19294)
(Worker_TP0_EP0 pid=19294)
(Worker_TP0_EP0 pid=19294) The above exception was the direct cause of the following exception:
(Worker_TP0_EP0 pid=19294)
(Worker_TP0_EP0 pid=19294) Traceback (most recent call last):
(Worker_TP0_EP0 pid=19294)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(Worker_TP0_EP0 pid=19294)     self.run()
(Worker_TP0_EP0 pid=19294)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 982, in run
(Worker_TP0_EP0 pid=19294)     self._target(*self._args, **self._kwargs)
(Worker_TP0_EP0 pid=19294)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 318, in ffn_worker
_loop
(Worker_TP0_EP0 pid=19294)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP0_EP0 pid=19294)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, i
n decorate_context
(Worker_TP0_EP0 pid=19294)     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=19294)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=19294)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 1
73, in execute_model
(Worker_TP0_EP0 pid=19294)     raise ValueError(
(Worker_TP0_EP0 pid=19294) ValueError: Error computing FFN: operator():torch_npu/csrc/aten/common/LocalScalarDenseNpu.cpp:47 NPU
function error: c10_npu::acl::AclrtSynchronizeStreamWithTimeout(copy_stream), error code is 507015
(Worker_TP0_EP0 pid=19294) [ERROR] 2026-03-06-17:10:30 (PID:19294, Device:0, RankID:-1) ERR00100 PTA call acl api failed
(Worker_TP0_EP0 pid=19294) [Error]: The aicore execution is abnormal.
(Worker_TP0_EP0 pid=19294)         Rectify the fault based on the error information in the ascend log.
(Worker_TP0_EP0 pid=19294) EZ9999: Inner Error!
(Worker_TP0_EP0 pid=19294) EZ9999[PID: 19294] 2026-03-06-17:10:30.494.131 (EZ9999):  The error from device(chipId:3, dieId:0), se
rial number is 8, there is an exception of fftsplus aicore error, core id is 0, error code = 0x800000, dump info: pc start: 0x12c
6ec425000, current: 0x12c6ec4279b4, vec error info: 0, mte error info: 0x9e03000057, ifu error info: 0x2962b5000880, ccu error in
fo: 0x1217fdf20d824d67, cube error info: 0, biu error info: 0, aic error mask: 0x6500020bd00028c, para base: 0x12c04056a840.[FUNC
:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:333]
(Worker_TP0_EP0 pid=19294)         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=19294)        The extend info: errcode:(0x800000, 0, 0) errorStr: The DDR address of the MTE instruction is o
ut of range. fixp_error0 info: 0x3000057, fixp_error1 info: 0x9e, fsmId:0, tslot:1, thread:0, ctxid:0, blk:21, sublk:0, subErrTyp
e:4.[FUNC:ProcessStarsCoreErrorInfo][FILE:device_error_core_proc.cc][LINE:353]
(Worker_TP0_EP0 pid=19294)        Kernel task happen error, retCode=0x26, [aicore exception].[FUNC:PreCheckTaskErr][FILE:davinci_
kernel_task.cc][LINE:1555]
(Worker_TP0_EP0 pid=19294)        AICORE Kernel task happen error, retCode=0x26.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=19294)        [AIC_INFO] after execute:args print end[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=19294)        [AIC_INFO] after execute:mixCtx print end[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=19294)        Aicore kernel execute failed, device_id=6, stream_id=286, report_stream_id=286, task_id=771, fl
ip_num=0, fault kernel_name=GroupedMatmul_0d2d43751f81d7f29646a862147967c9_0, fault kernel info ext=none, program id=28, hash=131
03746113164715197.[FUNC:GetError][FILE:stream.cc][LINE:1191]
(Worker_TP0_EP0 pid=19294)        rtStreamSynchronizeWithTimeout execute failed, reason=[aicore exception][FUNC:FuncErrorReason][
FILE:error_message_manage.cc][LINE:53]
(Worker_TP0_EP0 pid=19294)        synchronize stream with timeout failed, runtime result = 507015[FUNC:ReportCallError][FILE:log_
inner.cpp][LINE:162]
(Worker_TP0_EP0 pid=19294)        Failed to submit task, retCode=0x7150026, device id=6[FUNC:SyncGetDevMsg][FILE:api_impl.cc][LIN
E:6236]
(Worker_TP0_EP0 pid=19294)        Sync get device msg failed, retCode=0x7150026.[FUNC:GetDevErrMsg][FILE:api_impl.cc][LINE:6258]
(Worker_TP0_EP0 pid=19294)        rtGetDevMsg execute failed, reason=[aicore exception][FUNC:FuncErrorReason][FILE:error_message_
manage.cc][LINE:53]

启动命令：
ASCEND_RT_VISIBLE_DEVICES=4,5 vllm serve /home/ttg/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --enforce-eager \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"camp2pconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=6,7 python -m vllm.entrypoints.afd_ffn_server /home/ttg/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
    --afd-config '{"afd_connector":"camp2pconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_ffn_eager_cam.log