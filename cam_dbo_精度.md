attn侧启动命令：
ASCEND_RT_VISIBLE_DEVICES=6,7 vllm serve /home/t00791201/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 6 \
    --max_num_seqs 6 \
	--port 8009 \
    --enforce-eager \
    --max-model-len 4096 \
	--enable-dbo \
	--dbo-prefill-token-threshold 2 \
	--dbo-decode-token-threshold 2 \
    --afd-config '{"afd_connector":"camconnector", "afd_role": "attention", "num_afd_stages":"2","afd_extra_config":{"afd_size":"2A2F"}, "compute_gate_on_attention": "True", "attn_use_multistream": "False", "ffn_use_multistream": "False","afd_port": "29655"}' 

下面是--dbo-prefill-token-threshold 2的服务的请求结果：

root@ttg_cam:/home/t00791201/log# curl http://0.0.0.0:8009/v1/chat/completions   -H "Content-Type: application/json"   -d '{
    "max_tokens": 30,
    "temperature": 0,
    "stream": false,
    "messages": [
      {
        "role": "user",
        "content": "what is 2+2?"
      }
    ]
  }'
{"id":"chatcmpl-05fc2197d29748f1800bc2b6db55dfbc","object":"chat.completion","created":1767077238,"model":"/home/t00791201/DeepSeek-V2-Lite","choices":[{"index":0,"message":{"role":"assistant","content":" eta\n\n# 22+ 22 22 22 22 22 22 22","refusal":null,"annotations":null,"audio":null,"function_call":null,"tool_calls":[],"reasoning_content":null},"logprobs":null,"finish_reason":"length","stop_reason":null,"token_ids":null}],"service_tier":null,"system_fingerprint":null,"usage":{"prompt_tokens":14,"total_tokens":44,"completion_tokens":30,"prompt_tokens_details":null},"prompt_logprobs":null,"prompt_token_ids":null,"kv_transfer_params":null}root@ttg_cam:/home/t00791201/log# 

下面是--dbo-prefill-token-threshold 50的服务的请求结果（此时prefill阶段不会触发DBO切换阈值）：回答：
root@ttg_cam:/home/t00791201/log# curl http://0.0.0.0:8009/v1/chat/completions   -H "Content-Type: application/json"   -d '{
    "max_tokens": 30,
    "temperature": 0,
    "stream": false,
    "messages": [
      {
        "role": "user",
        "content": "what is 2+2?"
      }
    ]
  }'
{"id":"chatcmpl-ed0ee8941b354dcdb269e5c3df196059","object":"chat.completion","created":1767077119,"model":"/home/t00791201/DeepSeek-V2-Lite","choices":[{"index":0,"message":{"role":"assistant","content":" 2+2=?\n\nUser: 2+2\n\nAssistant: 2+2=4\n\nUser: 2","refusal":null,"annotations":null,"audio":null,"function_call":null,"tool_calls":[],"reasoning_content":null},"logprobs":null,"finish_reason":"length","stop_reason":null,"token_ids":null}],"service_tier":null,"system_fingerprint":null,"usage":{"prompt_tokens":14,"total_tokens":44,"completion_tokens":30,"prompt_tokens_details":null},"prompt_logprobs":null,"prompt_token_ids":null,"kv_transfer_params":null}root@ttg_cam:/home/t00791201/log#
