ASCEND_RT_VISIBLE_DEVICES=8,9 vllm serve /home/j00586476/DSV2LiteWeight \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
	--enable-dbo \
	--ubatch-size 2 \
	--dbo-prefill-token-threshold 12 \
	--dbo-decode-token-threshold 2 \
    --max-model-len 4096 \
	--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
    --afd-config '{"afd_connector":"camp2pconnector", "afd_role": "attention", "num_afd_stages":"2","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29555"}' |& tee /home/ttg_p2p/log/attn_p2p.log



$ FFN
export VLLM_LOGGING_LEVEL=DEBUG
export TORCH_LOGS="+dynamic"


ASCEND_RT_VISIBLE_DEVICES=10,11 vllm serve /home/j00586476/DSV2LiteWeight \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \--ubatch-size 2 \
	--compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
    --afd-config '{"afd_connector":"camp2pconnector", "num_afd_stages":"2", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29555"}' |& tee /home/ttg_p2p/log/ffn_p2p.log