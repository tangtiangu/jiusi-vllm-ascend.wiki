F侧日志：
(Worker_TP9_EP9 pid=202643) start to ffn profile_run  
(Worker_TP9_EP9 pid=202643) is_ubatch in _dummy_run is True
(Worker_TP9_EP9 pid=202643) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP8_EP8 pid=202638) start to ffn profile_run  
(Worker_TP8_EP8 pid=202638) is_ubatch in _dummy_run is True
(Worker_TP8_EP8 pid=202638) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP11_EP11 pid=202653) start to ffn profile_run  
(Worker_TP11_EP11 pid=202653) is_ubatch in _dummy_run is True
(Worker_TP11_EP11 pid=202653) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP10_EP10 pid=202648) start to ffn profile_run  
(Worker_TP10_EP10 pid=202648) is_ubatch in _dummy_run is True
(Worker_TP10_EP10 pid=202648) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP5_EP5 pid=202623) start to ffn profile_run  
(Worker_TP5_EP5 pid=202623) is_ubatch in _dummy_run is True
(Worker_TP5_EP5 pid=202623) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP12_EP12 pid=202657) start to ffn profile_run  
(Worker_TP12_EP12 pid=202657) is_ubatch in _dummy_run is True
(Worker_TP12_EP12 pid=202657) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP7_EP7 pid=202633) start to ffn profile_run  
(Worker_TP7_EP7 pid=202633) is_ubatch in _dummy_run is True
(Worker_TP7_EP7 pid=202633) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP0_EP0 pid=202602) start to ffn profile_run  
(Worker_TP0_EP0 pid=202602) is_ubatch in _dummy_run is True
(Worker_TP0_EP0 pid=202602) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP13_EP13 pid=202661) start to ffn profile_run  
(Worker_TP13_EP13 pid=202661) is_ubatch in _dummy_run is True
(Worker_TP13_EP13 pid=202661) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP2_EP2 pid=202610) start to ffn profile_run  
(Worker_TP2_EP2 pid=202610) is_ubatch in _dummy_run is True
(Worker_TP2_EP2 pid=202610) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP3_EP3 pid=202614) start to ffn profile_run  
(Worker_TP3_EP3 pid=202614) is_ubatch in _dummy_run is True
(Worker_TP3_EP3 pid=202614) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP4_EP4 pid=202618) start to ffn profile_run  
(Worker_TP4_EP4 pid=202618) is_ubatch in _dummy_run is True
(Worker_TP4_EP4 pid=202618) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP14_EP14 pid=202668) start to ffn profile_run  
(Worker_TP14_EP14 pid=202668) is_ubatch in _dummy_run is True
(Worker_TP14_EP14 pid=202668) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP6_EP6 pid=202628) start to ffn profile_run  
(Worker_TP6_EP6 pid=202628) is_ubatch in _dummy_run is True
(Worker_TP6_EP6 pid=202628) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP15_EP15 pid=202674) start to ffn profile_run  
(Worker_TP15_EP15 pid=202674) is_ubatch in _dummy_run is True
(Worker_TP15_EP15 pid=202674) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP1_EP1 pid=202605) start to ffn profile_run  
(Worker_TP1_EP1 pid=202605) is_ubatch in _dummy_run is True
(Worker_TP1_EP1 pid=202605) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
................(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] WorkerProc hit an exception.
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Traceback (most recent call last):
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     output = func(*args, **kwargs)
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     self.model_runner.profile_run()
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 199, in compute_moe
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 673, in afd_m2n_ffn_compute
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 344, in unified_apply_mlp
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     return quant_apply_mlp(hidden_states=hidden_states,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 174, in quant_apply_mlp
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     hidden_states = torch_npu.npu_grouped_matmul(
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] RuntimeError: Overloaded torch operator invoked from Python failed to match any schema:
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] npu::npu_grouped_matmul() Expected a value of type 'List[Tensor]' for argument 'weight' but instead found type 'list'.
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Position: 1
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Value: [[Parameter containing:
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] tensor([[[-27,   2,  10,  ...,  13, -26,   4],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  1, -39, -16,  ..., -13,  -4, -16],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -4, -22,  10,  ...,  25,  16,   0],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  8,  -6,  -2,  ...,   5,  -2,   1],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 18,  17,  -2,  ...,  -9,   7, -21],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  3,  13, -20,  ..., -50,   4, -16]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[ -3,   0, -35,  ...,   6,   6,  -4],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 16,  -9, -19,  ...,  16,   3,  -7],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 35,   2,   0,  ...,  20, -14,  -8],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  7,  -9,   4,  ...,   6,   1,   1],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  5,  -2,  -3,  ...,  27, -46, -11],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 24, -38,  35,  ..., -12, -12,  25]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[  1, -28, -32,  ..., -16,  16,   6],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-21,  40, -17,  ...,  -1,  39, -12],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-38,  -8,  -1,  ...,  32,  16, -39],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -3, -13,   6,  ...,  13,  13,  -7],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 32,  12,  35,  ..., -10,  -3,   0],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-23, -18, -10,  ...,   3, -42, -64]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[ -1,  18, -13,  ..., -38, -29, -14],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-18,  20,  50,  ...,  -5,  16,  10],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-14, -10,  21,  ..., -16, -11,   1],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -2,   6,   7,  ...,   4,  12,  -1],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  9,  -3,   8,  ...,   9,  -6,  13],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 11, -24,  18,  ..., -40,  19,  37]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[ 10,   9,  -6,  ...,   9, -16,  12],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-20,  13, -16,  ...,  -6,  -1, -13],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -6, -32, -24,  ...,  -3,   3,   2],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -5,  19,   7,  ...,   5,   6,  -3],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 14,  -8, -44,  ..., -17,  13,   3],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-27,  64,   0,  ..., -34,  -2,   2]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[-16,   6,  12,  ...,   5,   8,  13],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-17,  -5,  -2,  ...,  -2, -14, -25],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -7, -15,  11,  ..., -15, -13,   7],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -1,  -5, -28,  ..., -20,   4,   4],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 15,   2, -10,  ..., -11,  -6,  10],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 20,  19,  14,  ..., -40, -26, -18]]], device='npu:15',
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]        dtype=torch.int8)]]
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Declaration: npu::npu_grouped_matmul(Tensor[] x, Tensor[] weight, *, Tensor[]? bias=None, Tensor[]? scale=None, Tensor[]? offset=None, Tensor[]? antiquant_scale=None, Tensor[]? antiquant_offset=None, Tensor[]? per_token_scale=None, Tensor? group_list=None, Tensor[]? activation_input=None, Tensor[]? activation_quant_scale=None, Tensor[]? activation_quant_offset=None, int? split_item=0, int? group_type=None, int? group_list_type=0, int? act_type=0, int[]? tuning_config=None, ScalarType? output_dtype=None) -> Tensor[]
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Cast error details: Unable to cast Python instance of type <class 'list'> to C++ type '?' (#define PYBIND11_DETAILED_ERROR_MESSAGES or compile in debug mode for details)
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] npu::npu_grouped_matmul() Expected a value of type 'List[Tensor]' for argument 'weight' but instead found type 'list'.
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Position: 1
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Value: [[Parameter containing:
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] tensor([[[-27,   2,  10,  ...,  13, -26,   4],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  1, -39, -16,  ..., -13,  -4, -16],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -4, -22,  10,  ...,  25,  16,   0],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  8,  -6,  -2,  ...,   5,  -2,   1],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 18,  17,  -2,  ...,  -9,   7, -21],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  3,  13, -20,  ..., -50,   4, -16]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[ -3,   0, -35,  ...,   6,   6,  -4],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 16,  -9, -19,  ...,  16,   3,  -7],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 35,   2,   0,  ...,  20, -14,  -8],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  7,  -9,   4,  ...,   6,   1,   1],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  5,  -2,  -3,  ...,  27, -46, -11],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 24, -38,  35,  ..., -12, -12,  25]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[  1, -28, -32,  ..., -16,  16,   6],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-21,  40, -17,  ...,  -1,  39, -12],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-38,  -8,  -1,  ...,  32,  16, -39],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -3, -13,   6,  ...,  13,  13,  -7],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 32,  12,  35,  ..., -10,  -3,   0],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-23, -18, -10,  ...,   3, -42, -64]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[ -1,  18, -13,  ..., -38, -29, -14],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-18,  20,  50,  ...,  -5,  16,  10],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-14, -10,  21,  ..., -16, -11,   1],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -2,   6,   7,  ...,   4,  12,  -1],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  9,  -3,   8,  ...,   9,  -6,  13],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 11, -24,  18,  ..., -40,  19,  37]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[ 10,   9,  -6,  ...,   9, -16,  12],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-20,  13, -16,  ...,  -6,  -1, -13],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -6, -32, -24,  ...,  -3,   3,   2],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -5,  19,   7,  ...,   5,   6,  -3],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 14,  -8, -44,  ..., -17,  13,   3],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-27,  64,   0,  ..., -34,  -2,   2]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[-16,   6,  12,  ...,   5,   8,  13],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-17,  -5,  -2,  ...,  -2, -14, -25],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -7, -15,  11,  ..., -15, -13,   7],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -1,  -5, -28,  ..., -20,   4,   4],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 15,   2, -10,  ..., -11,  -6,  10],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 20,  19,  14,  ..., -40, -26, -18]]], device='npu:15',
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]        dtype=torch.int8)]]
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Declaration: npu::npu_grouped_matmul.List(Tensor[] x, Tensor[] weight, *, Tensor[]? bias=None, Tensor[]? scale=None, Tensor[]? offset=None, Tensor[]? antiquant_scale=None, Tensor[]? antiquant_offset=None, Tensor[]? per_token_scale=None, int[]? group_list=None, Tensor[]? activation_input=None, Tensor[]? activation_quant_scale=None, Tensor[]? activation_quant_offset=None, int? split_item=0, int? group_type=None, int? group_list_type=0, int? act_type=0, ScalarType? output_dtype=None) -> Tensor[]
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Cast error details: Unable to cast Python instance of type <class 'list'> to C++ type '?' (#define PYBIND11_DETAILED_ERROR_MESSAGES or compile in debug mode for details)
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Traceback (most recent call last):
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     output = func(*args, **kwargs)
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     self.model_runner.profile_run()
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 199, in compute_moe
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 673, in afd_m2n_ffn_compute
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 344, in unified_apply_mlp
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     return quant_apply_mlp(hidden_states=hidden_states,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 174, in quant_apply_mlp
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     hidden_states = torch_npu.npu_grouped_matmul(
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] RuntimeError: Overloaded torch operator invoked from Python failed to match any schema:
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] npu::npu_grouped_matmul() Expected a value of type 'List[Tensor]' for argument 'weight' but instead found type 'list'.
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Position: 1
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Value: [[Parameter containing:
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] tensor([[[-27,   2,  10,  ...,  13, -26,   4],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  1, -39, -16,  ..., -13,  -4, -16],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -4, -22,  10,  ...,  25,  16,   0],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  8,  -6,  -2,  ...,   5,  -2,   1],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 18,  17,  -2,  ...,  -9,   7, -21],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  3,  13, -20,  ..., -50,   4, -16]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[ -3,   0, -35,  ...,   6,   6,  -4],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 16,  -9, -19,  ...,  16,   3,  -7],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 35,   2,   0,  ...,  20, -14,  -8],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  7,  -9,   4,  ...,   6,   1,   1],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  5,  -2,  -3,  ...,  27, -46, -11],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 24, -38,  35,  ..., -12, -12,  25]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[  1, -28, -32,  ..., -16,  16,   6],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-21,  40, -17,  ...,  -1,  39, -12],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-38,  -8,  -1,  ...,  32,  16, -39],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -3, -13,   6,  ...,  13,  13,  -7],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 32,  12,  35,  ..., -10,  -3,   0],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-23, -18, -10,  ...,   3, -42, -64]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[ -1,  18, -13,  ..., -38, -29, -14],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-18,  20,  50,  ...,  -5,  16,  10],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-14, -10,  21,  ..., -16, -11,   1],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -2,   6,   7,  ...,   4,  12,  -1],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  9,  -3,   8,  ...,   9,  -6,  13],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 11, -24,  18,  ..., -40,  19,  37]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[ 10,   9,  -6,  ...,   9, -16,  12],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-20,  13, -16,  ...,  -6,  -1, -13],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -6, -32, -24,  ...,  -3,   3,   2],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -5,  19,   7,  ...,   5,   6,  -3],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 14,  -8, -44,  ..., -17,  13,   3],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-27,  64,   0,  ..., -34,  -2,   2]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[-16,   6,  12,  ...,   5,   8,  13],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-17,  -5,  -2,  ...,  -2, -14, -25],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -7, -15,  11,  ..., -15, -13,   7],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -1,  -5, -28,  ..., -20,   4,   4],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 15,   2, -10,  ..., -11,  -6,  10],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 20,  19,  14,  ..., -40, -26, -18]]], device='npu:15',
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]        dtype=torch.int8)]]
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Declaration: npu::npu_grouped_matmul(Tensor[] x, Tensor[] weight, *, Tensor[]? bias=None, Tensor[]? scale=None, Tensor[]? offset=None, Tensor[]? antiquant_scale=None, Tensor[]? antiquant_offset=None, Tensor[]? per_token_scale=None, Tensor? group_list=None, Tensor[]? activation_input=None, Tensor[]? activation_quant_scale=None, Tensor[]? activation_quant_offset=None, int? split_item=0, int? group_type=None, int? group_list_type=0, int? act_type=0, int[]? tuning_config=None, ScalarType? output_dtype=None) -> Tensor[]
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Cast error details: Unable to cast Python instance of type <class 'list'> to C++ type '?' (#define PYBIND11_DETAILED_ERROR_MESSAGES or compile in debug mode for details)
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] npu::npu_grouped_matmul() Expected a value of type 'List[Tensor]' for argument 'weight' but instead found type 'list'.
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Position: 1
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Value: [[Parameter containing:
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] tensor([[[-27,   2,  10,  ...,  13, -26,   4],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  1, -39, -16,  ..., -13,  -4, -16],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -4, -22,  10,  ...,  25,  16,   0],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  8,  -6,  -2,  ...,   5,  -2,   1],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 18,  17,  -2,  ...,  -9,   7, -21],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  3,  13, -20,  ..., -50,   4, -16]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[ -3,   0, -35,  ...,   6,   6,  -4],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 16,  -9, -19,  ...,  16,   3,  -7],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 35,   2,   0,  ...,  20, -14,  -8],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  7,  -9,   4,  ...,   6,   1,   1],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  5,  -2,  -3,  ...,  27, -46, -11],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 24, -38,  35,  ..., -12, -12,  25]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[  1, -28, -32,  ..., -16,  16,   6],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-21,  40, -17,  ...,  -1,  39, -12],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-38,  -8,  -1,  ...,  32,  16, -39],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -3, -13,   6,  ...,  13,  13,  -7],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 32,  12,  35,  ..., -10,  -3,   0],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-23, -18, -10,  ...,   3, -42, -64]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[ -1,  18, -13,  ..., -38, -29, -14],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-18,  20,  50,  ...,  -5,  16,  10],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-14, -10,  21,  ..., -16, -11,   1],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -2,   6,   7,  ...,   4,  12,  -1],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [  9,  -3,   8,  ...,   9,  -6,  13],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 11, -24,  18,  ..., -40,  19,  37]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[ 10,   9,  -6,  ...,   9, -16,  12],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-20,  13, -16,  ...,  -6,  -1, -13],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -6, -32, -24,  ...,  -3,   3,   2],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -5,  19,   7,  ...,   5,   6,  -3],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 14,  -8, -44,  ..., -17,  13,   3],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-27,  64,   0,  ..., -34,  -2,   2]],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]         [[-16,   6,  12,  ...,   5,   8,  13],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [-17,  -5,  -2,  ...,  -2, -14, -25],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -7, -15,  11,  ..., -15, -13,   7],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          ...,
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ -1,  -5, -28,  ..., -20,   4,   4],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 15,   2, -10,  ..., -11,  -6,  10],
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]          [ 20,  19,  14,  ..., -40, -26, -18]]], device='npu:15',
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830]        dtype=torch.int8)]]
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Declaration: npu::npu_grouped_matmul.List(Tensor[] x, Tensor[] weight, *, Tensor[]? bias=None, Tensor[]? scale=None, Tensor[]? offset=None, Tensor[]? antiquant_scale=None, Tensor[]? antiquant_offset=None, Tensor[]? per_token_scale=None, int[]? group_list=None, Tensor[]? activation_input=None, Tensor[]? activation_quant_scale=None, Tensor[]? activation_quant_offset=None, int? split_item=0, int? group_type=None, int? group_list_type=0, int? act_type=0, ScalarType? output_dtype=None) -> Tensor[]
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] Cast error details: Unable to cast Python instance of type <class 'list'> to C++ type '?' (#define PYBIND11_DETAILED_ERROR_MESSAGES or compile in debug mode for details)
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
(Worker_TP15_EP15 pid=202674) ERROR 02-05 10:41:40 [multiproc_executor.py:830] 
拉起脚本：
vllm serve /home/c00945949/weight/DeepSeek-V3.1_w8a8mix_mtp/ \
        --host 0.0.0.0 \
        --port 8008 \
        --quantization ascend \
		--data-parallel-size 16 \
        --tensor-parallel-size 1 \
        --seed 1024 \
        --enable-expert-parallel \
        --max-num-seqs 20 \
        --max-model-len 4096 \
        --max-num-batched-tokens 20 \
        --trust-remote-code \
        --no-enable-prefix-caching \
        --gpu-memory-utilization 0.9 \
        --enable-dbo \
        --dbo-prefill-token-threshold 12 \
        --dbo-decode-token-threshold 2 \
        --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
        --afd-config \
        '{
           "afd_connector": "camm2nconnector",
           "afd_role": "attention",
           "num_afd_stages": "2",
           "afd_extra_config": {
             "afd_size": "16A16F"
           },
           "compute_gate_on_attention": "True",
	         "afd_host": "141.61.73.131",
           "afd_port": "29455"
         }' 2>&1 | tee /home/t00791201/log/v13_attn_eager_cam.log
		 
python -m vllm.entrypoints.afd_ffn_server /home/c00945949/weight/DeepSeek-V3.1_w8a8mix_mtp/ \
	--data-parallel-size 1 \
        --tensor-parallel-size 16 \
        --seed 1024 \
        --enable-expert-parallel \
        --quantization ascend \
        --max-num-seqs 20 \
        --max-model-len 4096 \
        --max-num-batched-tokens 20 \
        --trust-remote-code \
        --no-enable-prefix-caching \
        --gpu-memory-utilization 0.9 \
        --enable-dbo \
        --dbo-prefill-token-threshold 12 \
        --dbo-decode-token-threshold 2 \
        --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
        --afd-config \
        '{
           "afd_connector": "camm2nconnector",
           "num_afd_stages": "2",
           "afd_role": "ffn",
           "afd_extra_config": {
             "afd_size": "16A16F"
           },
           "compute_gate_on_attention": "True",
	         "afd_host": "141.61.73.131",
           "afd_port": "29455"
         }' 2>&1 | tee /home/t00791201/log/v13_ffn_eager_cam.log