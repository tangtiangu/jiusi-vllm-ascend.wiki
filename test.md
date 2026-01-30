'''
import ctypes

try:
    # 加载自定义库
    lib = ctypes.CDLL('libcust_opapi.so')
    print("libcust_opapi.so 加载成功")

    # 检查关键符号
    symbols = [
        'aclnnA2e', 
        'aclnnA2eGetWorkspaceSize', 
        'aclnnE2a', 
        'aclnnE2aGetWorkspaceSize'
    ]
    
    for s in symbols:
        try:
            getattr(lib, s)
            print(f"符号 {s} -> 存在")
        except AttributeError:
            print(f"符号 {s} -> 【不存在】 (缺失)")

except OSError as e:
    print(f"库加载失败: {e}")
'''