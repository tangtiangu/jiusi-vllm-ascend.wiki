   def build_decode_metadata(
        self,
        common_prefix_len: int,
        common_attn_metadata: AscendCommonAttentionMetadata,
    ) -> AscendMLADecodeMetadata:
        num_reqs = common_attn_metadata.num_reqs
        query_start_loc_cpu = common_attn_metadata.query_start_loc_cpu

        input_positions = common_attn_metadata.positions[:self.
                                                         num_actual_tokens].long(
                                                         )

        # Notice that num_decodes != num_decode_tokens in SpecDecoding Scenario
        # For MTP+AFD: when query_start_loc is padded for cudagraph, num_decodes
        # can exceed the actual tokens. npu_fused_infer_attention_score requires
        # the last element of actual_seq_lengths to equal T (num_tokens), so we
        # must use the slice corresponding to actual tokens only.
        num_actual_reqs = (
            query_start_loc_cpu[1:] <= self.num_actual_tokens
        ).sum().item()
        num_actual_reqs = max(1, num_actual_reqs)
        actual_seq_lengths_q = query_start_loc_cpu[1:num_actual_reqs +
                                                  1].tolist()