F侧日志：
(Worker_TP13_EP13 pid=161027) start to ffn profile_run  
(Worker_TP13_EP13 pid=161027) is_ubatch in _dummy_run is True
(Worker_TP13_EP13 pid=161027) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP5_EP5 pid=160987) start to ffn profile_run  
(Worker_TP5_EP5 pid=160987) is_ubatch in _dummy_run is True
(Worker_TP5_EP5 pid=160987) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP15_EP15 pid=161039) start to ffn profile_run  
(Worker_TP15_EP15 pid=161039) is_ubatch in _dummy_run is True
(Worker_TP15_EP15 pid=161039) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP0_EP0 pid=160966) start to ffn profile_run  
(Worker_TP0_EP0 pid=160966) is_ubatch in _dummy_run is True
(Worker_TP0_EP0 pid=160966) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP12_EP12 pid=161022) start to ffn profile_run  
(Worker_TP12_EP12 pid=161022) is_ubatch in _dummy_run is True
(Worker_TP12_EP12 pid=161022) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP10_EP10 pid=161012) start to ffn profile_run  
(Worker_TP10_EP10 pid=161012) is_ubatch in _dummy_run is True
(Worker_TP10_EP10 pid=161012) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP14_EP14 pid=161032) start to ffn profile_run  
(Worker_TP14_EP14 pid=161032) is_ubatch in _dummy_run is True
(Worker_TP14_EP14 pid=161032) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP8_EP8 pid=161002) start to ffn profile_run  
(Worker_TP8_EP8 pid=161002) is_ubatch in _dummy_run is True
(Worker_TP8_EP8 pid=161002) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP2_EP2 pid=160972) start to ffn profile_run  
(Worker_TP2_EP2 pid=160972) is_ubatch in _dummy_run is True
(Worker_TP2_EP2 pid=160972) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP4_EP4 pid=160982) start to ffn profile_run  
(Worker_TP4_EP4 pid=160982) is_ubatch in _dummy_run is True
(Worker_TP4_EP4 pid=160982) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP1_EP1 pid=160969) start to ffn profile_run  
(Worker_TP1_EP1 pid=160969) is_ubatch in _dummy_run is True
(Worker_TP1_EP1 pid=160969) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP11_EP11 pid=161015) start to ffn profile_run  
(Worker_TP11_EP11 pid=161015) is_ubatch in _dummy_run is True
(Worker_TP11_EP11 pid=161015) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP6_EP6 pid=160992) start to ffn profile_run  
(Worker_TP6_EP6 pid=160992) is_ubatch in _dummy_run is True
(Worker_TP6_EP6 pid=160992) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP3_EP3 pid=160977) start to ffn profile_run  
(Worker_TP3_EP3 pid=160977) is_ubatch in _dummy_run is True
(Worker_TP3_EP3 pid=160977) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP7_EP7 pid=160997) start to ffn profile_run  
(Worker_TP7_EP7 pid=160997) is_ubatch in _dummy_run is True
(Worker_TP7_EP7 pid=160997) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
(Worker_TP9_EP9 pid=161007) start to ffn profile_run  
(Worker_TP9_EP9 pid=161007) is_ubatch in _dummy_run is True
(Worker_TP9_EP9 pid=161007) camm2nconnector recv_attn_output success ,layer id is 3, ubatch_idx is 0
................(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] WorkerProc hit an exception.
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Traceback (most recent call last):
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     output = func(*args, **kwargs)
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     self.model_runner.profile_run()
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 199, in compute_moe
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 669, in afd_m2n_ffn_compute
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 336, in unified_apply_mlp
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     return quant_apply_mlp(hidden_states=hidden_states,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 237, in quant_apply_mlp
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     hidden_states = torch_npu.npu_grouped_matmul(
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] RuntimeError: Overloaded torch operator invoked from Python failed to match any schema:
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] npu::npu_grouped_matmul() Expected a value of type 'List[Tensor]' for argument 'weight' but instead found type 'Parameter'.
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Position: 1
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Value: Parameter containing:
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] tensor([[[ 44,  -3,  18,  ...,  -5, -14,  20],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-26,   9,   5,  ...,   1,  28,  -7],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -1,   1,   1,  ...,  34,  16,  18],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  2,   1, -13,  ...,  23, -12,  16],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 14,  11,  18,  ..., -20,   2, -20],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-26,  14,   7,  ...,   6,  -2,  27]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[ 12, -48,   5,  ...,  21,  45, -21],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -1,  11,   1,  ...,  26,  -8,   1],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 19, -24, -23,  ..., -32, -12,  -9],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 23,  14,   3,  ...,  18,  -1,  10],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  3, -10,  19,  ...,   1,  -5,   3],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-35, -37,   4,  ..., -14,  15,  24]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[  1, -11,  16,  ...,  18,  12,  40],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  2, -17,  -9,  ...,   3,  -6,  -5],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  5,  40,  -6,  ...,  10,  -2,   5],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -8,   2,   4,  ...,  10,  20,  -8],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 16,   9,  -2,  ..., -13,  29, -28],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-27,  92,   6,  ..., -11, -24,   2]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[ 34,  19,  -2,  ...,  32,  19,  -9],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-34,  -6,  -1,  ...,   7, -11, -17],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-21, -16,   2,  ...,   0,  16,  -7],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -5,   1,  -6,  ...,  -8,  -4,  -2],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -9,  -3,  12,  ...,  -6,  -3,  12],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-13, -12, -14,  ...,  18,  26,  20]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[ -2, -16,   5,  ..., -29, -21, -22],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-41, -12,   6,  ...,   0, -53,  44],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  4,  11,   6,  ...,   2,   1,   8],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-22,  -6,   0,  ...,   1,  10,   5],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  1,   4,   6,  ..., -19,   1,  12],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-18,  19,   4,  ...,  11,  24, -68]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[ 21,  14,  12,  ...,  29,   3,  -8],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-13,   4,  -4,  ...,  -9,  -4, -24],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  0,   5,  -5,  ...,  16,  39, -29],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  0,  -5,   2,  ...,   0,  -5,   0],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 19, -28,  -3,  ...,  -7, -32,   2],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -7, -25,  17,  ...,  19, -39,  14]]], device='npu:12',
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]        dtype=torch.int8)
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Declaration: npu::npu_grouped_matmul(Tensor[] x, Tensor[] weight, *, Tensor[]? bias=None, Tensor[]? scale=None, Tensor[]? offset=None, Tensor[]? antiquant_scale=None, Tensor[]? antiquant_offset=None, Tensor[]? per_token_scale=None, Tensor? group_list=None, Tensor[]? activation_input=None, Tensor[]? activation_quant_scale=None, Tensor[]? activation_quant_offset=None, int? split_item=0, int? group_type=None, int? group_list_type=0, int? act_type=0, int[]? tuning_config=None, ScalarType? output_dtype=None) -> Tensor[]
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Cast error details: Unable to cast Python instance of type <class 'torch.nn.parameter.Parameter'> to C++ type '?' (#define PYBIND11_DETAILED_ERROR_MESSAGES or compile in debug mode for details)
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] npu::npu_grouped_matmul() Expected a value of type 'List[Tensor]' for argument 'weight' but instead found type 'Parameter'.
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Position: 1
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Value: Parameter containing:
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] tensor([[[ 44,  -3,  18,  ...,  -5, -14,  20],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-26,   9,   5,  ...,   1,  28,  -7],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -1,   1,   1,  ...,  34,  16,  18],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  2,   1, -13,  ...,  23, -12,  16],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 14,  11,  18,  ..., -20,   2, -20],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-26,  14,   7,  ...,   6,  -2,  27]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[ 12, -48,   5,  ...,  21,  45, -21],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -1,  11,   1,  ...,  26,  -8,   1],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 19, -24, -23,  ..., -32, -12,  -9],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 23,  14,   3,  ...,  18,  -1,  10],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  3, -10,  19,  ...,   1,  -5,   3],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-35, -37,   4,  ..., -14,  15,  24]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[  1, -11,  16,  ...,  18,  12,  40],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  2, -17,  -9,  ...,   3,  -6,  -5],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  5,  40,  -6,  ...,  10,  -2,   5],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -8,   2,   4,  ...,  10,  20,  -8],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 16,   9,  -2,  ..., -13,  29, -28],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-27,  92,   6,  ..., -11, -24,   2]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[ 34,  19,  -2,  ...,  32,  19,  -9],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-34,  -6,  -1,  ...,   7, -11, -17],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-21, -16,   2,  ...,   0,  16,  -7],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -5,   1,  -6,  ...,  -8,  -4,  -2],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -9,  -3,  12,  ...,  -6,  -3,  12],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-13, -12, -14,  ...,  18,  26,  20]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[ -2, -16,   5,  ..., -29, -21, -22],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-41, -12,   6,  ...,   0, -53,  44],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  4,  11,   6,  ...,   2,   1,   8],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-22,  -6,   0,  ...,   1,  10,   5],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  1,   4,   6,  ..., -19,   1,  12],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-18,  19,   4,  ...,  11,  24, -68]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[ 21,  14,  12,  ...,  29,   3,  -8],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-13,   4,  -4,  ...,  -9,  -4, -24],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  0,   5,  -5,  ...,  16,  39, -29],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  0,  -5,   2,  ...,   0,  -5,   0],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 19, -28,  -3,  ...,  -7, -32,   2],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -7, -25,  17,  ...,  19, -39,  14]]], device='npu:12',
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]        dtype=torch.int8)
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Declaration: npu::npu_grouped_matmul.List(Tensor[] x, Tensor[] weight, *, Tensor[]? bias=None, Tensor[]? scale=None, Tensor[]? offset=None, Tensor[]? antiquant_scale=None, Tensor[]? antiquant_offset=None, Tensor[]? per_token_scale=None, int[]? group_list=None, Tensor[]? activation_input=None, Tensor[]? activation_quant_scale=None, Tensor[]? activation_quant_offset=None, int? split_item=0, int? group_type=None, int? group_list_type=0, int? act_type=0, ScalarType? output_dtype=None) -> Tensor[]
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Cast error details: Unable to cast Python instance of type <class 'torch.nn.parameter.Parameter'> to C++ type '?' (#define PYBIND11_DETAILED_ERROR_MESSAGES or compile in debug mode for details)
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Traceback (most recent call last):
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     output = func(*args, **kwargs)
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     self.model_runner.profile_run()
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 199, in compute_moe
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 669, in afd_m2n_ffn_compute
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 336, in unified_apply_mlp
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     return quant_apply_mlp(hidden_states=hidden_states,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 237, in quant_apply_mlp
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     hidden_states = torch_npu.npu_grouped_matmul(
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] RuntimeError: Overloaded torch operator invoked from Python failed to match any schema:
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] npu::npu_grouped_matmul() Expected a value of type 'List[Tensor]' for argument 'weight' but instead found type 'Parameter'.
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Position: 1
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Value: Parameter containing:
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] tensor([[[ 44,  -3,  18,  ...,  -5, -14,  20],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-26,   9,   5,  ...,   1,  28,  -7],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -1,   1,   1,  ...,  34,  16,  18],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  2,   1, -13,  ...,  23, -12,  16],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 14,  11,  18,  ..., -20,   2, -20],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-26,  14,   7,  ...,   6,  -2,  27]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[ 12, -48,   5,  ...,  21,  45, -21],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -1,  11,   1,  ...,  26,  -8,   1],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 19, -24, -23,  ..., -32, -12,  -9],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 23,  14,   3,  ...,  18,  -1,  10],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  3, -10,  19,  ...,   1,  -5,   3],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-35, -37,   4,  ..., -14,  15,  24]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[  1, -11,  16,  ...,  18,  12,  40],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  2, -17,  -9,  ...,   3,  -6,  -5],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  5,  40,  -6,  ...,  10,  -2,   5],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -8,   2,   4,  ...,  10,  20,  -8],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 16,   9,  -2,  ..., -13,  29, -28],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-27,  92,   6,  ..., -11, -24,   2]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[ 34,  19,  -2,  ...,  32,  19,  -9],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-34,  -6,  -1,  ...,   7, -11, -17],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-21, -16,   2,  ...,   0,  16,  -7],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -5,   1,  -6,  ...,  -8,  -4,  -2],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -9,  -3,  12,  ...,  -6,  -3,  12],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-13, -12, -14,  ...,  18,  26,  20]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[ -2, -16,   5,  ..., -29, -21, -22],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-41, -12,   6,  ...,   0, -53,  44],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  4,  11,   6,  ...,   2,   1,   8],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-22,  -6,   0,  ...,   1,  10,   5],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  1,   4,   6,  ..., -19,   1,  12],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-18,  19,   4,  ...,  11,  24, -68]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[ 21,  14,  12,  ...,  29,   3,  -8],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-13,   4,  -4,  ...,  -9,  -4, -24],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  0,   5,  -5,  ...,  16,  39, -29],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  0,  -5,   2,  ...,   0,  -5,   0],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 19, -28,  -3,  ...,  -7, -32,   2],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -7, -25,  17,  ...,  19, -39,  14]]], device='npu:12',
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]        dtype=torch.int8)
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Declaration: npu::npu_grouped_matmul(Tensor[] x, Tensor[] weight, *, Tensor[]? bias=None, Tensor[]? scale=None, Tensor[]? offset=None, Tensor[]? antiquant_scale=None, Tensor[]? antiquant_offset=None, Tensor[]? per_token_scale=None, Tensor? group_list=None, Tensor[]? activation_input=None, Tensor[]? activation_quant_scale=None, Tensor[]? activation_quant_offset=None, int? split_item=0, int? group_type=None, int? group_list_type=0, int? act_type=0, int[]? tuning_config=None, ScalarType? output_dtype=None) -> Tensor[]
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Cast error details: Unable to cast Python instance of type <class 'torch.nn.parameter.Parameter'> to C++ type '?' (#define PYBIND11_DETAILED_ERROR_MESSAGES or compile in debug mode for details)
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] npu::npu_grouped_matmul() Expected a value of type 'List[Tensor]' for argument 'weight' but instead found type 'Parameter'.
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Position: 1
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Value: Parameter containing:
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] tensor([[[ 44,  -3,  18,  ...,  -5, -14,  20],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-26,   9,   5,  ...,   1,  28,  -7],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -1,   1,   1,  ...,  34,  16,  18],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  2,   1, -13,  ...,  23, -12,  16],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 14,  11,  18,  ..., -20,   2, -20],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-26,  14,   7,  ...,   6,  -2,  27]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[ 12, -48,   5,  ...,  21,  45, -21],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -1,  11,   1,  ...,  26,  -8,   1],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 19, -24, -23,  ..., -32, -12,  -9],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 23,  14,   3,  ...,  18,  -1,  10],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  3, -10,  19,  ...,   1,  -5,   3],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-35, -37,   4,  ..., -14,  15,  24]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[  1, -11,  16,  ...,  18,  12,  40],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  2, -17,  -9,  ...,   3,  -6,  -5],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  5,  40,  -6,  ...,  10,  -2,   5],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -8,   2,   4,  ...,  10,  20,  -8],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 16,   9,  -2,  ..., -13,  29, -28],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-27,  92,   6,  ..., -11, -24,   2]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[ 34,  19,  -2,  ...,  32,  19,  -9],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-34,  -6,  -1,  ...,   7, -11, -17],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-21, -16,   2,  ...,   0,  16,  -7],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -5,   1,  -6,  ...,  -8,  -4,  -2],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -9,  -3,  12,  ...,  -6,  -3,  12],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-13, -12, -14,  ...,  18,  26,  20]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[ -2, -16,   5,  ..., -29, -21, -22],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-41, -12,   6,  ...,   0, -53,  44],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  4,  11,   6,  ...,   2,   1,   8],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-22,  -6,   0,  ...,   1,  10,   5],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  1,   4,   6,  ..., -19,   1,  12],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-18,  19,   4,  ...,  11,  24, -68]],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]         [[ 21,  14,  12,  ...,  29,   3,  -8],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [-13,   4,  -4,  ...,  -9,  -4, -24],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  0,   5,  -5,  ...,  16,  39, -29],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          ...,
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [  0,  -5,   2,  ...,   0,  -5,   0],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ 19, -28,  -3,  ...,  -7, -32,   2],
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]          [ -7, -25,  17,  ...,  19, -39,  14]]], device='npu:12',
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830]        dtype=torch.int8)
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Declaration: npu::npu_grouped_matmul.List(Tensor[] x, Tensor[] weight, *, Tensor[]? bias=None, Tensor[]? scale=None, Tensor[]? offset=None, Tensor[]? antiquant_scale=None, Tensor[]? antiquant_offset=None, Tensor[]? per_token_scale=None, int[]? group_list=None, Tensor[]? activation_input=None, Tensor[]? activation_quant_scale=None, Tensor[]? activation_quant_offset=None, int? split_item=0, int? group_type=None, int? group_list_type=0, int? act_type=0, ScalarType? output_dtype=None) -> Tensor[]
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] Cast error details: Unable to cast Python instance of type <class 'torch.nn.parameter.Parameter'> to C++ type '?' (#define PYBIND11_DETAILED_ERROR_MESSAGES or compile in debug mode for details)
(Worker_TP12_EP12 pid=161022) ERROR 02-04 16:50:46 [multiproc_executor.py:830] 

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