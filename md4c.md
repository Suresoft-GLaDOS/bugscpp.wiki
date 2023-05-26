# #1
Link : https://github.com/mity/md4c/commit/e6e2ea4c5a5b972779d9222c4f66b5a693444ce2<br>Description: NULL Pointer Dereference<br>CVE Info: <strong>[CVE-2018-12102](https://nvd.nist.gov/vuln/detail/CVE-2018-12102)</strong><br><p><strong>At md4c/md4c.c</strong></p>

```patch
@@ -5641,8 +5641,7 @@ redo:
     }
     /* Check whether we are table continuation. */
+    if(pivot_line->type == MD_LINE_TABLE  &&  md_is_table_row(ctx, off, &off)  &&
+       n_parents == ctx->n_containers)
-    if(pivot_line->type == MD_LINE_TABLE  &&  md_is_table_row(ctx, off, &off))
     {
         line->type = MD_LINE_TABLE;
         goto done;

```
<strong>Tags</strong><br>
[`#Omission`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Omission)
[`#Multi-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Multi-line)
[`#Modified`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Modified)
[`#CVE`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#CVE)
<br>
# #2
Link : https://github.com/mity/md4c/commit/4ef024fbb7e739a5861619726b45c7f6d157b25e<br>Description: Out-of-bounds Read<br>CVE Info: <strong>[CVE-2018-11546](https://nvd.nist.gov/vuln/detail/CVE-2018-11546)</strong><br><p><strong>At md4c/md4c.c</strong></p>

```patch
@@ -3961,10 +3961,6 @@ md_process_inlines(MD_CTX* ctx, const MD_LINE* lines, int n_lines)
                                 md_mark_get_ptr(ctx, title_mark - ctx->marks), title_mark->prev));
                     /* link/image closer may span multiple lines. */
+                    if(mark->ch == ']') {
+                        while(mark->end > line->end)
+                            line++;
+                    }
                     break;
                 }

```
<strong>Tags</strong><br>
[`#Omission`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Omission)
[`#Multi-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Multi-line)
[`#Added`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Added)
[`#CVE`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#CVE)
<br>
# #3
Link : https://github.com/mity/md4c/commit/bf022cb6569457598fb37b266a4129d1aa01211b<br>Description: Out-of-bounds Write<br>CVE Info: <strong>[CVE-2018-11536](https://nvd.nist.gov/vuln/detail/CVE-2018-11536)</strong><br><p><strong>At md4c/md4c.c</strong></p>

```patch
@@ -3490,7 +3490,7 @@ static int
 md_split_simple_pairing_mark(MD_CTX* ctx, int mark_index, SZ n)
 {
     MD_MARK* mark = &ctx->marks[mark_index];
+    int new_mark_index = mark_index + (mark->end - mark->beg - n);
-    int new_mark_index = mark_index + (mark->end - mark->beg - 1);
     MD_MARK* dummy = &ctx->marks[new_mark_index];
     MD_ASSERT(mark->end - mark->beg > n);

```
<strong>Tags</strong><br>
[`#Logical-error`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Logical-error)
[`#Single-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Single-line)
[`#Modified`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Modified)
[`#CVE`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#CVE)
<br>
# #4
Link : https://github.com/mity/md4c/commit/da5821ae0ddb0e0cb853455dd018a7592a35151b<br>Description: Fix the loop end condition (md_link_label_cmp)<br><p><strong>At src/md4c.c</strong></p>

```patch
@@ -1589,6 +1589,8 @@ md_link_label_cmp(const CHAR* a_label, SZ a_size, const CHAR* b_label, SZ b_size
 {
     OFF a_off;
     OFF b_off;
-    int a_reached_end = FALSE;
-    int b_reached_end = FALSE;
     MD_UNICODE_FOLD_INFO a_fi = { { 0 }, 0 };
     MD_UNICODE_FOLD_INFO b_fi = { { 0 }, 0 };
     OFF a_fi_off = 0;
@@ -1597,17 +1599,18 @@ md_link_label_cmp(const CHAR* a_label, SZ a_size, const CHAR* b_label, SZ b_size
     a_off = md_skip_unicode_whitespace(a_label, 0, a_size);
     b_off = md_skip_unicode_whitespace(b_label, 0, b_size);
+    while(a_off < a_size || a_fi_off < a_fi.n_codepoints ||
+          b_off < b_size || b_fi_off < b_fi.n_codepoints)
-    while(!a_reached_end || !b_reached_end)
     {
         /* If needed, load fold info for next char. */
         if(a_fi_off >= a_fi.n_codepoints) {
             a_fi_off = 0;
             a_off = md_link_label_cmp_load_fold_info(a_label, a_off, a_size, &a_fi);
-            a_reached_end = (a_off >= a_size);
         }
         if(b_fi_off >= b_fi.n_codepoints) {
             b_fi_off = 0;
             b_off = md_link_label_cmp_load_fold_info(b_label, b_off, b_size, &b_fi);
-            b_reached_end = (b_off >= b_size);
         }
         cmp = b_fi.codepoints[b_fi_off] - a_fi.codepoints[a_fi_off];

```
<strong>Tags</strong><br>
[`#Logical-error`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Logical-error)
[`#Invalid-condition`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Invalid-condition)
[`#Multi-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Multi-line)
[`#Modified`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Modified)
<br>
# #5
Link : https://github.com/mity/md4c/commit/002f76c9750cc13315d4b23e3228cb09e548320a<br>Description: Skip [...] used as a reference link/image label (md_resolve_links)<br><p><strong>At src/md4c.c</strong></p>

```patch
@@ -3527,7 +3527,6 @@ md_resolve_links(MD_CTX* ctx, const MD_LINE* lines, int n_lines)
                 /* Do not analyze the label as a standalone link in the next
                  * iteration. */
+                next_index = ctx->marks[next_index].prev;
             }
         } else {
             if(closer->end < ctx->size  &&  CH(closer->end) == _T('(')) {

```
<strong>Tags</strong><br>
[`#Omission`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Omission)
[`#Single-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Single-line)
[`#Added`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Added)
<br>
# #6
Link : https://github.com/mity/md4c/commit/c595c2ed0076616856634332c35a7a3c851b287c<br>Description: Fix off by 1 error (md_process_verbatim_block_contents)<br><p><strong>At src/md4c.c</strong></p>

```patch
@@ -4579,7 +4579,7 @@ md_process_verbatim_block_contents(MD_CTX* ctx, MD_TEXTTYPE text_type, const MD_
         MD_ASSERT(indent >= 0);
         /* Output code indentation. */
+        while(indent > (int) indent_chunk_size) {
-        while(indent > (int) SIZEOF_ARRAY(indent_chunk_str)) {
             MD_TEXT(text_type, indent_chunk_str, indent_chunk_size);
             indent -= indent_chunk_size;
         }

```
<strong>Tags</strong><br>
[`#Invalid-condition`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Invalid-condition)
[`#Single-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Single-line)
[`#Modified`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Modified)
<br>
# #7
Link : https://github.com/mity/md4c/commit/5d7c35973e5d06b46ca21b5b6e292c56dba7ca23<br>Description: Detect correctly opener chain when resolving the range (md_analyze_emph)<br><p><strong>At md4c/md4c.c</strong></p>

```patch
@@ -3725,7 +3725,7 @@ md_analyze_emph(MD_CTX* ctx, int mark_index)
         if(opener != NULL) {
             SZ opener_size = opener->end - opener->beg;
             SZ closer_size = mark->end - mark->beg;
+            MD_MARKCHAIN* opener_chain = md_mark_chain(ctx, opener_index);
-            MD_MARKCHAIN* opener_chain = md_mark_chain(ctx, mark_index);
             if(opener_size > closer_size) {
                 opener_index = md_split_emph_mark(ctx, opener_index, closer_size);

```
<strong>Tags</strong><br>
[`#Logical-error`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Logical-error)
[`#Single-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Single-line)
[`#Modified`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Modified)
<br>
# #8
Link : https://github.com/mity/md4c/commit/0354e1ab5a453e9913dcd5f87c2cfe9a2510dfda<br>Description: Ordered list mark requires at least one digit (md_is_container_mark)<br><p><strong>At md4c/md4c.c</strong></p>

```patch
@@ -5486,7 +5486,7 @@ md_is_container_mark(MD_CTX* ctx, unsigned indent, OFF beg, OFF* p_end, MD_CONTA
         p_container->start = p_container->start * 10 + CH(off) - _T('0');
         off++;
     }
+    if(off > beg  &&  off+1 < ctx->size  &&
-    if(off+1 < ctx->size  &&
        (CH(off) == _T('.') || CH(off) == _T(')'))  &&
        (ISBLANK(off+1) || ISNEWLINE(off+1)))
     {

```
<strong>Tags</strong><br>
[`#Invalid-condition`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Invalid-condition)
[`#Single-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Single-line)
[`#Modified`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Modified)
<br>
# #9
Link : https://github.com/mity/md4c/commit/ce8b5d9440f3c4087fab63fe80b5f5a316bdbb0c<br>Description: Blockquote with blank line can interrupt a paragraph (md_analyze_line)<br><p><strong>At md4c/md4c.c</strong></p>

```patch
@@ -5700,7 +5700,7 @@ md_analyze_line(MD_CTX* ctx, OFF beg, OFF* p_end,
            md_is_container_mark(ctx, line->indent, off, &off, &container))
         {
             if(pivot_line->type == MD_LINE_TEXT  &&  n_parents == ctx->n_containers  &&
+                        (off >= ctx->size || ISNEWLINE(off))  &&  container.ch != _T('>'))
-                        (off >= ctx->size || ISNEWLINE(off)))
             {
                 /* Noop. List mark followed by a blank line cannot interrupt a paragraph. */
             } else if(pivot_line->type == MD_LINE_TEXT  &&  n_parents == ctx->n_containers  &&

```
<strong>Tags</strong><br>
[`#Invalid-condition`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Invalid-condition)
[`#Single-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Single-line)
[`#Modified`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Modified)
<br>
# #10
Link : https://github.com/mity/md4c/commit/952791318f60437ac4724b43021113e049b171f7<br>Description: Reset ctx->current_block properly when undoing complete block from ctx->block_bytesp[]<br><p><strong>At md4c/md4c.c</strong></p>

```patch
@@ -4739,7 +4739,6 @@ md_consume_link_reference_definitions(MD_CTX* ctx)
             /* Remove complete block. */
             ctx->n_block_bytes -= n * sizeof(MD_LINE);
             ctx->n_block_bytes -= sizeof(MD_BLOCK);
+            ctx->current_block = NULL;
         } else {
             /* Remove just some initial lines from the block. */
             memmove(lines, lines + n, (n_lines - n) * sizeof(MD_LINE));

```
<strong>Tags</strong><br>
[`#Omission`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Omission)
[`#Single-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Single-line)
[`#Added`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Added)
<br>
