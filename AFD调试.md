# 安装 vllm
cd jiusi-vllm
VLLM_VERSION_OVERRIDE=0.13.0rc1 pip install -e .

# 安装 vllm-ascend
cd ../jiusi-vllm-ascend
VLLM_VERSION_OVERRIDE=0.13.0 pip install -e .
