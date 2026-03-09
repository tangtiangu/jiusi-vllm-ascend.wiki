F侧日志：
(Worker_TP0_EP0 pid=27175) ffn_forward,is_ubatch is False
(Worker_TP0_EP0 pid=27175) ttg send_attn_output k: 10
(Worker_TP1_EP1 pid=27178) ffn_forward,is_ubatch is False
(Worker_TP1_EP1 pid=27178) ttg send_attn_output k: 10
(Worker_TP0_EP0 pid=27175) ERROR 03-09 09:59:15 [worker.py:320] FFN worker loop error: Error computing FFN:
call aclnnA2e failed, detail:EZ9999: Inner Error!
(Worker_TP0_EP0 pid=27175) ERROR 03-09 09:59:15 [worker.py:320] EZ9999[PID: 27175] 2026-03-09-09:59:15.564.4
45 AclNN_Inner_Error(EZ9999):  A2e do tiling failed, ret is -1.
(Worker_TP0_EP0 pid=27175) ERROR 03-09 09:59:15 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=27175) ERROR 03-09 09:59:15 [worker.py:320]        Check NnopbaseExecutorDoTiling(execut
or) failed
(Worker_TP0_EP0 pid=27175) ERROR 03-09 09:59:15 [worker.py:320]        Check NnopbaseExecutorTilingAndUpdate
BinInfo(executor) failed
(Worker_TP0_EP0 pid=27175) ERROR 03-09 09:59:15 [worker.py:320]        Check NnopbaseExecutorMatchCache(exec
utor) failed
(Worker_TP0_EP0 pid=27175) ERROR 03-09 09:59:15 [worker.py:320]        Check NnopbaseRunForWorkspace(*execut
or, workspaceSize) failed
(Worker_TP0_EP0 pid=27175) ERROR 03-09 09:59:15 [worker.py:320]
(Worker_TP0_EP0 pid=27175) Exception in thread Thread-2 (ffn_worker_loop):
[ERROR] CAM A2E PARAMETER INVALID: topk must > 0 and <= 8, but topk = 10
(Worker_TP0_EP0 pid=27175) Traceback (most recent call last):
(Worker_TP0_EP0 pid=27175)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_
runner_v1.py", line 170, in execute_model
(Worker_TP0_EP0 pid=27175)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubat
ch)
(Worker_TP0_EP0 pid=27175)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
^^^
(Worker_TP0_EP0 pid=27175)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_
runner_v1.py", line 407, in _ffn_forward
(Worker_TP0_EP0 pid=27175)     recv_output = self.connector.recv_attn_output(metadata=afd_connector_data, ub
atch_idx=ubatch_idx)
(Worker_TP0_EP0 pid=27175)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=27175)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFD
Connector.py", line 334, in recv_attn_output
(Worker_TP0_EP0 pid=27175)     outputs = torch.ops.umdk_cam_op_lib.a2e(x=torch.tensor([], dtype=torch.bfloat
16, device='npu'),
(Worker_TP0_EP0 pid=27175)               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=27175)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", lin
e 1243, in __call__
(Worker_TP0_EP0 pid=27175)     return self._op(*args, **kwargs)
(Worker_TP0_EP0 pid=27175)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=27175) RuntimeError: call aclnnA2e failed, detail:EZ9999: Inner Error!
(Worker_TP0_EP0 pid=27175) EZ9999[PID: 27175] 2026-03-09-09:59:15.564.445 AclNN_Inner_Error(EZ9999):  A2e do
 tiling failed, ret is -1.
(Worker_TP0_EP0 pid=27175)         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=27175)        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP0_EP0 pid=27175)        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP0_EP0 pid=27175)        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP0_EP0 pid=27175)        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP0_EP0 pid=27175)
(Worker_TP0_EP0 pid=27175)
(Worker_TP0_EP0 pid=27175) The above exception was the direct cause of the following exception:
(Worker_TP0_EP0 pid=27175)
(Worker_TP0_EP0 pid=27175) Traceback (most recent call last):
(Worker_TP0_EP0 pid=27175)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 1045, in _boo
tstrap_inner
(Worker_TP0_EP0 pid=27175)     self.run()
(Worker_TP0_EP0 pid=27175)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 982, in run
(Worker_TP0_EP0 pid=27175)     self._target(*self._args, **self._kwargs)
(Worker_TP0_EP0 pid=27175)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", li
ne 318, in ffn_worker_loop
(Worker_TP0_EP0 pid=27175)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP0_EP0 pid=27175)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contex
tlib.py", line 120, in decorate_context
(Worker_TP0_EP0 pid=27175)     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=27175)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=27175)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_
runner_v1.py", line 173, in execute_model
(Worker_TP0_EP0 pid=27175)     raise ValueError(
(Worker_TP0_EP0 pid=27175) ValueError: Error computing FFN: call aclnnA2e failed, detail:EZ9999: Inner Error
!
(Worker_TP0_EP0 pid=27175) EZ9999[PID: 27175] 2026-03-09-09:59:15.564.445 AclNN_Inner_Error(EZ9999):  A2e do
 tiling failed, ret is -1.
(Worker_TP0_EP0 pid=27175)         TraceBack (most recent call last):
(Worker_TP0_EP0 pid=27175)        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP0_EP0 pid=27175)        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP0_EP0 pid=27175)        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP0_EP0 pid=27175)        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP0_EP0 pid=27175)
(Worker_TP1_EP1 pid=27178) ERROR 03-09 09:59:15 [worker.py:320] FFN worker loop error: Error computing FFN:
call aclnnA2e failed, detail:EZ9999: Inner Error!
(Worker_TP1_EP1 pid=27178) ERROR 03-09 09:59:15 [worker.py:320] EZ9999[PID: 27178] 2026-03-09-09:59:15.734.7
00 AclNN_Inner_Error(EZ9999):  A2e do tiling failed, ret is -1.
(Worker_TP1_EP1 pid=27178) ERROR 03-09 09:59:15 [worker.py:320]         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=27178) ERROR 03-09 09:59:15 [worker.py:320]        Check NnopbaseExecutorDoTiling(execut
or) failed
(Worker_TP1_EP1 pid=27178) ERROR 03-09 09:59:15 [worker.py:320]        Check NnopbaseExecutorTilingAndUpdate
BinInfo(executor) failed
(Worker_TP1_EP1 pid=27178) ERROR 03-09 09:59:15 [worker.py:320]        Check NnopbaseExecutorMatchCache(exec
utor) failed
(Worker_TP1_EP1 pid=27178) ERROR 03-09 09:59:15 [worker.py:320]        Check NnopbaseRunForWorkspace(*executor, w
orkspaceSize) failed
(Worker_TP1_EP1 pid=27178) ERROR 03-09 09:59:15 [worker.py:320]
(Worker_TP1_EP1 pid=27178) Exception in thread Thread-2 (ffn_worker_loop):
[ERROR] CAM A2E PARAMETER INVALID: topk must > 0 and <= 8, but topk = 10
(Worker_TP1_EP1 pid=27178) Traceback (most recent call last):
(Worker_TP1_EP1 pid=27178)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runne
r_v1.py", line 170, in execute_model
(Worker_TP1_EP1 pid=27178)     self._ffn_forward(aclgraph_runtime_mode=CUDAGraphMode.NONE, is_ubatch=is_ubatch)
(Worker_TP1_EP1 pid=27178)     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=27178)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runne
r_v1.py", line 407, in _ffn_forward
(Worker_TP1_EP1 pid=27178)     recv_output = self.connector.recv_attn_output(metadata=afd_connector_data, ubatch_
idx=ubatch_idx)
(Worker_TP1_EP1 pid=27178)                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=27178)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/distributed/CAMP2PAFDConne
ctor.py", line 334, in recv_attn_output
(Worker_TP1_EP1 pid=27178)     outputs = torch.ops.umdk_cam_op_lib.a2e(x=torch.tensor([], dtype=torch.bfloat16, d
evice='npu'),
(Worker_TP1_EP1 pid=27178)               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=27178)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/_ops.py", line 124
3, in __call__
(Worker_TP1_EP1 pid=27178)     return self._op(*args, **kwargs)
(Worker_TP1_EP1 pid=27178)            ^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=27178) RuntimeError: call aclnnA2e failed, detail:EZ9999: Inner Error!
(Worker_TP1_EP1 pid=27178) EZ9999[PID: 27178] 2026-03-09-09:59:15.734.700 AclNN_Inner_Error(EZ9999):  A2e do tili
ng failed, ret is -1.
(Worker_TP1_EP1 pid=27178)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=27178)        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP1_EP1 pid=27178)        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP1_EP1 pid=27178)        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP1_EP1 pid=27178)        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP1_EP1 pid=27178)
(Worker_TP1_EP1 pid=27178)
(Worker_TP1_EP1 pid=27178) The above exception was the direct cause of the following exception:
(Worker_TP1_EP1 pid=27178)
(Worker_TP1_EP1 pid=27178) Traceback (most recent call last):
(Worker_TP1_EP1 pid=27178)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 1045, in _bootstra
p_inner
(Worker_TP1_EP1 pid=27178)     self.run()
(Worker_TP1_EP1 pid=27178)   File "/usr/local/python3.11.13/lib/python3.11/threading.py", line 982, in run
(Worker_TP1_EP1 pid=27178)     self._target(*self._args, **self._kwargs)
(Worker_TP1_EP1 pid=27178)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 31
8, in ffn_worker_loop
(Worker_TP1_EP1 pid=27178)     self.model_runner.execute_model(scheduler_output=None, is_ubatch=is_ubatch)
(Worker_TP1_EP1 pid=27178)   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_contextlib.
py", line 120, in decorate_context
(Worker_TP1_EP1 pid=27178)     return func(*args, **kwargs)
(Worker_TP1_EP1 pid=27178)            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP1_EP1 pid=27178)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/worker/npu_ffn_model_runne
r_v1.py", line 173, in execute_model
(Worker_TP1_EP1 pid=27178)     raise ValueError(
(Worker_TP1_EP1 pid=27178) ValueError: Error computing FFN: call aclnnA2e failed, detail:EZ9999: Inner Error!
(Worker_TP1_EP1 pid=27178) EZ9999[PID: 27178] 2026-03-09-09:59:15.734.700 AclNN_Inner_Error(EZ9999):  A2e do tili
ng failed, ret is -1.
(Worker_TP1_EP1 pid=27178)         TraceBack (most recent call last):
(Worker_TP1_EP1 pid=27178)        Check NnopbaseExecutorDoTiling(executor) failed
(Worker_TP1_EP1 pid=27178)        Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(Worker_TP1_EP1 pid=27178)        Check NnopbaseExecutorMatchCache(executor) failed
(Worker_TP1_EP1 pid=27178)        Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(Worker_TP1_EP1 pid=27178)

A侧部分日志：
(EngineCore_DP1 pid=26967) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP1 pid=26967) ttg finish select_experts
(EngineCore_DP1 pid=26967) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP1 pid=26967) INFO 03-09 09:59:15 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:22 start_loc:[0] stage_idx:0, hidd
en_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=26967) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP1 pid=26967) ttg finish select_experts
(EngineCore_DP1 pid=26967) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP1 pid=26967) INFO 03-09 09:59:15 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:23 start_loc:[0] stage_idx:0, hidd
en_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=26967) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP1 pid=26967) ttg finish select_experts
(EngineCore_DP1 pid=26967) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP1 pid=26967) INFO 03-09 09:59:15 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:24 start_loc:[0] stage_idx:0, hidd
en_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=26967) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP1 pid=26967) ttg finish select_experts
(EngineCore_DP1 pid=26967) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP1 pid=26967) INFO 03-09 09:59:15 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:25 start_loc:[0] stage_idx:0, hidd
en_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=26967) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP1 pid=26967) ttg finish select_experts
(EngineCore_DP1 pid=26967) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP1 pid=26967) INFO 03-09 09:59:15 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:26 start_loc:[0] stage_idx:0, hidd
en_states:torch.Size([20, 2048])
(EngineCore_DP1 pid=26967) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP1 pid=26967) ttg finish select_experts
(EngineCore_DP1 pid=26967) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP1 pid=26967) attn_dummy_run_call_cnt is 0
(EngineCore_DP0 pid=26966) INFO 03-09 09:59:15 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:24 start_loc:[0] stage_idx:0, hidden_st
ates:torch.Size([20, 2048])
(EngineCore_DP0 pid=26966) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP0 pid=26966) ttg finish select_experts
(EngineCore_DP0 pid=26966) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP0 pid=26966) INFO 03-09 09:59:15 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:25 start_loc:[0] stage_idx:0, hidden_st
ates:torch.Size([20, 2048])
(EngineCore_DP0 pid=26966) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP0 pid=26966) ttg finish select_experts
(EngineCore_DP0 pid=26966) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP0 pid=26966) INFO 03-09 09:59:15 [deepseek_v2.py:1583] forward_m2n deepseek_v2 layer_idx:26 start_loc:[0] stage_idx:0, hidden_st
ates:torch.Size([20, 2048])
(EngineCore_DP0 pid=26966) ttg select_experts mix_placement: True, num_logical_experts: 64, num_shared_experts: 2, global_num_experts: 66
(EngineCore_DP0 pid=26966) ttg finish select_experts
(EngineCore_DP0 pid=26966) ttg send_attn_output k: 10, moe_expert_num: 66
(EngineCore_DP0 pid=26966) attn_dummy_run_call_cnt is 0

启动命令：
ASCEND_RT_VISIBLE_DEVICES=4,5 vllm serve /home/ttg/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --enforce-eager \
    --max-model-len 4096 \
	--additional-config '{"mix_placement": "True", "expert_map_path": "/home/ttg/scripts/expert_map2_mix_dsv2_lite.json"}' \
    --afd-config '{"afd_connector":"camp2pconnector", "afd_role": "attention", "num_afd_stages":"1","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_attn_eager_cam.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=6,7 python -m vllm.entrypoints.afd_ffn_server /home/ttg/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
    --enforce-eager \
	--additional-config '{"mix_placement": "True", "expert_map_path": "/home/ttg/scripts/expert_map2_mix_dsv2_lite.json"}' \
    --afd-config '{"afd_connector":"camp2pconnector", "num_afd_stages":"1", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/ttg/log/v13_ffn_eager_cam.log
