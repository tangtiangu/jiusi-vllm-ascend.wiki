F侧日志：
[0;36m(Worker_TP5_EP5 pid=394854)[0;0m ttg afd_m2n_ffn_compute use_int4_w4a8: False, use_int8_w8a8:True
[0;36m(Worker_TP5_EP5 pid=394854)[0;0m ttg type(layer.w13_weight): <class 'torch.nn.parameter.Parameter'>
[0;36m(Worker_TP5_EP5 pid=394854)[0;0m ttg unified_apply_mlp w1: type=<class 'torch.nn.parameter.Parameter'>, is_list=False, dtype=torch.int8
[0;36m(Worker_TP5_EP5 pid=394854)[0;0m ttg unified_apply_mlp w1_scale: is_none=False, type=<class 'torch.nn.parameter.Parameter'>
[0;36m(Worker_TP5_EP5 pid=394854)[0;0m ttg quant_apply_mlp: dynamic_scale is None
[0;36m(Worker_TP5_EP5 pid=394854)[0;0m ttg quant_apply_mlp branch C
................[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] WorkerProc hit an exception.
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Traceback (most recent call last):
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     output = func(*args, **kwargs)
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     self.model_runner.profile_run()
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 201, in compute_moe
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 675, in afd_m2n_ffn_compute
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 346, in unified_apply_mlp
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     return quant_apply_mlp(hidden_states=hidden_states,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 242, in quant_apply_mlp
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     hidden_states = torch_npu.npu_grouped_matmul(
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] RuntimeError: Overloaded torch operator invoked from Python failed to match any schema:
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] npu::npu_grouped_matmul() Expected a value of type 'List[Tensor]' for argument 'weight' but instead found type 'Parameter'.
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Position: 1
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Value: Parameter containing:
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] tensor([[[-27,   2,  10,  ...,  13, -26,   4],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  1, -39, -16,  ..., -13,  -4, -16],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -4, -22,  10,  ...,  25,  16,   0],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  8,  -6,  -2,  ...,   5,  -2,   1],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 18,  17,  -2,  ...,  -9,   7, -21],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  3,  13, -20,  ..., -50,   4, -16]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[ -3,   0, -35,  ...,   6,   6,  -4],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 16,  -9, -19,  ...,  16,   3,  -7],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 35,   2,   0,  ...,  20, -14,  -8],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  7,  -9,   4,  ...,   6,   1,   1],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  5,  -2,  -3,  ...,  27, -46, -11],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 24, -38,  35,  ..., -12, -12,  25]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[  1, -28, -32,  ..., -16,  16,   6],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-21,  40, -17,  ...,  -1,  39, -12],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-38,  -8,  -1,  ...,  32,  16, -39],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -3, -13,   6,  ...,  13,  13,  -7],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 32,  12,  35,  ..., -10,  -3,   0],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-23, -18, -10,  ...,   3, -42, -64]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[ -1,  18, -13,  ..., -38, -29, -14],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-18,  20,  50,  ...,  -5,  16,  10],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-14, -10,  21,  ..., -16, -11,   1],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -2,   6,   7,  ...,   4,  12,  -1],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  9,  -3,   8,  ...,   9,  -6,  13],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 11, -24,  18,  ..., -40,  19,  37]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[ 10,   9,  -6,  ...,   9, -16,  12],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-20,  13, -16,  ...,  -6,  -1, -13],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -6, -32, -24,  ...,  -3,   3,   2],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -5,  19,   7,  ...,   5,   6,  -3],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 14,  -8, -44,  ..., -17,  13,   3],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-27,  64,   0,  ..., -34,  -2,   2]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[-16,   6,  12,  ...,   5,   8,  13],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-17,  -5,  -2,  ...,  -2, -14, -25],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -7, -15,  11,  ..., -15, -13,   7],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -1,  -5, -28,  ..., -20,   4,   4],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 15,   2, -10,  ..., -11,  -6,  10],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 20,  19,  14,  ..., -40, -26, -18]]], device='npu:15',
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]        dtype=torch.int8)
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Declaration: npu::npu_grouped_matmul(Tensor[] x, Tensor[] weight, *, Tensor[]? bias=None, Tensor[]? scale=None, Tensor[]? offset=None, Tensor[]? antiquant_scale=None, Tensor[]? antiquant_offset=None, Tensor[]? per_token_scale=None, Tensor? group_list=None, Tensor[]? activation_input=None, Tensor[]? activation_quant_scale=None, Tensor[]? activation_quant_offset=None, int? split_item=0, int? group_type=None, int? group_list_type=0, int? act_type=0, int[]? tuning_config=None, ScalarType? output_dtype=None) -> Tensor[]
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Cast error details: Unable to cast Python instance of type <class 'torch.nn.parameter.Parameter'> to C++ type '?' (#define PYBIND11_DETAILED_ERROR_MESSAGES or compile in debug mode for details)
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] npu::npu_grouped_matmul() Expected a value of type 'List[Tensor]' for argument 'weight' but instead found type 'Parameter'.
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Position: 1
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Value: Parameter containing:
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] tensor([[[-27,   2,  10,  ...,  13, -26,   4],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  1, -39, -16,  ..., -13,  -4, -16],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -4, -22,  10,  ...,  25,  16,   0],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  8,  -6,  -2,  ...,   5,  -2,   1],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 18,  17,  -2,  ...,  -9,   7, -21],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  3,  13, -20,  ..., -50,   4, -16]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[ -3,   0, -35,  ...,   6,   6,  -4],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 16,  -9, -19,  ...,  16,   3,  -7],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 35,   2,   0,  ...,  20, -14,  -8],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  7,  -9,   4,  ...,   6,   1,   1],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  5,  -2,  -3,  ...,  27, -46, -11],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 24, -38,  35,  ..., -12, -12,  25]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[  1, -28, -32,  ..., -16,  16,   6],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-21,  40, -17,  ...,  -1,  39, -12],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-38,  -8,  -1,  ...,  32,  16, -39],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -3, -13,   6,  ...,  13,  13,  -7],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 32,  12,  35,  ..., -10,  -3,   0],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-23, -18, -10,  ...,   3, -42, -64]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[ -1,  18, -13,  ..., -38, -29, -14],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-18,  20,  50,  ...,  -5,  16,  10],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-14, -10,  21,  ..., -16, -11,   1],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -2,   6,   7,  ...,   4,  12,  -1],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  9,  -3,   8,  ...,   9,  -6,  13],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 11, -24,  18,  ..., -40,  19,  37]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[ 10,   9,  -6,  ...,   9, -16,  12],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-20,  13, -16,  ...,  -6,  -1, -13],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -6, -32, -24,  ...,  -3,   3,   2],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -5,  19,   7,  ...,   5,   6,  -3],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 14,  -8, -44,  ..., -17,  13,   3],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-27,  64,   0,  ..., -34,  -2,   2]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[-16,   6,  12,  ...,   5,   8,  13],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-17,  -5,  -2,  ...,  -2, -14, -25],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -7, -15,  11,  ..., -15, -13,   7],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -1,  -5, -28,  ..., -20,   4,   4],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 15,   2, -10,  ..., -11,  -6,  10],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 20,  19,  14,  ..., -40, -26, -18]]], device='npu:15',
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]        dtype=torch.int8)
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Declaration: npu::npu_grouped_matmul.List(Tensor[] x, Tensor[] weight, *, Tensor[]? bias=None, Tensor[]? scale=None, Tensor[]? offset=None, Tensor[]? antiquant_scale=None, Tensor[]? antiquant_offset=None, Tensor[]? per_token_scale=None, int[]? group_list=None, Tensor[]? activation_input=None, Tensor[]? activation_quant_scale=None, Tensor[]? activation_quant_offset=None, int? split_item=0, int? group_type=None, int? group_list_type=0, int? act_type=0, ScalarType? output_dtype=None) -> Tensor[]
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Cast error details: Unable to cast Python instance of type <class 'torch.nn.parameter.Parameter'> to C++ type '?' (#define PYBIND11_DETAILED_ERROR_MESSAGES or compile in debug mode for details)
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Traceback (most recent call last):
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 825, in worker_busy_loop
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     output = func(*args, **kwargs)
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]              ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 276, in start_ffn_server_loop
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     self.model_runner.profile_run()
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 143, in profile_run
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     self._dummy_run(self.max_num_tokens)
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 362, in _dummy_run
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     self._ffn_forward(batch_descriptor=batch_descriptor,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 440, in _ffn_forward
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     rank_ffn_output = self._run_ffn_computation(
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runner_v1.py", line 495, in _run_ffn_computation
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     rank_ffn_output = self.model.compute_ffn_output(
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1866, in compute_ffn_output
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     hidden_states = self.model.compute_ffn_output(
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1694, in compute_ffn_output
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     hidden_states = self.layers[layer_idx].compute_ffn_output(
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1446, in compute_ffn_output
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     hidden_states = self.mlp.afd_forward(
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 420, in afd_forward
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     fused_moe_out = afd_connector.compute_moe(
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 201, in compute_moe
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     return experts.afd_m2n_ffn_compute(
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 675, in afd_m2n_ffn_compute
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     mlp_output = unified_apply_mlp(hidden_states=permuted_hidden_states,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 346, in unified_apply_mlp
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     return quant_apply_mlp(hidden_states=hidden_states,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/moe_mlp.py", line 242, in quant_apply_mlp
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     hidden_states = torch_npu.npu_grouped_matmul(
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]     return self._op(*args, **kwargs)
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]            ^^^^^^^^^^^^^^^^^^^^^^^^^
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] RuntimeError: Overloaded torch operator invoked from Python failed to match any schema:
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] npu::npu_grouped_matmul() Expected a value of type 'List[Tensor]' for argument 'weight' but instead found type 'Parameter'.
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Position: 1
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Value: Parameter containing:
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] tensor([[[-27,   2,  10,  ...,  13, -26,   4],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  1, -39, -16,  ..., -13,  -4, -16],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -4, -22,  10,  ...,  25,  16,   0],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  8,  -6,  -2,  ...,   5,  -2,   1],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 18,  17,  -2,  ...,  -9,   7, -21],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  3,  13, -20,  ..., -50,   4, -16]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[ -3,   0, -35,  ...,   6,   6,  -4],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 16,  -9, -19,  ...,  16,   3,  -7],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 35,   2,   0,  ...,  20, -14,  -8],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  7,  -9,   4,  ...,   6,   1,   1],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  5,  -2,  -3,  ...,  27, -46, -11],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 24, -38,  35,  ..., -12, -12,  25]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[  1, -28, -32,  ..., -16,  16,   6],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-21,  40, -17,  ...,  -1,  39, -12],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-38,  -8,  -1,  ...,  32,  16, -39],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -3, -13,   6,  ...,  13,  13,  -7],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 32,  12,  35,  ..., -10,  -3,   0],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-23, -18, -10,  ...,   3, -42, -64]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[ -1,  18, -13,  ..., -38, -29, -14],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-18,  20,  50,  ...,  -5,  16,  10],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-14, -10,  21,  ..., -16, -11,   1],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -2,   6,   7,  ...,   4,  12,  -1],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  9,  -3,   8,  ...,   9,  -6,  13],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 11, -24,  18,  ..., -40,  19,  37]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[ 10,   9,  -6,  ...,   9, -16,  12],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-20,  13, -16,  ...,  -6,  -1, -13],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -6, -32, -24,  ...,  -3,   3,   2],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -5,  19,   7,  ...,   5,   6,  -3],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 14,  -8, -44,  ..., -17,  13,   3],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-27,  64,   0,  ..., -34,  -2,   2]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[-16,   6,  12,  ...,   5,   8,  13],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-17,  -5,  -2,  ...,  -2, -14, -25],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -7, -15,  11,  ..., -15, -13,   7],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -1,  -5, -28,  ..., -20,   4,   4],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 15,   2, -10,  ..., -11,  -6,  10],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 20,  19,  14,  ..., -40, -26, -18]]], device='npu:15',
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]        dtype=torch.int8)
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Declaration: npu::npu_grouped_matmul(Tensor[] x, Tensor[] weight, *, Tensor[]? bias=None, Tensor[]? scale=None, Tensor[]? offset=None, Tensor[]? antiquant_scale=None, Tensor[]? antiquant_offset=None, Tensor[]? per_token_scale=None, Tensor? group_list=None, Tensor[]? activation_input=None, Tensor[]? activation_quant_scale=None, Tensor[]? activation_quant_offset=None, int? split_item=0, int? group_type=None, int? group_list_type=0, int? act_type=0, int[]? tuning_config=None, ScalarType? output_dtype=None) -> Tensor[]
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Cast error details: Unable to cast Python instance of type <class 'torch.nn.parameter.Parameter'> to C++ type '?' (#define PYBIND11_DETAILED_ERROR_MESSAGES or compile in debug mode for details)
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] npu::npu_grouped_matmul() Expected a value of type 'List[Tensor]' for argument 'weight' but instead found type 'Parameter'.
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Position: 1
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Value: Parameter containing:
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] tensor([[[-27,   2,  10,  ...,  13, -26,   4],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  1, -39, -16,  ..., -13,  -4, -16],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -4, -22,  10,  ...,  25,  16,   0],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  8,  -6,  -2,  ...,   5,  -2,   1],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 18,  17,  -2,  ...,  -9,   7, -21],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  3,  13, -20,  ..., -50,   4, -16]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[ -3,   0, -35,  ...,   6,   6,  -4],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 16,  -9, -19,  ...,  16,   3,  -7],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 35,   2,   0,  ...,  20, -14,  -8],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  7,  -9,   4,  ...,   6,   1,   1],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  5,  -2,  -3,  ...,  27, -46, -11],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 24, -38,  35,  ..., -12, -12,  25]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[  1, -28, -32,  ..., -16,  16,   6],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-21,  40, -17,  ...,  -1,  39, -12],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-38,  -8,  -1,  ...,  32,  16, -39],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -3, -13,   6,  ...,  13,  13,  -7],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 32,  12,  35,  ..., -10,  -3,   0],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-23, -18, -10,  ...,   3, -42, -64]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[ -1,  18, -13,  ..., -38, -29, -14],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-18,  20,  50,  ...,  -5,  16,  10],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-14, -10,  21,  ..., -16, -11,   1],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -2,   6,   7,  ...,   4,  12,  -1],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [  9,  -3,   8,  ...,   9,  -6,  13],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 11, -24,  18,  ..., -40,  19,  37]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[ 10,   9,  -6,  ...,   9, -16,  12],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-20,  13, -16,  ...,  -6,  -1, -13],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -6, -32, -24,  ...,  -3,   3,   2],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -5,  19,   7,  ...,   5,   6,  -3],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 14,  -8, -44,  ..., -17,  13,   3],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-27,  64,   0,  ..., -34,  -2,   2]],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] 
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]         [[-16,   6,  12,  ...,   5,   8,  13],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [-17,  -5,  -2,  ...,  -2, -14, -25],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -7, -15,  11,  ..., -15, -13,   7],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          ...,
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ -1,  -5, -28,  ..., -20,   4,   4],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 15,   2, -10,  ..., -11,  -6,  10],
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]          [ 20,  19,  14,  ..., -40, -26, -18]]], device='npu:15',
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830]        dtype=torch.int8)
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Declaration: npu::npu_grouped_matmul.List(Tensor[] x, Tensor[] weight, *, Tensor[]? bias=None, Tensor[]? scale=None, Tensor[]? offset=None, Tensor[]? antiquant_scale=None, Tensor[]? antiquant_offset=None, Tensor[]? per_token_scale=None, int[]? group_list=None, Tensor[]? activation_input=None, Tensor[]? activation_quant_scale=None, Tensor[]? activation_quant_offset=None, int? split_item=0, int? group_type=None, int? group_list_type=0, int? act_type=0, ScalarType? output_dtype=None) -> Tensor[]
[0;36m(Worker_TP15_EP15 pid=394904)[0;0m ERROR 02-06 14:23:25 [multiproc_executor.py:830] Cast error details: Unable to cast Python instance of type <class 'torch.nn.parameter.Parameter'> to C++ type '?' (#define PYBIND11_DETAILED_ERROR_MESSAGES or compile in debug mode for details)