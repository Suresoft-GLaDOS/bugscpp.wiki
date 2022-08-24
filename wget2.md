# #1
Link : https://gitlab.com/gnuwget/wget2/commit/9a9bb472501202d1d34523e4a60b4468c78fbe9a
<p><strong>At src/wget.c</strong></p>

```patch
@@ -2042,8 +2042,9 @@ static void process_response(wget_http_response *resp)
 			&& (!config.level || job->level < config.level + config.page_requisites) ? 1 : 0;
 		if (process_decision) {
 			wget_vector *recurse_iris = NULL;
-			int n_recurse_iris = 0;
 			const void *data = NULL;
+			int64_t size;
-			uint64_t size;
 			const char *filename;
 			if (config.spider || (config.recursive && config.output_document))
@@ -2056,7 +2057,7 @@ static void process_response(wget_http_response *resp)
 			else
 				size = resp->content_length;
+			if ((resp->code == 200 || resp->code == 206) && resp->body && (int64_t) resp->body->length == size)
-			if ((resp->code == 200 || resp->code == 206) && resp->body && resp->body->length == size)
 				data = resp->body->data;
 			if (recurse_decision)
@@ -2065,9 +2066,9 @@ static void process_response(wget_http_response *resp)
 			process_decision = plugin_db_forward_downloaded_file(job->iri, size > 0 ? size : 0, filename, data, recurse_iris);
 			if (recurse_decision) {
+				for (int i = 0; i < wget_vector_size(recurse_iris); i++) {
-				n_recurse_iris = wget_vector_size(recurse_iris);
-				for (int i = 0; i < n_recurse_iris; i++) {
 					wget_iri *iri = (wget_iri *) wget_vector_get(recurse_iris, i);
+
 					queue_url_from_remote(job, "utf-8", iri->uri, 0);
 					wget_iri_free_content(iri);
 				}
@@ -3304,7 +3305,7 @@ static int WGET_GCC_NONNULL((1)) prepare_file(wget_http_response *resp, const ch
 	// Load partial content
 	if (partial_content) {
 		long long size = get_file_size(unique[0] ? unique : fname);
+		if (size >= 0) {
-		if (size > 0) {
 			fd = open_unique(fname, O_RDONLY | O_BINARY, 0, multiple, unique, sizeof(unique));
 			if (fd >= 0) {
 				size_t rc;
@@ -3723,7 +3724,7 @@ static wget_http_request *http_create_request(const wget_iri *iri, JOB *job)
 		if (config.continue_download) {
 			long long file_size = get_file_size(local_filename);
+			if (file_size >= 0)
-			if (file_size > 0)
 				wget_http_add_header_printf(req, "Range", "bytes=%lld-", file_size);
 		}

```
# #2
Link : https://gitlab.com/gnuwget/wget2/commit/ea2a463451b72b65fa1743d21bd2cac858edbc73
<p><strong>At src/wget.c</strong></p>

```patch
@@ -3304,8 +3304,7 @@ static int WGET_GCC_NONNULL((1)) prepare_file(wget_http_response *resp, const ch
 		if (oflag == O_TRUNC)
 			flag = O_TRUNC;
 	} else if (!config.clobber || (config.recursive && config.directories)) {
+		// debug_printf("oflag=%02x recursive %d directories %d page_requsites %d clobber %d\n",oflag,config.recursive,config.directories,config.page_requisites,config.clobber);
+		if (oflag == O_TRUNC && (!(config.recursive && config.directories) || !config.clobber)) {
-		if (oflag == O_TRUNC && (!(config.recursive && config.directories) || (config.page_requisites && !config.clobber))) {
 			flag = O_EXCL;
 		}
 	} else if (flag != O_APPEND) {
@@ -3372,7 +3371,6 @@ static int WGET_GCC_NONNULL((1)) prepare_file(wget_http_response *resp, const ch
 	fd = open_unique(fname, O_WRONLY | flag | O_CREAT | O_NONBLOCK | O_BINARY, S_IRUSR | S_IWUSR | S_IRGRP | S_IROTH,
 		multiple, unique, sizeof(unique));
 	// debug_printf("1 fd=%d flag=%02x (%02x %02x %02x) errno=%d %s\n",fd,flag,O_EXCL,O_TRUNC,O_APPEND,errno,fname);
+
 	// Store the "actual" file name (with any extensions that were added present)
 	wget_asprintf(actual_file_name, "%s", unique[0] ? unique : fname);
@@ -3390,13 +3388,13 @@ static int WGET_GCC_NONNULL((1)) prepare_file(wget_http_response *resp, const ch
 		// TODO SAVE UNIQUE-NESS
 	} else {
 		if (fd == -1) {
+			if (errno == EEXIST && is_file(fname)) {
-			if (errno == EEXIST) {
 				error_printf(_("File '%s' already there; not retrieving.\n"), fname);
 				if (config.page_requisites && !config.clobber) {
 					parse_localfile(job, job->local_filename, config.remote_encoding, resp->content_type, job->iri);
 				}
+			} else if (errno == EISDIR || is_directory(fname))
-			} else if (errno == EISDIR)
 				info_printf(_("Directory / file name clash - not saving '%s'\n"), fname);
 			else {
 				error_printf(_("Failed to open '%s' (errno=%d): %s\n"), fname, errno, strerror(errno));

```
# #3
Link : https://gitlab.com/gnuwget/wget2/commit/5645e709a27f98aef4527480e713d991bac95cc0
<p><strong>At libwget/decompressor.c</strong></p>

```patch
@@ -530,7 +530,7 @@ wget_decompressor *wget_decompress_open(
 			dc->exit = bzip2_exit;
 		}
 #endif
+	} else if (encoding == wget_content_encoding_lzma || encoding == wget_content_encoding_xz) {
-	} else if (encoding == wget_content_encoding_lzma) {
 #ifdef WITH_LZMA
 		if ((rc = lzma_init(&dc->lzma_strm)) == 0) {
 			dc->decompress = lzma_decompress;
@@ -562,8 +562,7 @@ wget_decompressor *wget_decompress_open(
 	if (!dc->decompress) {
 		// identity
+		if (encoding != wget_content_encoding_identity)
+			debug_printf("Falling back to Content-Encoding 'identity'\n");
-		debug_printf("Falling back to Content-Encoding 'identity'\n");
 		dc->decompress = identity;
 	}

```
