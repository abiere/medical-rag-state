# LIVE STATUS — auto-updated every 5 minutes
> Last update: **2026-12-23 13:29:15 UTC**

## Services
| Service | Status |
|---|---|
| medical-rag-web | ✅ active |
| transcription-queue | ⚠️ activating |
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
| Queued | 0 |
| Done | 55 / 69 |
| Vectors in nrt_video_transcripts | 250 |

## System
| Metric | Value |
|---|---|
| RAM used | 14.93 GB / 32.86 GB (45%) |
| CPU | 50.1% |
| Disk used | 185.1 GB / 322.3 GB (60%) |
| Uptime | up 35 weeks, 5 days, 7 hours, 53 minutes |

## Recent markers
_geen markers_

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
2026-12-23 13:29:19,537  WARNING   Transcript not found for ingestion: /root/medical-rag/data/transcripts/Everything_Reset_Sequence_-_Part_5.json
2026-12-23 13:29:19,868  INFO      START  nrt/How_to_Reset_23_More_Muscles.mp4  (412 MB)
2026-12-23 13:29:19,868  INFO      Using existing segments for How_to_Reset_23_More_Muscles.mp4: 2 parts
2026-12-23 13:29:19,868  INFO      Transcribing 2 segments for How_to_Reset_23_More_Muscles.mp4
2026-12-23 13:29:19,996  INFO      DONE   nrt/How_to_Reset_23_More_Muscles.mp4  (0s, 2 segments)
2026-12-23 13:29:19,997  WARNING   Transcript not found for ingestion: /root/medical-rag/data/transcripts/How_to_Reset_23_More_Muscles.json
2026-12-23 13:29:20,377  INFO      START  nrt/Miraculous_Sequence_-_Part_1.mp4  (689 MB)
2026-12-23 13:29:20,378  INFO      Using existing segments for Miraculous_Sequence_-_Part_1.mp4: 2 parts
2026-12-23 13:29:20,378  INFO      Transcribing 2 segments for Miraculous_Sequence_-_Part_1.mp4
2026-12-23 13:29:20,514  INFO      DONE   nrt/Miraculous_Sequence_-_Part_1.mp4  (0s, 2 segments)
```
