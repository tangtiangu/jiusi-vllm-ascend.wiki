A侧日志：
(APIServer pid=56432) WARNING 03-09 14:28:22 [warnings.py:110] /usr/local/python3.11.13/lib/python3.11/site-packages/websockets/legacy/__in
it__.py:6: DeprecationWarning: websockets.legacy is deprecated; see https://websockets.readthedocs.io/en/stable/howto/upgrade.html for upgr
ade instructions
(APIServer pid=56432) WARNING 03-09 14:28:22 [warnings.py:110] /usr/local/python3.11.13/lib/python3.11/site-packages/uvicorn/protocols/webs
ockets/websockets_impl.py:17: DeprecationWarning: websockets.server.WebSocketServerProtocol is deprecated
(APIServer pid=56432) INFO:     Started server process [56432]
(APIServer pid=56432) INFO:     Waiting for application startup.
(APIServer pid=56432) INFO:     Application startup complete.
(APIServer pid=56432) `rope_scaling`'s factor field must be a float >= 1, got 40
(APIServer pid=56432) `rope_scaling`'s beta_fast field must be a float, got 32
(APIServer pid=56432) `rope_scaling`'s beta_slow field must be a float, got 1
(APIServer pid=56432) INFO 03-09 14:28:30 [chat_utils.py:590] Detected the chat template content format to be 'string'. You can set `--chat
-template-content-format` to override this.
(APIServer pid=56432) WARNING 03-09 14:28:30 [warnings.py:110] /home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/openai/serving_engine.py:1
013: DeprecationWarning: max_tokens is deprecated in favor of the max_completion_tokens field
(APIServer pid=56432) WARNING 03-09 14:28:30 [warnings.py:110] /home/ttg_p2p/sources/jiusi-vllm/vllm/entrypoints/utils.py:212: DeprecationW
arning: max_tokens is deprecated in favor of the max_completion_tokens field
(EngineCore_DP1 pid=56575) INFO 03-09 14:28:30 [model_runner_v1.py:2408] dummy_run: should_ubatch is True, ubatch_slices: [UBatchSlice(requ
est_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, Non
e))]
(EngineCore_DP1 pid=56575) INFO 03-09 14:28:30 [model_runner_v1.py:2411] afd_connector.rank in dummy_run is 3
(EngineCore_DP0 pid=56574) INFO 03-09 14:28:30 [model_runner_v1.py:774] Running batch with cudagraph_mode: NONE, batch_descriptor: BatchDes
criptor(num_tokens=20, num_reqs=None, uniform=False, has_lora=False), should_ubatch: True, num_tokens_across_dp: tensor([20, 20], dtype=tor
ch.int32)
(EngineCore_DP1 pid=56575) INFO 03-09 14:28:30 [model_runner_v1.py:2413] afd_connector.rank in dummy_run is 3, should_ubatch in dummy_run
is True
(EngineCore_DP0 pid=56574) INFO 03-09 14:28:30 [model_runner_v1.py:803] afd_connector.rank in prepare input is 2, should_ubatch: True, ubat
ch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), toke
n_slice=slice(10, 12, None))]
(EngineCore_DP1 pid=56575) INFO 03-09 14:28:30 [model_runner_v1.py:2537] num_tokens is 20,num_tokens_across_dp is tensor([20, 20], dtype=to
rch.int32)
(EngineCore_DP1 pid=56575) INFO 03-09 14:28:30 [model_runner_v1.py:2240] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_s
lices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token
_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=56574) ubatch_slices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(reques
t_slice=slice(0, 1, None), token_slice=slice(10, 12, None))]
(EngineCore_DP0 pid=56574) INFO 03-09 14:28:30 [model_runner_v1.py:2240] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 0] ubatch_sl
ices: [UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), token_sli
ce=slice(10, 20, None))]
(EngineCore_DP0 pid=56574) INFO 03-09 14:28:30 [model_runner_v1.py:1632] execute_model ubatch_slices is [UBatchSlice(request_slice=slice(0,
 1, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(0, 1, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=56574) /home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/attention/mla_v1.py:968: UserWarning: To copy construct from
 a tensor, it is recommended to use sourceTensor.detach().clone() or sourceTensor.detach().clone().requires_grad_(True), rather than torch.
tensor(sourceTensor).
(EngineCore_DP0 pid=56574)   current_seq_len = torch.tensor(prefill_metadata.query_lens,