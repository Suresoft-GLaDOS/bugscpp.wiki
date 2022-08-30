# #1
Link : https://github.com/coreutils/coreutils/commit/4954f79ad2e38e4198af301bf52c3562af39d482<br>Description: Memory corruption during chunk extraction<br><p><strong>At src/split.c</strong></p>

```patch
@@ -982,7 +982,7 @@ bytes_chunk_extract (uintmax_t k, uintmax_t n, char *buf, size_t bufsize,
   start = (k - 1) * (file_size / n);
   end = (k == n) ? file_size : k * (file_size / n);
+  if (start < initial_read)
-  if (initial_read != SIZE_MAX || start < initial_read)
     {
       memmove (buf, buf + start, initial_read - start);
       initial_read -= start;

```
<strong>Tags</strong><br>
[`#Invalid-condition`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Invalid-condition)
[`#Memory-error`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Memory-error)
[`#Address-sanitizer`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Address-sanitizer)
[`#Single-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Single-line)
[`#Modified`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Modified)
<br>
# #2
Link : https://github.com/coreutils/coreutils/commit/d91aeef0527bf8ec0f83c3c3b69f3979c0b4c4a0<br>Description: Read from invalid memory with tabs in separator<br><p><strong>At src/pr.c</strong></p>

```patch
@@ -1233,7 +1233,7 @@ init_parameters (int number_of_files)
         }
       /* It's rather pointless to define a TAB separator with column
          alignment */
+      else if (!join_lines && col_sep_length == 1 && *col_sep_string == '\t')
-      else if (!join_lines && *col_sep_string == '\t')
         col_sep_string = column_separator;
       truncate_lines = true;

```
<strong>Tags</strong><br>
[`#Invalid-condition`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Invalid-condition)
[`#Memory-error`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Memory-error)
[`#Address-sanitizer`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Address-sanitizer)
[`#Single-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Single-line)
[`#Modified`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Modified)
<br>
