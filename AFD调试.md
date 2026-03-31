vllm serve "$MODEL_PATH" \
    --data-parallel-size $NUM_DEVICES \
    --enable-expert-parallel \
    --max_num_batched_tokens $BSIZE \
    --compilation-config "$COMPILATION_CONFIG"  \
    --dbo-prefill-token-threshold 12 \
    --dbo-decode-token-threshold 2 \
    --no-enable-prefix-caching \
    --trust-remote-code \
    --gpu-memory-utilization 0.9 \
    --ubatch-size $UBATCH_SIZE \
    --max_num_seqs $BSIZE \
    --max-model-len $MAX_MODEL_LEN \
    --afd-config "$AFD_CONFIG" \
    --additional-config '{
        "enable_force_load_balance": "True",
        "mix_placement": "True",
        "expert_map_path": "/home/ttg_p2p/scripts/afd/vllm-ascend-afd-auto-script/asymmetry/expert_map8_mix_dsv2_lite.json"
    }' \
    --kv-transfer-config '{
        "kv_connector": "DecodeBenchConnector",
        "kv_role": "kv_both",
        "kv_connector_extra_config": {
            "fill_mean": 0.015,
            "fill_std": 0.0
        }
    }' \
   2>&1  > "$LOG_FILE"

0;36m(EngineCore_DP0 pid=167313)^[[0;0m INFO 03-31 16:51:26 [eplb_utils.py:66] ttg init_eplb_config expert_map_path: None