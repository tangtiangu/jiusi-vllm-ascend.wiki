packages/torch/_dynamo/symbolic_convert.py", line 2904, in _call
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.call_function(fn, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1193, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.push(fn.call_function(self, args, kwargs))  # type: ignore[arg-type]
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/functions.py", line 1055, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return super().call_function(tx, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/functions.py", line 529, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return super().call_function(tx, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/functions.py", line 293, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return tx.inline_user_function_return(self, [*self.self_args(), *args], kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1210, in inline_user_function_return
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return InliningInstructionTranslator.inline_call(self, fn, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 3698, in inline_call
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return tracer.inline_call_()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/decorators.py", line 475, in patched_inline_call
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return inline_call(self_)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 3901, in inline_call_
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.run()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1363, in run
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     while self.step():
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1267, in step
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.dispatch_table[inst.opcode](self, inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 834, in wrapper
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return inner_fn(self, inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 2910, in CALL
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self._call(inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 2904, in _call
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.call_function(fn, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1193, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.push(fn.call_function(self, args, kwargs))  # type: ignore[arg-type]
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/functions.py", line 1055, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return super().call_function(tx, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/functions.py", line 529, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return super().call_function(tx, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/functions.py", line 293, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return tx.inline_user_function_return(self, [*self.self_args(), *args], kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1210, in inline_user_function_return
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return InliningInstructionTranslator.inline_call(self, fn, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 3698, in inline_call
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return tracer.inline_call_()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/decorators.py", line 475, in patched_inline_call
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return inline_call(self_)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 3901, in inline_call_
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.run()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1363, in run
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     while self.step():
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1267, in step
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.dispatch_table[inst.opcode](self, inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 834, in wrapper
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return inner_fn(self, inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 2910, in CALL
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self._call(inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 2904, in _call
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.call_function(fn, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1193, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.push(fn.call_function(self, args, kwargs))  # type: ignore[arg-type]
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/lazy.py", line 201, in realize_and_forward
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return getattr(self.realize(), name)(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/functions.py", line 529, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return super().call_function(tx, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/functions.py", line 293, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return tx.inline_user_function_return(self, [*self.self_args(), *args], kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1210, in inline_user_function_return
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return InliningInstructionTranslator.inline_call(self, fn, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 3698, in inline_call
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return tracer.inline_call_()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/decorators.py", line 475, in patched_inline_call
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return inline_call(self_)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 3901, in inline_call_
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.run()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1363, in run
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     while self.step():
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1267, in step
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.dispatch_table[inst.opcode](self, inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 834, in wrapper
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return inner_fn(self, inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 2910, in CALL
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self._call(inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 2904, in _call
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.call_function(fn, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1193, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.push(fn.call_function(self, args, kwargs))  # type: ignore[arg-type]
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/lazy.py", line 201, in realize_and_forward
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return getattr(self.realize(), name)(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/functions.py", line 529, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return super().call_function(tx, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/functions.py", line 293, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return tx.inline_user_function_return(self, [*self.self_args(), *args], kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1210, in inline_user_function_return
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return InliningInstructionTranslator.inline_call(self, fn, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 3698, in inline_call
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return tracer.inline_call_()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/decorators.py", line 475, in patched_inline_call
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return inline_call(self_)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 3901, in inline_call_
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.run()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1363, in run
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     while self.step():
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1267, in step
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.dispatch_table[inst.opcode](self, inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 834, in wrapper
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return inner_fn(self, inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 2910, in CALL
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self._call(inst)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 2904, in _call
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.call_function(fn, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1193, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self.push(fn.call_function(self, args, kwargs))  # type: ignore[arg-type]
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/lazy.py", line 201, in realize_and_forward
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return getattr(self.realize(), name)(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/torch.py", line 1338, in call_function
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     tensor_variable = wrap_fx_proxy(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/builder.py", line 2559, in wrap_fx_proxy
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return wrap_fx_proxy_cls(target_cls=TensorVariable, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/builder.py", line 2625, in wrap_fx_proxy_cls
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return _wrap_fx_proxy(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/builder.py", line 2723, in _wrap_fx_proxy
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     example_value = get_fake_value(proxy.node, tx, allow_non_graph_fake=True)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/utils.py", line 3253, in get_fake_value
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     ret_val = wrap_fake_exception(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/utils.py", line 2753, in wrap_fake_exception
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return fn()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/utils.py", line 3254, in <lambda>
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     lambda: run_node(tx.output, node, args, kwargs, nnmodule)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/utils.py", line 3421, in run_node
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return node.target(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 1243, in __call__
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self._op(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_stats.py", line 28, in wrapper
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return fn(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_subclasses/fake_tensor.py", line 1352, in __torch_dispatch__
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self.dispatch(func, types, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_subclasses/fake_tensor.py", line 2058, in dispatch
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self._cached_dispatch_impl(func, types, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_subclasses/fake_tensor.py", line 1487, in _cached_dispatch_impl
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     output = self._dispatch_impl(func, types, args, kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_subclasses/fake_tensor.py", line 2717, in _dispatch_impl
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     r = func(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_ops.py", line 829, in __call__
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self._op(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_stats.py", line 28, in wrapper
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return fn(*args, **kwargs)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_subclasses/fake_tensor.py", line 827, in __torch_dispatch__
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return handler(args)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_subclasses/fake_tensor.py", line 3132, in <lambda>
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     torch.ops.aten.size.default: lambda args: tuple(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_subclasses/fake_tensor.py", line 3133, in <genexpr>
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     int(s) for s in cast(Tensor, args[0]).size()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/__init__.py", line 435, in __int__
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self.node.int_()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/fx/experimental/sym_node.py", line 468, in int_
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self.guard_int("", 0)  # NB: uses Python backtrace
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/fx/experimental/sym_node.py", line 518, in guard_int
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     r = self.evaluate()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/fx/experimental/sym_node.py", line 512, in evaluate
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self.shape_env.evaluate_sym_node(self, size_oblivious)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 7223, in evaluate_sym_node
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self.evaluate_expr(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 7323, in evaluate_expr
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self._inner_evaluate_expr(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/fx/experimental/recording.py", line 272, in wrapper
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return retlog(fn(*args, **kwargs))
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 7346, in _inner_evaluate_expr
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return self._evaluate_expr(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 7615, in _evaluate_expr
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self._maybe_guard_rel(g)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 6868, in _maybe_guard_rel
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self._refine_ranges(expr)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 7819, in _refine_ranges
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     self._set_replacement(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 6768, in _set_replacement
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     CapturedTraceback.extract(cpp=True)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_traceback.py", line 212, in extract
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     torch._C._profiler.gather_traceback(python=True, script=script, cpp=cpp),
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0] 
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0] 
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0] User stack:
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/patch/worker/patch_deepseek.py", line 52, in forward
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     hidden_states, residual = self.forward_m2n(hidden_states, residual, positions, afd_metadata,
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1597, in forward_m2n
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     layer.compute_attn_output(positions, hidden_states, residual)
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1419, in compute_attn_output
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     topk_weights, topk_ids = afd_connector.select_experts(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/distributed/CAMM2NAFDConnector.py", line 195, in select_experts
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     return select_experts(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/ops/fused_moe/experts_selector.py", line 73, in select_experts
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     topk_weights, topk_ids = _select_experts_with_fusion_ops(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/ops/fused_moe/experts_selector.py", line 221, in _select_experts_with_fusion_ops
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0]     topk_weights, topk_ids, _ = torch.ops._C_ascend.moe_gating_top_k(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.641000 268415 torch/_guards.py:362] [0/0] 
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.644000 268415 torch/_guards.py:364] [0/0] Created at:
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.644000 268415 torch/_guards.py:364] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 730, in transform
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.644000 268415 torch/_guards.py:364] [0/0]     tracer = InstructionTranslator(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.644000 268415 torch/_guards.py:364] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 3325, in __init__
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.644000 268415 torch/_guards.py:364] [0/0]     output=OutputGraph(
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.644000 268415 torch/_guards.py:364] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/output_graph.py", line 445, in __init__
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.644000 268415 torch/_guards.py:364] [0/0]     self.init_ambient_guards()
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.644000 268415 torch/_guards.py:364] [0/0]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/output_graph.py", line 613, in init_ambient_guards
(EngineCore_DP0 pid=268415) [rank0]:E0131 09:29:05.644000 268415 torch/_guards.py:364] [0/0]     self.guards.add(ShapeEnvSource().make_guard(GuardBuilder.SHAPE_ENV))
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68] EngineCore failed to start.
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68] Traceback (most recent call last):
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 59, in run_engine_core
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     engine_core = EngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]                                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 347, in determine_available_memory
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2734, in profile_run
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     super().profile_run()
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 4576, in profile_run
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]                                         ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2666, in _dummy_run
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2142, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/compilation/acl_graph.py", line 113, in __call__
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return self.runnable(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1861, in forward
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/decorators.py", line 526, in __call__
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     output = TorchCompileWithNoGuardsWrapper.__call__(self, *args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/wrapper.py", line 218, in __call__
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return self._call_with_optional_nvtx_range(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/wrapper.py", line 109, in _call_with_optional_nvtx_range
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return callable_fn(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 736, in compile_wrapper
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return fn(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 1495, in __call__
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return self._torchdynamo_orig_callable(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 629, in __call__
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return _compile(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]            ^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 1111, in _compile
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     guarded_code = compile_inner(code, one_graph, hooks, transform)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_utils_internal.py", line 97, in wrapper_function
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return function(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 793, in compile_inner
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return _compile_inner(code, one_graph, hooks, transform)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 942, in _compile_inner
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     check_fn = CheckFunctionManager(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]                ^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/guards.py", line 2798, in __init__
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     builder, guard_manager = self.build_guards(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]                              ^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/guards.py", line 3056, in build_guards
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     guard.create(builder)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_guards.py", line 360, in create
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return self.create_fn(builder, self)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/guards.py", line 2110, in SHAPE_ENV
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     python_code_parts, verbose_code_parts = _get_code_parts(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]                                             ^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/guards.py", line 2084, in _get_code_parts
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return output_graph.shape_env.produce_guards_verbose(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/fx/experimental/symbolic_shapes.py", line 5932, in produce_guards_verbose
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     raise ConstraintViolationError(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68] torch.fx.experimental.symbolic_shapes.ConstraintViolationError: Constraints violated (L['input_ids'].size()[0])! For more information, run with TORCH_LOGS="+dynamic".
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   - You marked L['input_ids'].size()[0] as dynamic but your code specialized it to be a constant (20). If you're using mark_dynamic, either remove it or use maybe_mark_dynamic. If you're using Dim.DYNAMIC, replace it with either Dim.STATIC or Dim.AUTO.
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68] 
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68] Framework stack:
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "<string>", line 1, in <module>
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/multiprocessing/spawn.py", line 122, in spawn_main
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     exitcode = _main(fd, parent_sentinel)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/multiprocessing/spawn.py", line 135, in _main
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return self._bootstrap(parent_sentinel)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 314, in _bootstrap
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     self.run()
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/multiprocessing/process.py", line 108, in run
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     self._target(*self._args, **self._kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/patch/platform/patch_core.py", line 59, in run_engine_core
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     engine_core = EngineCoreProc(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 642, in __init__
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     super().__init__(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 113, in __init__
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     num_gpu_blocks, num_cpu_blocks, kv_cache_config = self._initialize_kv_caches(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/engine/core.py", line 244, in _initialize_kv_caches
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     available_gpu_memory = self.model_executor.determine_available_memory()
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/abstract.py", line 126, in determine_available_memory
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return self.collective_rpc("determine_available_memory")
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/executor/uniproc_executor.py", line 75, in collective_rpc
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     result = run_method(self.driver_worker, method, args, kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/serial_utils.py", line 461, in run_method
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/worker.py", line 347, in determine_available_memory
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     self.model_runner.profile_run()
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2734, in profile_run
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     super().profile_run()
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/v1/worker/gpu_model_runner.py", line 4576, in profile_run
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     hidden_states, last_hidden_states = self._dummy_run(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/utils/_contextlib.py", line 120, in decorate_context
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return func(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2666, in _dummy_run
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     hidden_states = self._generate_dummy_run_hidden_states(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/worker/model_runner_v1.py", line 2142, in _generate_dummy_run_hidden_states
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     hidden_states = self.model(input_ids=input_ids,
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm-ascend/vllm_ascend/compilation/acl_graph.py", line 113, in __call__
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return self.runnable(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1773, in _wrapped_call_impl
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return self._call_impl(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/nn/modules/module.py", line 1784, in _call_impl
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return forward_call(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/model_executor/models/deepseek_v2.py", line 1861, in forward
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     hidden_states = self.model(input_ids, positions, intermediate_tensors,
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/decorators.py", line 526, in __call__
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     output = TorchCompileWithNoGuardsWrapper.__call__(self, *args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/wrapper.py", line 218, in __call__
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return self._call_with_optional_nvtx_range(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/wrapper.py", line 109, in _call_with_optional_nvtx_range
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return callable_fn(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/eval_frame.py", line 736, in compile_wrapper
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return fn(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 1495, in __call__
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return self._torchdynamo_orig_callable(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 629, in __call__
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return _compile(
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 1111, in _compile
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     guarded_code = compile_inner(code, one_graph, hooks, transform)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_utils_internal.py", line 97, in wrapper_function
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return function(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 793, in compile_inner
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return _compile_inner(code, one_graph, hooks, transform)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 832, in _compile_inner
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     out_code = transform_code_object(code, transform)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/bytecode_transformation.py", line 1424, in transform_code_object
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     transformations(instructions, code_options)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 267, in _fn
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return fn(*args, **kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/convert_frame.py", line 753, in transform
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     tracer.run()
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 3497, in run
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     super().run()
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1363, in run
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     while self.step():
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1267, in step
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     self.dispatch_table[inst.opcode](self, inst)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 834, in wrapper
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return inner_fn(self, inst)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 2910, in CALL
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     self._call(inst)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 2904, in _call
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     self.call_function(fn, args, kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1193, in call_function
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     self.push(fn.call_function(self, args, kwargs))  # type: ignore[arg-type]
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/functions.py", line 1055, in call_function
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return super().call_function(tx, args, kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/functions.py", line 529, in call_function
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return super().call_function(tx, args, kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/variables/functions.py", line 293, in call_function
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return tx.inline_user_function_return(self, [*self.self_args(), *args], kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1210, in inline_user_function_return
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return InliningInstructionTranslator.inline_call(self, fn, args, kwargs)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 3698, in inline_call
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return tracer.inline_call_()
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/home/z30071871/ttg/sources/vllm/vllm/compilation/decorators.py", line 475, in patched_inline_call
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     return inline_call(self_)
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 3901, in inline_call_
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     self.run()
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1363, in run
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]     while self.step():
(EngineCore_DP0 pid=268415) ERROR 01-31 09:29:05 [patch_core.py:68]   File "/usr/local/lib/python3.11/site-packages/torch/_dynamo/symbolic_convert.py", line 1267, in step