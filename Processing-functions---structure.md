1. head: first parameter = `x` (GPR object)
2. private function applied to the data: `.fun(x@data)`
3. update the slots if necessary
4. update processing history: `proc(x) <- getArgs()`
5. `return(...)`