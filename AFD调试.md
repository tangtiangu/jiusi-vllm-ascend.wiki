请求结果：
curl http://127.0.0.1:8008/v1/chat/completions   -H "Content-Type: application/json"   -d '{
    "max_tokens": 10,
    "temperature": 0,
    "stream": false,
    "messages": [
      {
        "role": "user",
        "content": "Hi, how are you"
      }
    ]
  }'
v11正常响应结果：
{"id":"chatcmpl-12718497dc7e4594a12a95859b2de493","object":"chat.completion","created":1770797346,"model":"/home/c00945949/weight/DeepSeek-V3.1_w8a8mix_mtp/","choices":[{"index":0,"message":{"role":"assistant","content":"Great to hear! How can I help you today?","refusal":null,"annotations":null,"audio":null,"function_call":null,"tool_calls":[],"reasoning_content":null},"logprobs":null,"finish_reason":"stop","stop_reason":null,"token_ids":null}],"service_tier":null,"system_fingerprint":null,"usage":{"prompt_tokens":9,"total_tokens":21,"completion_tokens":12,"prompt_tokens_details":null},"prompt_logprobs":null,"prompt_token_ids":null,"kv_transfer_params":null}root@ttg_cam_11:/home/t00791201/scripts# 
v13精度异常结果：
{"id":"chatcmpl-9ae378bb120a0375","object":"chat.completion","created":1770785214,"model":"/home/c00945949/weight/DeepSeek-V3.1_w8a8mix_mtp/","choices":[{"index":0,"message":{"role":"assistant","content":"3 \n \n     ","refusal":null,"annotations":null,"audio":null,"function_call":null,"tool_calls":[],"reasoning":null,"reasoning_content":null},"logprobs":null,"finish_reason":"length","stop_reason":null,"token_ids":null}],"service_tier":null,"system_fingerprint":null,"usage":{"prompt_tokens":9,"total_tokens":19,"completion_tokens":10,"prompt_tokens_details":null},"prompt_logprobs":null,"prompt_token_ids":null,"kv_transfer_params":null}root@ttg_afd_13:/home/ttg/scripts# 

拉起命令：
export IF_NAME="enp8s0f4u1"
export LOCAL_IP="141.61.73.133"

export HCCL_IF_IP=${LOCAL_IP}
export HCCL_SOCKET_IFNAME=${IF_NAME}
export GLOO_SOCKET_IFNAME=${IF_NAME}
export TP_SOCKET_IFNAME=${IF_NAME}
export HCCL_BUFFSIZE=2048
export HCCL_EXEC_TIMEOUT=100
export ASCEND_LAUNCH_BLOCKING=0
export PYTORCH_NPU_ALLOC_CONF=max_split_size_mb:256
export ASCEND_RT_VISIBLE_DEVICES=0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15

export TORCHDYNAMO_VERBOSE=1
export OMP_PROC_BIND=false
export OMP_NUM_THREADS=100
export HCCL_BUFFSIZE=2048
export VLLM_USE_V1=1
export VLLM_VERSION="v0.13.0"
export VLLM_ENGINE_ITERATION_TIMEOUT_S=600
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
        --enforce-eager \
        --afd-config \
        '{
           "afd_connector": "camm2nconnector",
           "afd_role": "attention",
           "num_afd_stages": "1",
           "afd_extra_config": {
             "afd_size": "16A16F"
           },
           "compute_gate_on_attention": "True",
	         "afd_host": "141.61.73.132",
           "afd_port": "29455",
		   "quant_mode": "0"
         }' 2>&1 | tee /home/ttg/log/v13_attn_eager_cam_mode_0.log


# FFN
export IF_NAME="enp8s0f4u1"
export LOCAL_IP="141.61.73.132"

export HCCL_IF_IP=${LOCAL_IP}
export HCCL_SOCKET_IFNAME=${IF_NAME}
export GLOO_SOCKET_IFNAME=${IF_NAME}
export TP_SOCKET_IFNAME=${IF_NAME}
export HCCL_BUFFSIZE=2048
export HCCL_EXEC_TIMEOUT=100
export ASCEND_LAUNCH_BLOCKING=0
export PYTORCH_NPU_ALLOC_CONF=max_split_size_mb:256
export ASCEND_RT_VISIBLE_DEVICES=0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15

export TORCHDYNAMO_VERBOSE=1
export OMP_PROC_BIND=false
export OMP_NUM_THREADS=100
export HCCL_BUFFSIZE=2048
export VLLM_USE_V1=1
export VLLM_VERSION="v0.13.0"
export VLLM_ENGINE_ITERATION_TIMEOUT_S=600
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
        --enforce-eager \
        --afd-config \
        '{
           "afd_connector": "camm2nconnector",
           "num_afd_stages": "1",
           "afd_role": "ffn",
           "afd_extra_config": {
             "afd_size": "16A16F"
           },
           "compute_gate_on_attention": "True",
	         "afd_host": "141.61.73.132",
           "afd_port": "29455",
		   "quant_mode": "0"
         }' 2>&1 | tee /home/ttg/log/v13_ffn_eager_cam_model_0.log

