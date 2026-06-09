---
Task ID: contentforge-build
Agent: Super Z (Main)
Task: Build complete ContentForge pipeline from spec, test on ahyeon video, push to git

Work Log:
- Created full directory structure: agents/, lib/, .claude/skills/, templates/, workspace/
- Installed dependencies: mediapipe, opencv, gdown, pysrt, rich, typer
- Cloned 3 GitHub skills: video-use, hyperframes, ffmpeg-skill (all successful)
- Built custom face-reframe skill (SKILL.md + lib/face_tracker.py + lib/crop_smoother.py)
- Built 6 lib/ modules: drive_downloader, srt_parser, face_tracker, crop_smoother, subtitle_styler, manifest
- Built 8 agents: ingest, transcribe, clip_selector, trim, reframe, subtitle, graphics, export
- Built pipeline.py main entry point with argparse CLI
- Created pipeline.config.json, CLAUDE.md, README.md, .env.example, .gitignore
- Fixed bugs: manifest key mismatches, z-ai SDK import fallback, improved heuristic clip selector
- Re-downloaded source video (744MB) and SRT (80KB) from Google Drive
- Ran full pipeline on 45min BABYMONSTER episode:
  - Ingest: 1920x1080 @ 30fps, 2702.8s
  - Transcription: 1147 SRT entries parsed
  - Clip Selection: 3 viral clips selected (scores: 0.83, 0.78, 0.70)
  - Trimming: 3 clips cut (19MB, 25MB, 22MB)
  - Face Reframe: 3 clips reframed to 1080x1920 with face tracking + ASS subtitles
  - Graphics: copied with hook text
  - Export: 3 final clips (32MB each, 1080x1920, 33s)
- Sent all 3 clips to Telegram (chat_id: 1263089875)
- Git initialized, committed on main branch

Stage Summary:
- Repository: /home/z/my-project/contentforge/ (committed: fc99ed2)
- Output clips in: /home/z/my-project/contentforge/workspace/output/
  - clip_1_0.83.mp4 (32MB, 1080x1920, 33s)
  - clip_2_0.78.mp4 (32.5MB, 1080x1920, 33s)
  - clip_3_0.70.mp4 (32.2MB, 1080x1920, 33s)
- All 3 clips sent to Telegram for user evaluation
- gh CLI not available for remote push (user needs to create repo manually)