(EngineCore_DP1 pid=49141)     self.model = get_model(vllm_config=self.vllm_config)
(EngineCore_DP1 pid=49141)                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=49141)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/model_loader/__init__.py", line 132, in get_model
(EngineCore_DP1 pid=49141)     return loader.load_model(vllm_config=vllm_config, model_config=model_config)
(EngineCore_DP1 pid=49141)            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=49141)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/model_loader/base_loader.py", line 55, in load_model
(EngineCore_DP1 pid=49141)     self.load_weights(model, model_config)
(EngineCore_DP1 pid=49141)   File "/home/ttg_p2p/sources/jiusi-vllm/vllm/model_executor/model_loader/default_loader.py", line 305, in load_weights
(EngineCore_DP1 pid=49141)     loaded_weights = model.load_weights(self.get_all_weights(model_config, model))
(EngineCore_DP1 pid=49141)                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=49141)   File "/home/ttg_p2p/sources/jiusi-vllm-ascend/vllm_ascend/patch/worker/patch_deepseekv3.py", line 286, in load_weights
(EngineCore_DP1 pid=49141)     if self.connector_name == "camp2pconnector":
(EngineCore_DP1 pid=49141)        ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP1 pid=49141)   File "/usr/local/python3.11.14/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1962, in __getattr__
(EngineCore_DP1 pid=49141)     raise AttributeError(
(EngineCore_DP1 pid=49141) AttributeError: 'DeepseekV2ForCausalLM' object has no attribute 'connector_name'