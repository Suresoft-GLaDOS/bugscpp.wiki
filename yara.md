# #1
Link : https://github.com/VirusTotal/yara/commit/cb787cc0c7edd91d245175af439a9190da97228b<br>Description: Defining variables with the same name as private rules leads to undesired behaviour<br><p><strong>At libyara/parser.c</strong></p>

```patch
@@ -730,7 +730,7 @@ int yr_parser_reduce_rule_declaration_phase_1(
       yr_hash_table_lookup(
         compiler->objects_table,
         identifier,
+        NULL) != NULL)
-        compiler->current_namespace->name) != NULL)
   {
     // A rule or variable with the same identifier already exists, return the
     // appropriate error.

```
<strong>Tags</strong><br>
[`#Invalid-condition`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Invalid-condition)
[`#Single-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Single-line)
[`#Modified`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Modified)
<br>
# #2
Link : https://github.com/VirusTotal/yara/commit/5fcbd4a02c139559ff724ab184ac4d337a0f2380<br>Description: Whitespace bug in combination with 'wide' & 'nocase' keyword<br><p><strong>At libyara/scan.c</strong></p>

```patch
@@ -196,9 +196,7 @@ static int _yr_scan_wicompare(
   if (data_size < string_length * 2)
     return 0;
+  while (i < string_length &&
+         yr_lowercase[*s1] == yr_lowercase[*s2] &&
+         *(s1 + 1) == 0x00)
-  while (i < string_length && yr_lowercase[*s1] == yr_lowercase[*s2])
   {
     s1+=2;
     s2++;

```
<strong>Tags</strong><br>
[`#Invalid-condition`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Invalid-condition)
[`#Single-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Single-line)
[`#Modified`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Modified)
<br>
# #3
Link : https://github.com/VirusTotal/yara/commit/46a54d2e404622be79db922f8e80176e356ab13d<br>Description: Hex pattern issue<br><p><strong>At libyara/atoms.c</strong></p>

```patch
@@ -1072,7 +1072,6 @@ static int _yr_atoms_extract_from_re(
                 best_atom_re_nodes[i] = recent_re_nodes[i + shift];
               }
+              best_atom.length = atom.length;
               best_quality = quality;
             }

```
<strong>Tags</strong><br>
[`#Omission`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Omission)
[`#Single-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Single-line)
[`#Added`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Added)
<br>
# #4
Link : https://github.com/VirusTotal/yara/commit/6f3e22d2249fbf4a0a3d842a32564c5ab1325b79<br>Description: Bug in regexp character classes when used with nocase modifier.<br><p><strong>At libyara/include/yara/globals.h</strong></p>

```patch
@@ -30,14 +30,13 @@ SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
 #ifndef YR_GLOBALS_H
 #define YR_GLOBALS_H
+#include <inttypes.h>
 #include <yara/threading.h>
 // Pre-computed tables for quickly converting a character to lowercase or to
 // its alternative case (uppercase if it is a lowercase and vice versa). This
 // tables are initialized by yr_initialize.
+extern uint8_t yr_lowercase[256];
+extern uint8_t yr_altercase[256];
-extern char yr_lowercase[256];
-extern char yr_altercase[256];
 extern YR_THREAD_STORAGE_KEY yr_tidx_key;
 extern YR_THREAD_STORAGE_KEY yr_recovery_state_key;

```
<p><strong>At libyara/libyara.c</strong></p>

```patch
@@ -72,8 +72,8 @@ static struct yr_config_var
 // Global variables. See globals.h for their descriptions.
+uint8_t yr_lowercase[256];
+uint8_t yr_altercase[256];
-char yr_lowercase[256];
-char yr_altercase[256];
 #if defined(HAVE_LIBCRYPTO) && OPENSSL_VERSION_NUMBER < 0x10100000L

```
<strong>Tags</strong><br>
[`#Etc`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Etc)
[`#Multi-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Multi-line)
[`#Modified`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Modified)
<br>
# #5
Link : https://github.com/VirusTotal/yara/commit/bb42569d900985cf37efd1aa275dcea14491edc6<br>Description: Assertion failed with invalid syntax<br><p><strong>At libyara/parser.c</strong></p>

```patch
@@ -853,6 +853,10 @@ int yr_parser_reduce_rule_declaration_phase_1(
   YR_FIXUP *fixup;
   YR_COMPILER* compiler = yyget_extra(yyscanner);
-  // We are starting to parse a rule, set current_rule_idx accordingly.
-  compiler->current_rule_idx = compiler->next_rule_idx;
-  compiler->next_rule_idx++;
-
   YR_NAMESPACE* ns = (YR_NAMESPACE*) yr_arena_get_ptr(
       compiler->arena,
       YR_NAMESPACES_TABLE,
@@ -903,10 +907,6 @@ int yr_parser_reduce_rule_declaration_phase_1(
   YR_ARENA_REF jmp_offset_ref;
+  // We are starting to parse a new rule, set current_rule_idx accordingly.
+  compiler->current_rule_idx = compiler->next_rule_idx;
+  compiler->next_rule_idx++;
+
   // The OP_INIT_RULE instruction behaves like a jump. When the rule is disabled
   // it skips over the rule's code and go straight to the next rule's code. The
   // jmp_offset_ref variable points to the jump's offset. The offset is set to 0

```
<p><strong>At tests/test-rules.c</strong></p>

```patch
@@ -2801,8 +2801,24 @@ void test_performance_warnings()
 }
-static struct sigaction dpp_gcov_sigaction;
-static struct sigaction dpp_orig_sigaction;
-void dpp_sighandler(int signum) {
-#ifdef DPP_ENABLE_GCOV
-  __gcov_flush();
-#endif
-  sigaction(SIGABRT, &dpp_orig_sigaction, NULL);
-  raise(SIGABRT);
-}
-
 int main(int argc, char** argv)
 {
-  {
-    dpp_gcov_sigaction.sa_handler = dpp_sighandler;
-    sigemptyset(&dpp_gcov_sigaction.sa_mask);
-    dpp_gcov_sigaction.sa_flags = 0;
-    sigaction(SIGABRT, &dpp_gcov_sigaction, &dpp_orig_sigaction);
-  }
   char *top_srcdir = getenv("TOP_SRCDIR");
   if (top_srcdir)
     chdir(top_srcdir);

```
<strong>Tags</strong><br>
[`#Logical-error`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Logical-error)
[`#Multi-line`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Multi-line)
[`#Modified`](https://github.com/Suresoft-GLaDOS/defects4cpp/wiki/tags_defects4cpp#Modified)
<br>
