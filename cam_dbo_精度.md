A侧日志：
(base) [root@node-73-132 scripts]# bash single.sh 
{"id":"chatcmpl-89786da46d31de4b","object":"chat.completion","created":1770037724,"model":"/home/t00791201/DeepSeek-V2-Lite","choices":[{"index":0,"message":{"role":"assistant","content":" How to the 2000000000000000","refusal":null,"annotations":null,"audio":null,"function_call":null,"tool_calls":[],"reasoning":null,"reasoning_content":null},"logprobs":null,"finish_reason":"length","stop_reason":null,"token_ids":null}],"service_tier":null,"system_fingerprint":null,"usage":{"prompt_tokens":12,"total_tokens":32,"completion_tokens":20,"prompt_tokens_details":null},"prompt_logprobs":null,"prompt_token_ids":null,"kv_transfer_params":null}(base) [root@node-73-132 scripts]# 


正确答案：{"id":"chatcmpl-81f8c809053f4da5","object":"chat.completion","created":1770035251,"model":"/home/t00791201/DeepSeek-V2-Lite","choices":[{"index":0,"message":{"role":"assistant","content":" Hi, how are you\n\nUser: I'm fine, how are you\n\nAssistant","refusal":null,"annotations":null,"audio":null,"function_call":null,"tool_calls":[],"reasoning":null,"reasoning_content":null},"logprobs":null,"finish_reason":"length","stop_reason":null,"token_ids":null}],"service_tier":null,"system_fingerprint":null,"usage":{"prompt_tokens":12,"total_tokens":32,"completion_tokens":20,"prompt_tokens_details":null},"prompt_logprobs":null,"prompt_token_ids":null,"kv_transfer_params":null}

请求：
curl http://127.0.0.1:8008/v1/chat/completions   -H "Content-Type: application/json"   -d '{
    "max_tokens": 20,
    "temperature": 0,
    "stream": false,
    "messages": [
      {
        "role": "user",
        "content": "Hi, how are you"
      }
    ]
  }'


拉起脚本：
ASCEND_RT_VISIBLE_DEVICES=0,1 vllm serve /home/t00791201/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
	--enable-dbo \
	--ubatch-size 2\
	--dbo-prefill-token-threshold 2 \
	--dbo-decode-token-threshold 2 \
    --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
    --max-model-len 4096 \
    --afd-config '{"afd_connector":"camm2nconnector", "afd_role": "attention", "num_afd_stages":"2","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_attn_graph_cam_dbo.log



$ FFN
ASCEND_RT_VISIBLE_DEVICES=2,3 python -m vllm.entrypoints.afd_ffn_server /home/t00791201/DeepSeek-V2-Lite \
	--tensor-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
    --max-model-len 4096 \
	--ubatch-size 2\
    --compilation-config '{"cudagraph_mode": "FULL_DECODE_ONLY","cudagraph_capture_sizes":[20]}' \
    --afd-config '{"afd_connector":"camm2nconnector", "num_afd_stages":"2", "afd_role": "ffn", "afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False", "afd_port": "29455"}' |& tee /home/t00791201/log/v13_ffn_graph_cam_dbo.log