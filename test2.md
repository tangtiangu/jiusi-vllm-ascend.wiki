graph TD
    subgraph "Attention Side (Client)"
        A1[Compute Gate / Router Logits] --> A2[Select Experts TopK]
        A2 --> A3[Send: Hidden States + TopK Info]
        A3 -- "CAM A2E (Network)" --> F1
    end

    subgraph "FFN Side (Server)"
        F1[CAMM2NAFDConnector.recv_attn_output]
        F1 -- "Output: Permuted Hidden States (BF16), Group List" --> F2
        
        subgraph "NPUFFNModelRunner Loop"
            F2 --> F3[DeepseekV2MoE.afd_forward]
            F3 --> F4[AscendSharedFusedMoE.afd_m2n_ffn_compute]
        end

        subgraph "AscendSharedFusedMoE.afd_m2n_ffn_compute"
            F4 --> F5_Shared[Shared Experts Compute]
            F4 --> F6_Routed[Routed Experts Compute]
            
            subgraph "Shared Experts"
                F5_Shared -- "SiluAndMul" --> F5_Out[Shared Output]
            end

            subgraph "Routed Experts (moe_mlp.py)"
                F6_Routed --> F7[unified_apply_mlp]
                F7 -- "with_quant=True" --> F8[quant_apply_mlp]
                
                F8 -- "dynamic_scale is None" --> F9[torch_npu.npu_dynamic_quant]
                F9 -- "Input: BF16 -> INT8" --> F10
                
                F10[Grouped MatMul 1]
                note1[Weight: INT8\nInput: INT8] -.-> F10
                
                F10 -- "Gate + Up Proj" --> F11[SwiGLU Activation]
                F11 --> F12[Grouped MatMul 2]
                note2[Weight: INT8\nInput: INT8] -.-> F12
                
                F12 -- "Down Proj" --> F13[Routed Output]
            end
            
            F5_Out & F13 --> F14[Add Shared & Routed Outputs]
        end
        
        F14 --> F15[Send: FFN Output]
        F15 -- "CAM E2A (Network)" --> A_Recv
    end
    
    subgraph "Attention Side"
        A_Recv[Receive FFN Output] --> A_Next[Next Layer]
    end