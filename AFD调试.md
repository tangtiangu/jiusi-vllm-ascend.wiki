推理结果：
oot@ttg_afd_13_p2p:/home/ttg_p2p/scripts# bash single.sh
{"id":"chatcmpl-960ed36b7b450650","object":"chat.completion","created":1773054775,"model":"/home/ttg/DeepSeek-V2
-Lite","choices":[{"index":0,"message":{"role":"assistant","content":" Deep learning is a machine learning appro
ach that is used to train deep learning models by learning complex representations called features through Deep
learning. Deep learning models are based on representation learning, where they learn features by learning compl
ex patterns between input data.\n\n## Table","refusal":null,"annotations":null,"audio":null,"function_call":null
,"tool_calls":[],"reasoning":null,"reasoning_content":null},"logprobs":null,"finish_reason":"length","stop_reaso
n":null,"token_ids":null}],"service_tier":null,"system_fingerprint":null,"usage":{"prompt_tokens":12,"total_toke
ns":62,"completion_tokens":50,"prompt_tokens_details":null},"prompt_logprobs":null,"prompt_token_ids":null,"kv_t
ransfer_params":null}root@ttg_afd_13_p2p:/home/ttg_p2p/scripts#
root@ttg_afd_13_p2p:/home/ttg_p2p/scripts#
root@ttg_afd_13_p2p:/home/ttg_p2p/scripts#
root@ttg_afd_13_p2p:/home/ttg_p2p/scripts# cp single.sh  single_2.sh
root@ttg_afd_13_p2p:/home/ttg_p2p/scripts# vim single_2.sh
root@ttg_afd_13_p2p:/home/ttg_p2p/scripts# bash single_2.sh
{"id":"chatcmpl-aa378c0af60e10e0","object":"chat.completion","created":1773054824,"model":"/home/ttg/DeepSeek-V2
-Lite","choices":[{"index":0,"message":{"role":"assistant","content":" How are you?\n\n1) The pronunciation of [
] is not clear.\n\n(1)) ) ) ) 领导的 ject ( sw— | | | | | | | | | | | | | | | | |","refusal":null,"annotations":
null,"audio":null,"function_call":null,"tool_calls":[],"reasoning":null,"reasoning_content":null},"logprobs":nul
l,"finish_reason":"length","stop_reason":null,"token_ids":null}],"service_tier":null,"system_fingerprint":null,"
usage":{"prompt_tokens":11,"total_tokens":61,"completion_tokens":50,"prompt_tokens_details":null},"prompt_logpro
bs":null,"prompt_token_ids":null,"kv_transfer_params":null}root@ttg_afd_13_p2p:/home/ttg_p2p/scripts#
root@ttg_afd_13_p2p:/home/ttg_p2p/scripts#
root@ttg_afd_13_p2p:/home/ttg_p2p/scripts# cat single.sh
curl http://127.0.0.1:8008/v1/chat/completions   -H "Content-Type: application/json"   -d '{
    "max_tokens": 50,
    "temperature": 0,
    "stream": false,
    "messages": [
      {
        "role": "user",
        "content": "what is deep learning?"
      }
    ]
  }'
root@ttg_afd_13_p2p:/home/ttg_p2p/scripts# cat single_2.sh
curl http://127.0.0.1:8008/v1/chat/completions   -H "Content-Type: application/json"   -d '{
    "max_tokens": 50,
    "temperature": 0,
    "stream": false,
    "messages": [
      {
        "role": "user",
        "content": "how are you?"
      }
    ]
  }'

启动命令：
ASCEND_RT_VISIBLE_DEVICES=0,1 vllm serve /home/ttg/DeepSeek-V2-Lite \
	--data-parallel-size 2 \
    --enable_expert_parallel \
    --max_num_batched_tokens 20 \
    --max_num_seqs 20 \
	--port 8008 \
    --enforce-eager \
    --max-model-len 4096 \
	--additional-config '{"mix_placement": "True", "expert_map_path": "/home/ttg/scripts/expert_map2_mix_dsv2_lite.json"}' |& tee /home/ttg/log/v13_top9.log