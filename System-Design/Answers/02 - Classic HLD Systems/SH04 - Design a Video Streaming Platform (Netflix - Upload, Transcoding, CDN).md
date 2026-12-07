# SH04. Design a Video Streaming Platform (Netflix - Upload, Transcoding, CDN)

**Interview Answer (Simple):**
Video streaming systems like **Netflix / YouTube** separate the **Control Plane** (auth, search, metadata in SQL/NoSQL) from the heavy **Data Plane** (video bytes).
1. **Upload & Transcoding:** Creators upload raw video directly to **S3** (multipart Presigned URLs). An event triggers a distributed **Transcoding Pipeline** (FFmpeg workers) that splits the video into short 2–4 second segments and encodes multiple resolutions (`360p`, `720p`, `1080p`, `4K`) using **HLS / DASH**.
2. **Adaptive Bitrate Streaming (ABR) & CDN:** Video segments are cached on global **CDN Edge Servers (CloudFront / Open Connect)**. The player automatically switches quality based on the user's live internet speed without buffering.

**Key Points:**
- **DAG Transcoding:** Split a 2-hour movie into 5-minute chunks and transcode chunks in parallel across worker nodes for 10x faster processing.
- **HLS / DASH Manifest (`.m3u8`):** Index file listing segment URLs for each bitrate.
- **Watch History / Resume:** Lightweight heartbeats every 10–30s update `{ userId, videoId, timestamp }` in Redis/Cassandra.

**Example:**
```text
Upload: Creator -> S3 -> Queue -> Parallel FFmpeg Workers -> HLS Segments (360p/720p/1080p) -> S3
Play:   User -> CDN Edge (.m3u8 manifest + .ts segments, Adaptive Bitrate)
```

**Hindi Summary:**
Netflix/YouTube mein video S3 par upload ho kar **FFmpeg workers** se multiple qualities (`360p/720p/1080p` **HLS/DASH** segments) mein transcode hota hai. Playback ke liye global **CDN** aur **Adaptive Bitrate** use hota hai taaki buffering na ho.
