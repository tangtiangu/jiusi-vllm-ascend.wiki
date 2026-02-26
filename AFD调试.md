ider converting the list to a single numpy.ndarray with numpy.array() before converting to a tensor. (Triggered internally at /pytorch/torch/csrc/utils/tensor_new.cpp:253.)
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757] WorkerProc failed to start.
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757] Traceback (most recent call last):
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 728, in worker_main
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     worker = WorkerProc(*args, **kwargs)
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/v1/executor/multiproc_executor.py", line 565, in __init__
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     self.worker.load_model()
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/worker.py", line 459, in load_model
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     self.model_runner.load_model()
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2636, in load_model
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     self.model = get_model(vllm_config=self.vllm_config)
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/model_loader/base_loader.py", line 49, in load_model
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     model = initialize_model(
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]             ^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/model_loader/utils.py", line 48, in initialize_model
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     return model_class(vllm_config=vllm_config, prefix=prefix)
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1801, in __init__
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     self.model = self.model_cls(
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]                  ^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/compilation/decorators.py", line 291, in __init__
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     old_init(self, **kwargs)
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1528, in __init__
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     self.start_layer, self.end_layer, self.layers = make_layers(
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]                                                     ^^^^^^^^^^^^
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/utils.py", line 605, in make_layers
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     + [
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]       ^
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/utils.py", line 606, in <listcomp>
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     maybe_offload_to_cpu(layer_fn(prefix=f"{prefix}.{idx}"))
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1530, in <lambda>
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     lambda prefix: DeepseekV2DecoderLayer(
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]                    ^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm/vllm/model_executor/models/deepseek_v2.py", line 1250, in __init__
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     self.mlp = DeepseekV2MoE(
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]                ^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseekv3.py", line 112, in __init__
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     self.experts = SharedFusedMoE(
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]                    ^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 466, in __init__
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     AscendFusedMoE.__init__(self, **kwargs)
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/ops/fused_moe/fused_moe.py", line 213, in __init__
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     self.global_expert_map, self._expert_map, self.log2phy, self.global_redundant_expert_num = init_eplb_config(
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]                                                                                                ^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/eplb/core/eplb_utils.py", line 82, in init_eplb_config
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     global_placement = generate_global_placement(n_experts, ep_size,
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/home/ttg/sources/jiusi-vllm-ascend/vllm_ascend/eplb/core/eplb_utils.py", line 56, in generate_global_placement
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     return torch.tensor(groups, dtype=torch.int32)
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]   File "/usr/local/python3.11.13/lib/python3.11/site-packages/torch/utils/_device.py", line 103, in __torch_function__
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]     return func(*args, **kwargs)
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757]            ^^^^^^^^^^^^^^^^^^^^^
(Worker_TP0_EP0 pid=17658) ERROR 02-26 14:47:07 [multiproc_executor.py:757] ValueError: expected sequence of length 17 at dim 1 (got 16)

启动命令：
export IF_NAME="enp8s0f4u1"
export LOCAL_IP="141.61.73.131"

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
		--additional-config '{"mix_placement": "True"}' \
        --afd-config \
        '{
           "afd_connector": "camm2nconnector",
           "afd_role": "attention",
           "num_afd_stages": "1",
           "afd_extra_config": {
             "afd_size": "16A16F"
           },
           "compute_gate_on_attention": "True",
	         "afd_host": "141.61.73.133",
           "afd_port": "29455",
		   "quant_mode": "0"
         }' 2>&1 | tee /home/ttg/log/v13_attn_eager_cam_1.log


# FFN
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
		--additional-config '{"mix_placement": "True"}' \
        --afd-config \
        '{
           "afd_connector": "camm2nconnector",
           "num_afd_stages": "1",
           "afd_role": "ffn",
           "afd_extra_config": {
             "afd_size": "16A16F"
           },
           "compute_gate_on_attention": "True",
	         "afd_host": "141.61.73.133",
           "afd_port": "29455",
		   "quant_mode": "0"
         }' 2>&1 | tee /home/ttg/log/v13_ffn_eager_cam_1.log
