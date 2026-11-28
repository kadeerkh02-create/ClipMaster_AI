# ClipMaster AI — Professional Starter

This is a responsive, browser-based front-end starter for the ClipMaster AI product.

## Run it
- Open `index.html` in a modern browser, or upload the folder to a static hosting provider.
- No build tools or paid account are required for this front-end preview.

## What works in this starter
- Responsive dark premium black/purple interface
- Navigation between Overview, AI Clipper, Video Editor, Captions Studio, My Projects, and Settings
- Local video file selection and in-browser preview (the file is not uploaded)
- Basic URL format validation (does not fetch or download video)
- Caption text/style preview
- Local project list stored in this browser

## What is NOT implemented yet
This is not yet a production AI video editor. The following need a secure backend and separate integration/testing:
- Actual YouTube import/clipping (only where access and rights permit)
- Speech-to-text, highlight detection, clip generation
- Animated word-by-word captions and multilingual transcription
- Timeline editing, crop/reframe, transitions, effects, audio processing
- MP4 rendering and 720p/1080p/4K exports
- Google/email authentication, database, cloud storage, user accounts
- Admin panel, billing/quotas, moderation, rate limits, audit logs
- Android APK / Play Store packaging

## Production architecture recommendation
- Web: Next.js + TypeScript
- API: Python FastAPI
- Video: FFmpeg workers in isolated containers
- Database/auth: Supabase or equivalent
- Queue: Redis + background workers
- Storage: private object storage with short-lived signed URLs
- Captions: speech-to-text provider with language evaluation
- Mobile: React Native / Expo or a trusted PWA-first approach

## Safety and compliance
Only process videos the user owns or is authorized to edit. A YouTube URL validator is not permission to download YouTube audiovisual content. Review the current YouTube Terms and API policies and obtain required approvals before building any YouTube download/import path.

Do not deploy this starter as a secure multi-user service. It has no server-side authentication, authorization, encryption-at-rest policy, or cloud isolation.
