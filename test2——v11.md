def _pad_group_list_for_mix_placement(
    group_list: torch.Tensor,
    num_shared_experts: int,
    group_list_type: int = 1
) -> torch.Tensor:
    """
    为 mix_placement 模式扩展 group_list，添加共享专家的 token 数量
    
    Args:
        group_list: 原始 group_list，shape: (num_experts,) 或 (num_experts+1,)
        num_shared_experts: 共享专家数量
        group_list_type: 0=差分模式, 1=累计模式
    
    Returns:
        扩展后的 group_list，shape: (num_experts + num_shared_experts,)
    """
    if num_shared_experts == 0:
        return group_list
    
    if group_list_type == 0:
        # 差分模式：共享专家的 token 数量为 0
        pad_shared_tokens = torch.zeros(
            num_shared_experts,
            dtype=group_list.dtype,
            device=group_list.device
        )
    else:
        # 累计模式：共享专家的 token 数量 = 最后一个元素
        # 因为所有 token 都会被路由到共享专家
        last_token_count = group_list[-1]
        pad_shared_tokens = torch.full(
            num_shared_experts,
            last_token_count,
            dtype=group_list.dtype,
            device=group_list.device
        )
    
    return torch.cat([group_list, pad_shared_tokens], dim=0)


def update_metadata(self, metadata, recv_output):
    ascend_config = get_ascend_config()
    mix_placement = getattr(ascend_config, "mix_placement", False)
    
    # 扩展 group_list 以支持 mix_placement
    if mix_placement and recv_output.group_list is not None:
        hf_config = self.config.model_config.hf_config
        num_shared_experts = hf_config.n_shared_experts
        
        # 从 forward_context 获取 group_list_type（如果有）
        forward_context = get_forward_context()
        group_list_type = getattr(forward_context, 'group_list_type', 1)
        
        recv_output.group_list = _pad_group_list_for_mix_placement(
            recv_output.group_list,
            num_shared_experts,
            group_list_type
        )
    
    metadata.handle = [
        recv_output.topk_ids,
        recv_output.topk_weights,
        recv_output.expand_idx,
        recv_output.group_list,  # 使用扩展后的 group_list
        recv_output.ep_recv_counts,
        recv_output.atten_batch_size
    ]
