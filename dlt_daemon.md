# #1
Link : https://github.com/COVESA/dlt-daemon/commit/ff4f44c159df6f44b48bd38c9d2f104eb360be11<br>Description: Fix buffer overflow in dlt_filter_load<br>More Information of CVE: [CVE-2020-29394](https://nvd.nist.gov/vuln/detail/CVE-2020-29394)<br><p><strong>At src/shared/dlt_common.c</strong></p>

```patch
@@ -404,7 +404,7 @@ DltReturnValue dlt_filter_load(DltFilter *filter, const char *filename, int verb
     while (!feof(handle)) {
         str1[0] = 0;
+        if (fscanf(handle, "%254s", str1) != 1)
-        if (fscanf(handle, "%s", str1) != 1)
             break;
         if (str1[0] == 0)

```
