(EngineCore_DP1 pid=414682) yxj num_tokens is 10,num_tokens_across_dp is tensor([10, 10], dtype=torch.int32)
(EngineCore_DP1 pid=414682) INFO 01-14 15:16:37 [model_runner_v1.py:2460] afd_tokens_start_loc: [0, 10] afd_reqs_start_loc: [0, 10] ubatch_slices: [UBatchSlice(request_slice=slice(0, 10, None), token_slice=slice(0, 10, None)), UBatchSlice(request_slice=slice(10, 20, None), token_slice=slice(10, 20, None))]
(EngineCore_DP0 pid=414681) Error in _torch_cuda_wrapper: Attribute cudagraphs not exists in the runnable of cudagraph wrapper: CustomDeepseekV2ForCausalLM(
(EngineCore_DP0 pid=414681)   (model): DeepseekV2Model(
(EngineCore_DP0 pid=414681)     (embed_tokens): AscendVocabParallelEmbedding(num_embeddings=102400, embedding_dim=2048, org_vocab_size=102400, num_embeddings_padded=102400, tp_size=1)
(EngineCore_DP0 pid=414681)     (layers): ModuleList(
(EngineCore_DP0 pid=414681)       (0): DeepseekV2DecoderLayer(
(EngineCore_DP0 pid=414681)         (self_attn): CustomDeepseekV2MLAAttention(
(EngineCore_DP0 pid=414681)           (q_proj): AscendColumnParallelLinear(in_features=2048, output_features=3072, bias=False, tp_size=1, gather_output=False)
(EngineCore_DP0 pid=414681)           (kv_a_proj_with_mqa): ReplicatedLinear(in_features=2048, output_features=576, bias=False)
(EngineCore_DP0 pid=414681)           (kv_a_layernorm): AscendRMSNorm(hidden_size=512, eps=1e-06)
(EngineCore_DP0 pid=414681)           (kv_b_proj): AscendColumnParallelLinear(in_features=512, output_features=4096, bias=False, tp_size=1, gather_output=False)
(EngineCore_DP0 pid=414681)           (o_proj): CustomDeepseekV2RowParallelLinear(in_features=2048, output_features=2048, bias=False, tp_size=1, reduce_results=True)
(EngineCore_DP0 pid=414681)           (rotary_emb): AscendDeepseekScalingRotaryEmbedding(head_size=64, rotary_dim=64, max_position_embeddings=4096, base=10000, is_neox_style=False)
(EngineCore_DP0 pid=414681)           (mla_attn): AscendMultiHeadLatentAttention(
(EngineCore_DP0 pid=414681)             (mla_attn): AscendAttention(head_size=576, num_heads=16, num_kv_heads=1, scale=0.1147213867929261, backend=AscendMLAImpl)
(EngineCore_DP0 pid=414681)           )
(EngineCore_DP0 pid=414681)         )
(EngineCore_DP0 pid=414681)         (mlp): DeepseekV2MLP(
(EngineCore_DP0 pid=414681)           (gate_up_proj): AscendMergedColumnParallelLinear(in_features=2048, output_features=21888, bias=False, tp_size=1, gather_output=False)
(EngineCore_DP0 pid=414681)           (down_proj): AscendRowParallelLinear(in_features=10944, output_features=2048, bias=False, tp_size=1, reduce_results=True)
(EngineCore_DP0 pid=414681)           (act_fn): AscendSiluAndMul()
(EngineCore_DP0 pid=414681)         )
(EngineCore_DP0 pid=414681)         (input_layernorm): AscendRMSNorm(hidden_size=2048, eps=1e-06)
(EngineCore_DP0 pid=414681)         (post_attention_layernorm): AscendRMSNorm(hidden_size=2048, eps=1e-06)
(EngineCore_DP0 pid=414681)       )
(EngineCore_DP0 pid=414681)       (1-26): 26 x DeepseekV2DecoderLayer(
(EngineCore_DP0 pid=414681)         (self_attn): CustomDeepseekV2MLAAttention(
(EngineCore_DP0 pid=414681)           (q_proj): AscendColumnParallelLinear(in_features=2048, output_features=3072, bias=False, tp_size=1, gather_output=False)
(EngineCore_DP0 pid=414681)           (kv_a_proj_with_mqa): ReplicatedLinear(in_features=2048, output_features=576, bias=False)
(EngineCore_DP0 pid=414681)           (kv_a_layernorm): AscendRMSNorm(hidden_size=512, eps=1e-06)
(EngineCore_DP0 pid=414681)           (kv_b_proj): AscendColumnParallelLinear(in_features=512, output_features=4096, bias=False, tp_size=1, gather_output=False)
(EngineCore_DP0 pid=414681)           (o_proj): CustomDeepseekV2RowParallelLinear(in_features=2048, output_features=2048, bias=False, tp_size=1, reduce_results=True)
(EngineCore_DP0 pid=414681)           (rotary_emb): AscendDeepseekScalingRotaryEmbedding(head_size=64, rotary_dim=64, max_position_embeddings=4096, base=10000, is_neox_style=False)
(EngineCore_DP0 pid=414681)           (mla_attn): AscendMultiHeadLatentAttention(
(EngineCore_DP0 pid=414681)             (mla_attn): AscendAttention(head_size=576, num_heads=16, num_kv_heads=1, scale=0.1147213867929261, backend=AscendMLAImpl)
(EngineCore_DP0 pid=414681)           )
(EngineCore_DP0 pid=414681)         )
(EngineCore_DP0 pid=414681)         (gate): ReplicatedLinear(in_features=2048, output_features=64, bias=False)
(EngineCore_DP0 pid=414681)         (input_layernorm): AscendRMSNorm(hidden_size=2048, eps=1e-06)
(EngineCore_DP0 pid=414681)         (post_attention_layernorm): AscendRMSNorm(hidden_size=2048, eps=1e-06)
(EngineCore_DP0 pid=414681)       )
(EngineCore_DP0 pid=414681)     )
(EngineCore_DP0 pid=414681)     (norm): AscendRMSNorm(hidden_size=2048, eps=1e-06)
(EngineCore_DP0 pid=414681)   )
(EngineCore_DP0 pid=414681)   (lm_head): AscendParallelLMHead(num_embeddings=102400, embedding_dim=2048, org_vocab_size=102400, num_embeddings_padded=102400, tp_size=1)
(EngineCore_DP0 pid=414681)   (logits_processor): AscendLogitsProcessor(vocab_size=102400, org_vocab_size=102400, scale=1.0, logits_as_input=False)
(EngineCore_DP0 pid=414681) )
(EngineCore_DP1 pid=414682) Error in _torch_cuda_wrapper: Attribute cudagraphs not exists in the runnable of cudagraph wrapper: CustomDeepseekV2ForCausalLM(
(EngineCore_DP1 pid=414682)   (model): DeepseekV2Model(
(EngineCore_DP1 pid=414682)     (embed_tokens): AscendVocabParallelEmbedding(num_embeddings=102400, embedding_dim=2048, org_vocab_size=102400, num_embeddings_padded=102400, tp_size=1)
(EngineCore_DP1 pid=414682)     (layers): ModuleList(
(EngineCore_DP1 pid=414682)       (0): DeepseekV2DecoderLayer(
(EngineCore_DP1 pid=414682)         (self_attn): CustomDeepseekV2MLAAttention(
(EngineCore_DP1 pid=414682)           (q_proj): AscendColumnParallelLinear(in_features=2048, output_features=3072, bias=False, tp_size=1, gather_output=False)
(EngineCore_DP1 pid=414682)           (kv_a_proj_with_mqa): ReplicatedLinear(in_features=2048, output_features=576, bias=False)
(EngineCore_DP1 pid=414682)           (kv_a_layernorm): AscendRMSNorm(hidden_size=512, eps=1e-06)
(EngineCore_DP1 pid=414682)           (kv_b_proj): AscendColumnParallelLinear(in_features=512, output_features=4096, bias=False, tp_size=1, gather_output=False)
(EngineCore_DP1 pid=414682)           (o_proj): CustomDeepseekV2RowParallelLinear(in_features=2048, output_features=2048, bias=False, tp_size=1, reduce_results=True)
(EngineCore_DP1 pid=414682)           (rotary_emb): AscendDeepseekScalingRotaryEmbedding(head_size=64, rotary_dim=64, max_position_embeddings=4096, base=10000, is_neox_style=False)
(EngineCore_DP1 pid=414682)           (mla_attn): AscendMultiHeadLatentAttention(
(EngineCore_DP1 pid=414682)             (mla_attn): AscendAttention(head_size=576, num_heads=16, num_kv_heads=1, scale=0.1147213867929261, backend=AscendMLAImpl)
(EngineCore_DP1 pid=414682)           )
(EngineCore_DP1 pid=414682)         )
(EngineCore_DP1 pid=414682)         (mlp): DeepseekV2MLP(
(EngineCore_DP1 pid=414682)           (gate_up_proj): AscendMergedColumnParallelLinear(in_features=2048, output_features=21888, bias=False, tp_size=1, gather_output=False)
(EngineCore_DP1 pid=414682)           (down_proj): AscendRowParallelLinear(in_features=10944, output_features=2048, bias=False, tp_size=1, reduce_results=True)
(EngineCore_DP1 pid=414682)           (act_fn): AscendSiluAndMul()
(EngineCore_DP1 pid=414682)         )
(EngineCore_DP1 pid=414682)         (input_layernorm): AscendRMSNorm(hidden_size=2048, eps=1e-06)
(EngineCore_DP1 pid=414682)         (post_attention_layernorm): AscendRMSNorm(hidden_size=2048, eps=1e-06)
(EngineCore_DP1 pid=414682)       )
(EngineCore_DP1 pid=414682)       (1-26): 26 x DeepseekV2DecoderLayer(
(EngineCore_DP1 pid=414682)         (self_attn): CustomDeepseekV2MLAAttention(
(EngineCore_DP1 pid=414682)           (q_proj): AscendColumnParallelLinear(in_features=2048, output_features=3072, bias=False, tp_size=1, gather_output=False)
(EngineCore_DP1 pid=414682)           (kv_a_proj_with_mqa): ReplicatedLinear(in_features=2048, output_features=576, bias=False)
(EngineCore_DP1 pid=414682)           (kv_a_layernorm): AscendRMSNorm(hidden_size=512, eps=1e-06)
(EngineCore_DP1 pid=414682)           (kv_b_proj): AscendColumnParallelLinear(in_features=512, output_features=4096, bias=False, tp_size=1, gather_output=False)
(EngineCore_DP1 pid=414682)           (o_proj): CustomDeepseekV2RowParallelLinear(in_features=2048, output_features=2048, bias=False, tp_size=1, reduce_results=True)
(EngineCore_DP1 pid=414682)           (rotary_emb): AscendDeepseekScalingRotaryEmbedding(head_size=64, rotary_dim=64, max_position_embeddings=4096, base=10000, is_neox_style=False)
(EngineCore_DP1 pid=414682)           (mla_attn): AscendMultiHeadLatentAttention(
(EngineCore_DP1 pid=414682)             (mla_attn): AscendAttention(head_size=576, num_heads=16, num_kv_heads=1, scale=0.1147213867929261, backend=AscendMLAImpl)
(EngineCore_DP1 pid=414682)           )
(EngineCore_DP1 pid=414682)         )
(EngineCore_DP1 pid=414682)         (gate): ReplicatedLinear(in_features=2048, output_features=64, bias=False)
(EngineCore_DP1 pid=414682)         (input_layernorm): AscendRMSNorm(hidden_size=2048, eps=1e-06)
(EngineCore_DP1 pid=414682)         (post_attention_layernorm): AscendRMSNorm(hidden_size=2048, eps=1e-06)
(EngineCore_DP1 pid=414682)       )
(EngineCore_DP1 pid=414682)     )
(EngineCore_DP1 pid=414682)     (norm): AscendRMSNorm(hidden_size=2048, eps=1e-06)
(EngineCore_DP1 pid=414682)   )
(EngineCore_DP1 pid=414682)   (lm_head): AscendParallelLMHead(num_embeddings=102400, embedding_dim=2048, org_vocab_size=102400, num_embeddings_padded=102400, tp_size=1)
(EngineCore_DP1 pid=414682)   (logits_processor): AscendLogitsProcessor(vocab_size=102400, org_vocab_size=102400, scale=1.0, logits_as_input=False)
(EngineCore_DP1 pid=414682) )
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714] EngineCore failed to start.
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714] Traceback (most recent call last):
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 701, in run_engine_core
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     engine_core = DPEngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 989, in __init__
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     super().__init__(vllm_config, local_client, handshake_address,
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 504, in __init__
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     super().__init__(vllm_config, executor_class, log_stats,
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 97, in __init__
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     self._initialize_kv_caches(vllm_config)
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/engine/core.py", line 195, in _initialize_kv_caches
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     self.model_executor.determine_available_memory())
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/executor/abstract.py", line 85, in determine_available_memory
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/executor/uniproc_executor.py", line 83, in collective_rpc
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     return [run_method(self.driver_worker, method, args, kwargs)]
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/utils/__init__.py", line 3121, in run_method
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     return func(*args, **kwargs)
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/worker_v1.py", line 281, in determine_available_memory
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     self.model_runner.profile_run()
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2718, in profile_run
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     hidden_states = self._dummy_run(self.max_num_tokens,
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 116, in decorate_context
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     return func(*args, **kwargs)
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2682, in _dummy_run
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2425, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/usr/local/lib/python3.11/contextlib.py", line 81, in inner
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     return func(*args, **kwds)
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm-ascend/vllm_ascend/worker/npu_ubatch_wrapper.py", line 129, in __call__
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     return super().__call__(*args, **kwargs)
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/worker/gpu_ubatch_wrapper.py", line 390, in __call__
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     if num_tokens not in self.cudagraphs \
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]                          ^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]   File "/home/z30071871/t00791201/sources/vllm/vllm/v1/worker/gpu_ubatch_wrapper.py", line 140, in __getattr__
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714]     raise AttributeError(f"Attribute {key} not exists in the runnable of "
(EngineCore_DP0 pid=414681) ERROR 01-14 15:16:37 [core.py:714] AttributeError: Attribute cudagraphs not exists in the runnable of cudagraph wrapper: CustomDeepseekV2ForCausalLM(