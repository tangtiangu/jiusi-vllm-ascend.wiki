    # For W8A8: weight_offset is for dequantization, not scale_bias
    # For W4A8: weight_offset is used as scale_bias for dequantization
    w1_scale_bias = getattr(layer, 'w13_weight_scale_second', None) if has_w1_scale_second else None
    w2_scale_bias = getattr(layer, 'w2_weight_scale_second', None) if has_w2_scale_second else None

    # For W8A8/W8A8_DYNAMIC: weight_offset is the dequantization offset
    # For W4A16: weight_offset is the dequantization offset
    w1_offset = getattr(layer, 'w13_weight_offset', None) if \
        (hasattr(layer, 'w13_weight_offset') and not has_w1_scale_second) else None
    w2_offset = getattr(layer, 'w2_weight_offset', None) if \
        (hasattr(layer, 'w2_weight_offset') and not has_w2_scale_second)
