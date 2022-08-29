# #1
Link : https://github.com/HansolChoe/Defects4cpp-test-repo/commit/f9e08c8ff4b355d75c036eebcc0664daeef1bb7d<br>Description: Test case 3<br><p><strong>At example.c</strong></p>

```patch
@@ -1,7 +1,7 @@
 int func1(int x) {
     int y = 100;
     y = x;
+    if (x > 100) {
-    if (x >= 100) {
         return -y;
     }
     return y;

```
### Tags
<br>
