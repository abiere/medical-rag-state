# LIVE STATUS — auto-updated every 5 minutes
> Last update: **2026-12-13 10:17:16 UTC**

## Services
| Service | Status |
|---|---|
| medical-rag-web | ✅ active |
| transcription-queue | ✅ active |
| book-ingest-queue | ❌ inactive |
| ttyd | ✅ active |
| qdrant | ✅ healthy |
| ollama | ✅ healthy |

## Book Ingest
| Metric | Value |
|---|---|
| Current job | idle |
| Queued | 0 |
| Total books | 34 |
| Ingested | 74 |
| Vectors in medical_library | 17522 |
| Images pending approval | 2026 |
| Images approved | 0 |

## Video Transcription
| Metric | Value |
|---|---|
| Current job | idle |
| Queued | 11 |
| Done | 55 / 69 |
| Vectors in nrt_video_transcripts | 250 |

## System
| Metric | Value |
|---|---|
| RAM used | 6.06 GB / 32.86 GB (18%) |
| CPU | 55.7% |
| Disk used | 184.6 GB / 322.3 GB (60%) |
| Uptime | up 34 weeks, 2 days, 4 hours, 41 minutes |

## Recent markers
- `2026-12-13T10:17:16` **ingest_failed** — 2021_Demos_Finding_and_Fixing_the_Glitch__Sports_Specific_Reset__and_Advanced_SC.mp4 ingest FAILED
- `2026-12-13T10:17:16` **transcription_done** — 1.Upper_Body_Techniques.mp4 complete (55/13)
- `2026-12-13T10:17:16` **ingest_failed** — 1.Upper_Body_Techniques.mp4 ingest FAILED
- `2026-12-13T10:16:45` **queue_empty** — All 13 videos transcribed
- `2026-12-13T10:16:45` **transcription_done** — NRT_Sports_Specific_or_Universal_Reset.mp4 complete (55/13)

## Nightly Consistency
```
  TRANSCRIPT ONTBREEKT IN QDRANT: 1.Upper_Body_Techniques_part002.json (type: qat)
  TRANSCRIPT ONTBREEKT IN QDRANT: Manual_Muscle_Testing_1.json (type: qat)
  TRANSCRIPT ONTBREEKT IN QDRANT: Everything_Reset_Sequence_-_Part_4_part001.json (type: qat)
  TRANSCRIPT ONTBREEKT IN QDRANT: Indicator_Muscle.json (type: qat)
  BOEK ONTBREEKT IN QDRANT: test_acupuncture.pdf (collectie: medical_library)
  BOEK ONTBREEKT IN QDRANT: Orthopedic Physical Assessment_nodrm.epub (collectie: medical_library)
  BOEK ONTBREEKT IN QDRANT: Touch for Health_ The Complete Edition_ A Practical Guide to Natural Health With Acupressure Touch_nodrm.pdf (collectie: medical_library)
  BOEK ONTBREEKT IN QDRANT: Bates Guide to Physical Examination 14e editie - Bickley.epub (collectie: medical_library)
```

## Queue log (last 10 lines)
```
2026-12-13 10:17:18,692  INFO      START  nrt/Miraculous_Sequence_-_Part_1.mp4  (689 MB)
2026-12-13 10:17:18,692  INFO      Using existing segments for Miraculous_Sequence_-_Part_1.mp4: 2 parts
2026-12-13 10:17:18,692  INFO      Transcribing 2 segments for Miraculous_Sequence_-_Part_1.mp4
2026-12-13 10:17:18,801  INFO      DONE   nrt/Miraculous_Sequence_-_Part_1.mp4  (0s, 2 segments)
2026-12-13 10:17:18,802  WARNING   Transcript not found for ingestion: /root/medical-rag/data/transcripts/Miraculous_Sequence_-_Part_1.json
2026-12-13 10:17:18,932  INFO      START  nrt/Miraculous_Sequence_-_Part_2.mp4  (664 MB)
2026-12-13 10:17:18,932  INFO      Using existing segments for Miraculous_Sequence_-_Part_2.mp4: 2 parts
2026-12-13 10:17:18,933  INFO      Transcribing 2 segments for Miraculous_Sequence_-_Part_2.mp4
2026-12-13 10:17:19,057  INFO      DONE   nrt/Miraculous_Sequence_-_Part_2.mp4  (0s, 2 segments)
2026-12-13 10:17:19,057  WARNING   Transcript not found for ingestion: /root/medical-rag/data/transcripts/Miraculous_Sequence_-_Part_2.json
```
