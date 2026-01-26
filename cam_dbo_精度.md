./output/comm_operator/run/CAM_ascend910_93_ubuntu_aarch64.run --install-path=/usr/local/Ascend/ascend-toolkit/latest/opp
pip install torch_npu-2.7.1+gitd8185e7-cp311-cp311-linux_aarch64.whl --force-reinstall --no-deps
source /usr/local/Ascend/ascend-toolkit/latest/opp/vendors/CAM/bin/set_env.bash

root@ttg_cam_v13:/home/z30071871/ttg/sources/vllm-ascend# vllm --help
Segmentation fault (core dumped)