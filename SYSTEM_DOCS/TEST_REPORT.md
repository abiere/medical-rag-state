# Test Report — Medical RAG

**Datum:** 23-12-2026 00:01:05  
**Duur:** 64.6s  
**Uitslag:** ❌ MISLUKT  
**Score:** 33/39 geslaagd
  (0 overgeslagen, 4 mislukt, 2 fouten)

---

## InfrastructureTests

| Status | Test | Beschrijving | Tijd |
|---|---|---|---|
| ✅ PASS | `test_disk_space` | Vrije schijfruimte is groter dan 10 GB | 16 ms |
| ✅ PASS | `test_docling_import` | Docling kan worden geïmporteerd (PDF-extractie backend) | 3 ms |
| ✅ PASS | `test_ebooklib_import` | ebooklib kan worden geïmporteerd (EPUB-parser) | 6 ms |
| ✅ PASS | `test_ollama_running` | Ollama draait op localhost:11434 en geeft HTTP 200 terug op /api/tags | 26 ms |
| ✅ PASS | `test_qdrant_client_import` | qdrant_client kan worden geïmporteerd (vector store client) | 3101 ms |
| ✅ PASS | `test_qdrant_running` | Qdrant draait op localhost:6333 en geeft HTTP 200 terug op /healthz | 3 ms |
| ✅ PASS | `test_ram_available` | Beschikbaar werkgeheugen is groter dan 4 GB | 0 ms |
| ✅ PASS | `test_sentence_transformers_import` | sentence_transformers kan worden geïmporteerd (embedding model) | 17664 ms |

## PipelineTests

| Status | Test | Beschrijving | Tijd |
|---|---|---|---|
| ✅ PASS | `test_embedding_generation` | BAAI/bge-large-en-v1.5 genereert vectoren van precies 1024 dimensies | 18588 ms |
| ✅ PASS | `test_epub_parsing` | EPUB-bestand kan worden geparsed; hoofdstuktekst is terug te vinden | 125 ms |
| ✅ PASS | `test_pdf_text_extraction` | PDF-tekst kan worden geëxtraheerd; page_number veld is aanwezig in resultaat | 6954 ms |
| ✅ PASS | `test_qdrant_insert_retrieve` | Vector kan worden ingevoegd in Qdrant en teruggehaald via payload-filter | 202 ms |

## QualityTests

| Status | Test | Beschrijving | Tijd |
|---|---|---|---|
| ✅ PASS | `test_corrupt_pdf_detection` | Beschadigde PDF wordt afgehandeld zonder crash (graceful error handling) | 38 ms |
| ✅ PASS | `test_figure_detection` | Docling detecteert een ingebedde afbeelding in een PDF | 2699 ms |
| ✅ PASS | `test_page_count_extraction` | Paginatelling van een 3-pagina PDF klopt met de verwachte waarde van 3 | 103 ms |

## IntegrationTests

| Status | Test | Beschrijving | Tijd |
|---|---|---|---|
| ❌ FAIL | `test_anthropic_api_key_set` | ANTHROPIC_API_KEY is set in the environment | 0 ms |
| ✅ PASS | `test_book_metadata_vision_imports` | book_metadata_vision importeert correct en ISBN validatie werkt | 4 ms |
| ✅ PASS | `test_books_dir_exists` | De books/ map bestaat en is beschrijfbaar | 0 ms |
| ✅ PASS | `test_data_json_files_valid` | Metadata JSON-bestanden bestaan en zijn geldig leesbaar | 1 ms |
| ✅ PASS | `test_docker_compose_present` | docker-compose.yml is aanwezig en bevat qdrant en ollama services | 0 ms |
| ✅ PASS | `test_images_prio_dropdown_unicode` | Prioriteit dropdown gebruikt class-check, niet fragiele textContent/unicode vergelijking | 353 ms |
| ✅ PASS | `test_ingest_transcript_executable` | scripts/ingest_transcript.py bestaat en is uitvoerbaar | 0 ms |
| ✅ PASS | `test_js_no_literal_newlines_images` | Geen literale newlines in JS string literals op /images | 60 ms |
| ✅ PASS | `test_js_no_literal_newlines_library` | Geen literale newlines in JS string literals op /library — veroorzaken SyntaxError | 113 ms |
| ✅ PASS | `test_js_no_literal_newlines_videos` | Geen literale newlines in JS string literals op /videos | 2992 ms |
| 💥 ERROR | `test_logs_transcription_queue_endpoint` | /logs/transcription_queue returns JSON with non-empty lines list | 5008 ms |
| ✅ PASS | `test_no_quotes_in_event_handler_attrs` | Verify no JS event handlers in rendered HTML contain empty string
        literals ('') that cause SyntaxError. Strips <script> blocks first so
        JS source code with template literals is not scanned as HTML attributes.
        Catches the category of bug that broke /library (oninput with '' in
        f-string attribute). | 6339 ms |
| ✅ PASS | `test_ollama_model_loaded` | llama3.1:8b model is geladen in Ollama | 122 ms |
| ✅ PASS | `test_qdrant_collections_endpoint` | Qdrant /collections geeft geldige JSON terug met 'result.collections' veld | 47 ms |
| ✅ PASS | `test_queue_file_valid` | Queue file exists and is valid JSON list | 1 ms |
| ✅ PASS | `test_scripts_present` | Alle vereiste scripts zijn aanwezig in scripts/ | 2 ms |
| 💥 ERROR | `test_status_endpoint_valid` | Status endpoint returns a valid status value for a QAT video | 7 ms |
| ❌ FAIL | `test_status_snapshot_endpoint` | /status/snapshot returns valid JSON with services.qdrant field | 2 ms |
| ✅ PASS | `test_sync_status_timer_active` | sync-status.timer is active (GitHub live sync every 5 min) | 34 ms |
| ✅ PASS | `test_transcription_log_exists` | Transcription queue log bestaat en is niet leeg | 0 ms |
| ✅ PASS | `test_transcription_queue_service` | transcription-queue.service is enabled (active or inactive — empty queue is ok) | 19 ms |
| ✅ PASS | `test_web_app_present` | web/app.py bestaat en bevat FastAPI app definitie | 2 ms |
| ❌ FAIL | `test_web_dashboard_health` | FastAPI /health endpoint reageert met HTTP 200 en status 'ok' | 2 ms |
| ❌ FAIL | `test_web_dashboard_root` | FastAPI dashboard geeft HTML terug met 'Medical RAG', 'Qdrant' en 'Ollama' | 3 ms |

---

## Mislukte tests — details

### `IntegrationTests.test_anthropic_api_key_set`

```
Traceback (most recent call last):
  File "/root/medical-rag/scripts/run_tests.py", line 862, in test_anthropic_api_key_set
    self.assertTrue(len(key) > 0,
AssertionError: False is not true : ANTHROPIC_API_KEY is niet ingesteld in de omgeving
```

### `IntegrationTests.test_logs_transcription_queue_endpoint`

```
Traceback (most recent call last):
  File "/root/medical-rag/scripts/run_tests.py", line 843, in test_logs_transcription_queue_endpoint
    resp = conn.getresponse()
           ^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/http/client.py", line 1469, in getresponse
    response.begin()
  File "/usr/lib/python3.12/http/client.py", line 341, in begin
    version, status, reason = self._read_status()
                              ^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/http/client.py", line 302, in _read_status
    line = str(self.fp.readline(_MAXLINE + 1), "iso-8859-1")
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/socket.py", line 707, in readinto
    return self._sock.recv_into(b)
           ^^^^^^^^^^^^^^^^^^^^^^^
TimeoutError: timed out
```

### `IntegrationTests.test_status_endpoint_valid`

```
Traceback (most recent call last):
  File "/usr/lib/python3.12/urllib/request.py", line 1357, in do_open
    h.request(req.get_method(), req.selector, req.data, headers,
  File "/usr/lib/python3.12/http/client.py", line 1377, in request
    self._send_request(method, url, body, headers, encode_chunked)
  File "/usr/lib/python3.12/http/client.py", line 1423, in _send_request
    self.endheaders(body, encode_chunked=encode_chunked)
  File "/usr/lib/python3.12/http/client.py", line 1372, in endheaders
    self._send_output(message_body, encode_chunked=encode_chunked)
  File "/usr/lib/python3.12/http/client.py", line 1132, in _send_output
    self.send(msg)
  File "/usr/lib/python3.12/http/client.py", line 1076, in send
    self.connect()
  File "/usr/lib/python3.12/http/client.py", line 1042, in connect
    self.sock = self._create_connection(
                ^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/socket.py", line 852, in create_connection
    raise exceptions[0]
  File "/usr/lib/python3.12/socket.py", line 837, in create_connection
    sock.connect(sa)
ConnectionRefusedError: [Errno 111] Connection refused

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/root/medical-rag/scripts/run_tests.py", line 805, in test_status_endpoint_valid
    resp = _ur.urlopen(url, timeout=5)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/urllib/request.py", line 215, in urlopen
    return opener.open(url, data, timeout)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/urllib/request.py", line 515, in open
    response = self._open(req, data)
               ^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/urllib/request.py", line 532, in _open
    result = self._call_chain(self.handle_open, protocol, protocol +
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/urllib/request.py", line 492, in _call_chain
    result = func(*args)
             ^^^^^^^^^^^
  File "/usr/lib/python3.12/urllib/request.py", line 1386, in http_open
    return self.do_open(http.client.HTTPConnection, req)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/urllib/request.py", line 1360, in do_open
    raise URLError(err)
urllib.error.URLError: <urlopen error [Errno 111] Connection refused>
```

### `IntegrationTests.test_status_snapshot_endpoint`

```
Traceback (most recent call last):
  File "/root/medical-rag/scripts/run_tests.py", line 828, in test_status_snapshot_endpoint
    conn.request("GET", "/status/snapshot")
  File "/usr/lib/python3.12/http/client.py", line 1377, in request
    self._send_request(method, url, body, headers, encode_chunked)
  File "/usr/lib/python3.12/http/client.py", line 1423, in _send_request
    self.endheaders(body, encode_chunked=encode_chunked)
  File "/usr/lib/python3.12/http/client.py", line 1372, in endheaders
    self._send_output(message_body, encode_chunked=encode_chunked)
  File "/usr/lib/python3.12/http/client.py", line 1132, in _send_output
    self.send(msg)
  File "/usr/lib/python3.12/http/client.py", line 1076, in send
    self.connect()
  File "/usr/lib/python3.12/http/client.py", line 1042, in connect
    self.sock = self._create_connection(
                ^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/socket.py", line 852, in create_connection
    raise exceptions[0]
  File "/usr/lib/python3.12/socket.py", line 837, in create_connection
    sock.connect(sa)
ConnectionRefusedError: [Errno 111] Connection refused

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/root/medical-rag/scripts/run_tests.py", line 832, in test_status_snapshot_endpoint
    self.fail("Verbinding geweigerd op poort 8000 — is medical-rag-web.service actief?")
AssertionError: Verbinding geweigerd op poort 8000 — is medical-rag-web.service actief?
```

### `IntegrationTests.test_web_dashboard_health`

```
Traceback (most recent call last):
  File "/root/medical-rag/scripts/run_tests.py", line 675, in test_web_dashboard_health
    conn.request("GET", "/health")
  File "/usr/lib/python3.12/http/client.py", line 1377, in request
    self._send_request(method, url, body, headers, encode_chunked)
  File "/usr/lib/python3.12/http/client.py", line 1423, in _send_request
    self.endheaders(body, encode_chunked=encode_chunked)
  File "/usr/lib/python3.12/http/client.py", line 1372, in endheaders
    self._send_output(message_body, encode_chunked=encode_chunked)
  File "/usr/lib/python3.12/http/client.py", line 1132, in _send_output
    self.send(msg)
  File "/usr/lib/python3.12/http/client.py", line 1076, in send
    self.connect()
  File "/usr/lib/python3.12/http/client.py", line 1042, in connect
    self.sock = self._create_connection(
                ^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/socket.py", line 852, in create_connection
    raise exceptions[0]
  File "/usr/lib/python3.12/socket.py", line 837, in create_connection
    sock.connect(sa)
ConnectionRefusedError: [Errno 111] Connection refused

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/root/medical-rag/scripts/run_tests.py", line 679, in test_web_dashboard_health
    self.fail("Verbinding geweigerd op poort 8000 — is medical-rag-web.service actief?")
AssertionError: Verbinding geweigerd op poort 8000 — is medical-rag-web.service actief?
```

### `IntegrationTests.test_web_dashboard_root`

```
Traceback (most recent call last):
  File "/root/medical-rag/scripts/run_tests.py", line 689, in test_web_dashboard_root
    conn.request("GET", "/")
  File "/usr/lib/python3.12/http/client.py", line 1377, in request
    self._send_request(method, url, body, headers, encode_chunked)
  File "/usr/lib/python3.12/http/client.py", line 1423, in _send_request
    self.endheaders(body, encode_chunked=encode_chunked)
  File "/usr/lib/python3.12/http/client.py", line 1372, in endheaders
    self._send_output(message_body, encode_chunked=encode_chunked)
  File "/usr/lib/python3.12/http/client.py", line 1132, in _send_output
    self.send(msg)
  File "/usr/lib/python3.12/http/client.py", line 1076, in send
    self.connect()
  File "/usr/lib/python3.12/http/client.py", line 1042, in connect
    self.sock = self._create_connection(
                ^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/socket.py", line 852, in create_connection
    raise exceptions[0]
  File "/usr/lib/python3.12/socket.py", line 837, in create_connection
    sock.connect(sa)
ConnectionRefusedError: [Errno 111] Connection refused

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/root/medical-rag/scripts/run_tests.py", line 693, in test_web_dashboard_root
    self.fail("Verbinding geweigerd op poort 8000 — is medical-rag-web.service actief?")
AssertionError: Verbinding geweigerd op poort 8000 — is medical-rag-web.service actief?
```

---

## Aanbevelingen

- **Onderzoek `test_anthropic_api_key_set`:** zie details hierboven
- **Onderzoek `test_logs_transcription_queue_endpoint`:** zie details hierboven
- **Onderzoek `test_status_endpoint_valid`:** zie details hierboven
- **Onderzoek `test_status_snapshot_endpoint`:** zie details hierboven
- **Onderzoek `test_web_dashboard_health`:** zie details hierboven
- **Onderzoek `test_web_dashboard_root`:** zie details hierboven

---

*Gegenereerd door `scripts/run_tests.py`*