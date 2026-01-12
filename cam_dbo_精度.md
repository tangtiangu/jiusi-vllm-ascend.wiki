EngineCore_DP0 pid=305049) INFO 01-12 14:43:17 [model_runner_v1.py:2460] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP1 pid=305050) yxj num_tokens is 10,num_tokens_across_dp is tensor([10, 10], dtype=torch.int32)
(EngineCore_DP1 pid=305050) INFO 01-12 14:43:17 [model_runner_v1.py:2460] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=305049) INFO 01-12 14:43:18 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0, 10], afd_reqs_start_loc=[0, 10], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcb9c23210>, afd_tokens_lens=[10, 10], num_of_stages=2) hidden_states:torch.Size([10, 2048])
(EngineCore_DP0 pid=305049) INFO 01-12 14:43:18 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:1 start_loc:[0, 10] start_idx:0 end_idx:10 stage_idx:0
(EngineCore_DP1 pid=305050) INFO 01-12 14:43:18 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0, 10], afd_reqs_start_loc=[0, 10], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcd1c20110>, afd_tokens_lens=[10, 10], num_of_stages=2) hidden_states:torch.Size([10, 2048])
(EngineCore_DP1 pid=305050) INFO 01-12 14:43:18 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:1 start_loc:[0, 10] start_idx:0 end_idx:10 stage_idx:0
(EngineCore_DP0 pid=305049) INFO 01-12 14:43:18 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0, 10], afd_reqs_start_loc=[0, 10], afd_stage_idx=1, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcb9c23210>, afd_tokens_lens=[10, 10], num_of_stages=2) hidden_states:torch.Size([10, 2048])
(EngineCore_DP0 pid=305049) INFO 01-12 14:43:18 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:1 start_loc:[0, 10] start_idx:10 end_idx:20 stage_idx:1
(EngineCore_DP0 pid=305049) INFO 01-12 14:43:18 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:2 metadata:AFDMetadata(afd_tokens_start_loc=[0, 10], afd_reqs_start_loc=[0, 10], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcb9c23210>, afd_tokens_lens=[10, 10], num_of_stages=2) hidden_states:torch.Size([10, 2048])
(EngineCore_DP0 pid=305049) INFO 01-12 14:43:18 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:2 start_loc:[0, 10] start_idx:0 end_idx:10 stage_idx:0
(EngineCore_DP1 pid=305050) INFO 01-12 14:43:18 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:1 metadata:AFDMetadata(afd_tokens_start_loc=[0, 10], afd_reqs_start_loc=[0, 10], afd_stage_idx=1, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcd1c20110>, afd_tokens_lens=[10, 10], num_of_stages=2) hidden_states:torch.Size([10, 2048])
(EngineCore_DP1 pid=305050) INFO 01-12 14:43:18 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:1 start_loc:[0, 10] start_idx:10 end_idx:20 stage_idx:1
(EngineCore_DP1 pid=305050) INFO 01-12 14:43:18 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:2 metadata:AFDMetadata(afd_tokens_start_loc=[0, 10], afd_reqs_start_loc=[0, 10], afd_stage_idx=0, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcd1c20110>, afd_tokens_lens=[10, 10], num_of_stages=2) hidden_states:torch.Size([10, 2048])
(EngineCore_DP1 pid=305050) INFO 01-12 14:43:18 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:2 start_loc:[0, 10] start_idx:0 end_idx:10 stage_idx:0
(EngineCore_DP1 pid=305050) Exception in thread Thread-2 (_ubatch_thread):
(EngineCore_DP1 pid=305050) INFO 01-12 14:43:18 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:2 metadata:AFDMetadata(afd_tokens_start_loc=[0, 10], afd_reqs_start_loc=[0, 10], afd_stage_idx=1, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcd1c20110>, afd_tokens_lens=[10, 10], num_of_stages=2) hidden_states:torch.Size([10, 2048])
[ERROR] CAM A2E1 opkernel rank = 3 dynamicQuant 0 magic 0 batchSize 10 topk 8 expertRankSize 2 attentionRankSize 2 sharedExpertNum 0 totalExpertNum 64             loadBalancingRankNum 1 loadBalancingThreshold 0 aivAlgNum 48 ubSize 196352
[ERROR] CAM A2E1 opkernel rank = 3 dynamicQuant 0 magic 0 batchSize 10 topk 8 expertRankSize 2 attentionRankSize 2 sharedExpertNum 0 totalExpertNum 64             loadBalancingRankNum 1 loadBalancingThreshold 0 aivAlgNum 48 ubSize 196352
(EngineCore_DP1 pid=305050) Traceback (most recent call last):
(EngineCore_DP1 pid=305050)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP1 pid=305050) INFO 01-12 14:43:18 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:2 start_loc:[0, 10] start_idx:10 end_idx:20 stage_idx:1
(EngineCore_DP1 pid=305050)     self.run()
(EngineCore_DP1 pid=305050)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP1 pid=305050)     self._target(*self._args, **self._kwargs)
(EngineCore_DP1 pid=305050)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(EngineCore_DP1 pid=305050)     return func(*args, **kwargs)
(EngineCore_DP1 pid=305050)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=305050)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 230, in _ubatch_thread
(EngineCore_DP1 pid=305050)     model_output = model(
(EngineCore_DP1 pid=305050)                    ^^^^^^
(EngineCore_DP1 pid=305050)   File "/home/z30071871/t00791201/sources/vllm/vllm/compilation/decorators.py", line 225, in __call__
(EngineCore_DP1 pid=305050)     return self.forward(*args, **kwargs)
(EngineCore_DP1 pid=305050)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=305050)   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1099, in forward
(EngineCore_DP1 pid=305050)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata)
(EngineCore_DP1 pid=305050)                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=305050)   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1031, in forward_m2n
(EngineCore_DP1 pid=305050)     recv_hidden_states = afd_connector.recv_ffn_output(
(EngineCore_DP1 pid=305050)                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=305050)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 224, in recv_ffn_output
(EngineCore_DP1 pid=305050)     return torch.ops.vllm.cam_recv_ffn_output(hidden_states,
(EngineCore_DP1 pid=305050)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=305050)   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1158, in __call__
(EngineCore_DP1 pid=305050)     return self._op(*args, **(kwargs or {}))
(EngineCore_DP1 pid=305050)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=305050)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 420, in cam_recv_ffn_output_impl
(EngineCore_DP1 pid=305050)     output2 = torch_npu.cam_e2a(expandXOut = hidden_states, simulateExpertIds = handle[0],
(EngineCore_DP1 pid=305050)               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=305050)   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1158, in __call__
(EngineCore_DP1 pid=305050)     return self._op(*args, **(kwargs or {}))
(EngineCore_DP1 pid=305050)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=305050) RuntimeError: cam_e2a:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:84 NPU function error: call aclnnE2a failed, error code is 161002
(EngineCore_DP1 pid=305050) [ERROR] 2026-01-12-14:43:18 (PID:305050, Device:0, RankID:-1) ERR00100 PTA call acl api failed.
(EngineCore_DP1 pid=305050) EZ1001: [PID: 305050] 2026-01-12-14:43:18.598.705 Io input dtype or format not support, get io input info is expandXOut(DT_BFLOAT16, ND) simulateExpertIds(DT_BFLOAT16, ND) simulateExpertScales(DT_BFLOAT16, ND) expandIdx(DT_BFLOAT16, ND) epRecvCounts(DT_BFLOAT16, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_BFLOAT16, ND) out(DT_BFLOAT16, ND) but support list is:
(EngineCore_DP1 pid=305050)         TraceBack (most recent call last):
(EngineCore_DP1 pid=305050)         SupportInfo[0] expandXOut(DT_FLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT16, ND) 
(EngineCore_DP1 pid=305050)         SupportInfo[1] expandXOut(DT_BFLOAT16, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_BFLOAT16, ND) 
(EngineCore_DP1 pid=305050)         SupportInfo[2] expandXOut(DT_FLOAT, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT, ND) 
(EngineCore_DP1 pid=305050)         SupportInfo[3] expandXOut(DT_INT8, ND) simulateExpertIds(DT_INT32, ND) simulateExpertScales(DT_FLOAT, ND) expandIdx(DT_INT32, ND) epRecvCounts(DT_INT32, ND) commArgs(DT_FLOAT16, ND) attenBatchSize(DT_INT32, ND) out(DT_FLOAT16, ND) 
(EngineCore_DP1 pid=305050)         Check NnopbaseExecutorTilingAndUpdateBinInfo(executor) failed
(EngineCore_DP1 pid=305050)         Check NnopbaseExecutorMatchCache(executor) failed
(EngineCore_DP1 pid=305050)         Check NnopbaseRunForWorkspace(*executor, workspaceSize) failed
(EngineCore_DP1 pid=305050) 
(EngineCore_DP0 pid=305049) Exception in thread Thread-2 (_ubatch_thread):
(EngineCore_DP0 pid=305049) INFO 01-12 14:43:18 [deepseek_v2.py:1018] jcz deepseekv2 layer_idx:2 metadata:AFDMetadata(afd_tokens_start_loc=[0, 10], afd_reqs_start_loc=[0, 10], afd_stage_idx=1, afd_connector=<vllm_ascend.distributed.CAMM2NAFDConnector.CAMM2NAFDConnector object at 0xfffcb9c23210>, afd_tokens_lens=[10, 10], num_of_stages=2) hidden_states:torch.Size([10, 2048])
[ERROR] CAM A2E1 opkernel rank = 2 dynamicQuant 0 magic 0 batchSize 10 topk 8 expertRankSize 2 attentionRankSize 2 sharedExpertNum 0 totalExpertNum 64             loadBalancingRankNum 1 loadBalancingThreshold 0 aivAlgNum 48 ubSize 196352
[ERROR] CAM A2E1 opkernel rank = 2 dynamicQuant 0 magic 0 batchSize 10 topk 8 expertRankSize 2 attentionRankSize 2 sharedExpertNum 0 totalExpertNum 64             loadBalancingRankNum 1 loadBalancingThreshold 0 aivAlgNum 48 ubSize 196352
(EngineCore_DP0 pid=305049) Traceback (most recent call last):
(EngineCore_DP0 pid=305049)   File "/usr/local/lib/python3.11/threading.py", line 1045, in _bootstrap_inner
(EngineCore_DP0 pid=305049) INFO 01-12 14:43:18 [deepseek_v2.py:1020] jcz deepseekv2 layer_idx:2 start_loc:[0, 10] start_idx:10 end_idx:20 stage_idx:1
(EngineCore_DP0 pid=305049)     self.run()
(EngineCore_DP0 pid=305049)   File "/usr/local/lib/python3.11/threading.py", line 982, in run
(EngineCore_DP0 pid=305049)     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=305049)   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(EngineCore_DP0 pid=305049)     return func(*args, **kwargs)
(EngineCore_DP0 pid=305049)            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=305049)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 230, in _ubatch_thread
(EngineCore_DP0 pid=305049)     model_output = model(
(EngineCore_DP0 pid=305049)                    ^^^^^^
(EngineCore_DP0 pid=305049)   File "/home/z30071871/t00791201/sources/vllm/vllm/compilation/decorators.py", line 225, in __call__
(EngineCore_DP0 pid=305049)     return self.forward(*args, **kwargs)
(EngineCore_DP0 pid=305049)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=305049)   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1099, in forward
(EngineCore_DP0 pid=305049)     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata)
(EngineCore_DP0 pid=305049)                               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=305049)   File "/home/z30071871/t00791201/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1031, in forward_m2n
(EngineCore_DP0 pid=305049)     recv_hidden_states = afd_connector.recv_ffn_output(
(EngineCore_DP0 pid=305049)                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=305049)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 224, in recv_ffn_output
(EngineCore_DP0 pid=305049)     return torch.ops.vllm.cam_recv_ffn_output(hidden_states,
(EngineCore_DP0 pid=305049)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=305049)   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1158, in __call__
(EngineCore_DP0 pid=305049)     return self._op(*args, **(kwargs or {}))
(EngineCore_DP0 pid=305049)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=305049)   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 420, in cam_recv_ffn_output_impl
(EngineCore_DP0 pid=305049)     output2 = torch_npu.cam_e2a(expandXOut = hidden_states, simulateExpertIds = handle[0],
(EngineCore_DP0 pid=305049)               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=305049)   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1158, in __call__
(EngineCore_DP0 pid=305049)     return self._op(*args, **(kwargs or {}))
(EngineCore_DP0 pid=305049)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=305049) RuntimeError: cam_e2a:build/CMakeFiles/torch_npu.dir/compiler_depend.ts:84 NPU function error: call aclnnE2a failed, error code is 161002
(EngineCore_DP0 pid=305049) [ERROR] 2026-01-12-14:43:18 (PID:305049, Device:0, RankID:-1) ERR00100 PTA call acl ap