`
import os
import ctypes
from cam_ge_operator import cam_a2e, cam_e2a

logger = init_logger(__name__)

def _preload_cust_opapi():
    """Try to preload libcust_opapi.so to resolve symbol lookup errors."""
    lib_name = "libcust_opapi.so"
    try:
        # 1. Try loading directly (relies on LD_LIBRARY_PATH)
        ctypes.CDLL(lib_name, mode=ctypes.RTLD_GLOBAL)
        logger.info(f"Successfully preloaded {lib_name}")
        return
    except OSError:
        pass

    # 2. Try finding it relative to umdk_cam_op_lib
    try:
        if hasattr(umdk_cam_op_lib, "__file__"):
            module_path = os.path.dirname(umdk_cam_op_lib.__file__)
            # Common locations
            candidate_paths = [
                os.path.join(module_path, lib_name),
                os.path.join(module_path, "lib", lib_name),
                os.path.join(os.path.dirname(module_path), lib_name),
                os.path.join(os.path.dirname(module_path), "lib", lib_name),
            ]
            
            for path in candidate_paths:
                if os.path.exists(path):
                    try:
                        ctypes.CDLL(path, mode=ctypes.RTLD_GLOBAL)
                        logger.info(f"Successfully preloaded {lib_name} from {path}")
                        return
                    except OSError as e:
                        logger.warning(f"Found {lib_name} at {path} but failed to load: {e}")
    except Exception as e:
        logger.warning(f"Error during {lib_name} preloading: {e}")

_preload_cust_opapi()
`