        # TODO(yxj):move to p2p
        # hidden_states是dispatch之后的，shape第一维是group_list[-1],self.max_num_token*8*2
        if hidden_states.dtype == torch.int8 and dynamic_scale is not None:
            forward_context = get_forward_context()
            forward_context.afd_dynamic_scale = dynamic_scale
            
        shared_out = self._shared_experts(hidden_states)