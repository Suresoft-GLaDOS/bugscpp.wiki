# #1
Link : https://github.com/berry-lang/berry/commit/01595d59e67d87483f758c5b92e9fb541d7524a3<br>Description: Fix flip<br><p><strong>At src/be_vm.c</strong></p>

```patch
@@ -743,7 +743,7 @@ newframe: /* a new call frame */
         opcase(FLIP): {
             bvalue *dst = RA(), *a = RKB();
             if (var_isint(a)) {
+                var_setint(dst, ~a->v.i);
-                var_setint(dst, -a->v.i);
             } else if (var_isinstance(a)) {
                 ins_unop(vm, "~", *RKB());
                 reg = vm->reg;

```
<strong>Tags</strong><br>
[`#Single-line`](https://github.com/Suresoft-GLaDOS/bugscpp/wiki/tags_bugscpp#Single-line)
[`#Modified`](https://github.com/Suresoft-GLaDOS/bugscpp/wiki/tags_bugscpp#Modified)
<br>
