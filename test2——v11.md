# AFD吞吐量公式
throughput = attn_bs × micro_batch_num × attn_die / total_die / e2e_time × 1000

# 等价于
throughput = C × attn_bs / e2e_time  (C为常数)

# MoE层端到端时间（考虑微批次并行）
e2e_time_per_moe_layer = max(
    attn_time + moe_time + commu_time,                          # 串行模式
    max(attn_time, max(moe_time, commu_time)) * micro_batch_num # 并行模式
)



# 改进的搜索策略
def search_optimal_bs(self, attn_die, ffn_die):
    """找到最优吞吐的attn_bs，而不仅仅是满足约束的最大bs"""
    
    # Step 1: 二分搜索找到约束边界
    max_valid_bs = binary_search_max_bs()
    
    # Step 2: 在边界附近采样，验证吞吐量
    candidate_bs = [max_valid_bs, max_valid_bs//2, max_valid_bs//4, ...]
    
    # Step 3: 计算每个candidate的吞吐量
    best_throughput = 0
    best_bs = 0
    for bs in candidate_bs:
        result = self._evaluate_config(bs, attn_die, ffn_die)
        if result:
            throughput = bs * micro_batch_num * attn_die / total_die / result['e2e_time']
            if throughput > best_throughput:
                best_throughput = throughput
                best_bs = bs
    
    # Step 4: 返回最优吞吐的bs
    return best_bs, best_throughput