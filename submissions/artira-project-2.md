# Project 2 Submission — @artira

Summer Pilot 2026, Project 2 — Internal communications platform.

## Summary

Built a real-time communications platform to replace Discord for the cohort. Features live chat with Supabase Realtime, threaded replies, emoji reactions, typing indicators, direct messages, user presence tracking, admin-gated announcements, and channel management. Dark-first UI with vivid gradients, confetti celebrations, interactive demo mode with guided tour, mobile responsive.

## Production URL

https://cohort-comms-rho.vercel.app

Build repo: https://github.com/artira/cohort-comms

Demo (no signup): https://cohort-comms-rho.vercel.app/demo

Demo login: alex@demo.comms / demo1234

## PM platform integration notes

Not yet integrated. The comms platform runs independently. Future integration paths: webhook notifications in #announcements when tasks complete, deep links from task comments to chat threads, shared Supabase auth across both platforms.

## Architecture

- Frontend: Next.js 16 App Router + Tailwind CSS
- Auth: Supabase Auth (email/password) with presence tracking (online/away/offline)
- Realtime: Supabase Realtime (postgres_changes subscriptions for live message delivery)
- Database: Supabase Postgres with RLS on all 7 tables (profiles, channels, messages, reactions, direct_messages, channel_members, typing_indicators)
- Hosting: Vercel

## Security (post-review fixes)

- All SELECT policies gated to authenticated users only (no anon-key data leakage)
- Announcement channels enforce is_admin=true at the RLS level — non-admins cannot post even via direct API calls
- Direct messages enforce sender/recipient-only reads at the database level
- Message insert/update/delete restricted to author_id matching auth.uid()

## Features

**Real-time chat:** Live messaging via Supabase Realtime, typing indicators (animated dots), user presence (online/away/offline with color-coded dots), emoji reactions (👍 ❤️ 😂 🎉 🚀 👀)

**Direct messages:** Private 1-on-1 conversations, DM list in sidebar with presence dots, click any member to start a DM, sender/recipient-only RLS

**Async threads:** Reply to any message to open a threaded conversation, thread panel visible on both desktop and mobile (full-screen overlay on mobile)

**Admin-gated announcements:** is_admin flag on profiles, RLS policy blocks non-admin posting to announcement channels, UI hides composer and shows lock icon for non-admins

**Channel management:** Create channels with emoji and type (chat/announcement/thread-board), rename channels, archive channels, 6 default channels auto-joined on signup

**Celebrations:** Slash commands (/confetti, /fireworks, /party, /hearts, /rockets), auto-confetti on "shipped"/"launched"/"merged", emoji rain, party mode with rainbow names

**Interactive demo:** No-signup demo mode at /demo with guided 8-step tour, tooltips highlighting each feature, simulated typing and auto-replies, pre-populated conversations

**Mobile responsive:** Hamburger nav, full-screen thread and member panels on mobile, responsive channel header

## Known limitations

- No email notifications (in-app only)
- No file/image uploads
- No voice channels
- No keyword search across messages
- No message pinning (UI placeholder only)
- Typing indicator cleanup is client-side only
- Single commit history (should have been incremental)
- No automated tests or CI

## Agent usage

- Research: Claude (claude.ai) — reviewed project requirements, identified Supabase Realtime architecture for live messaging, scoped channel types, threading model, and DM schema
- Dev: Claude built the full Next.js + Supabase app including auth with presence tracking, real-time messaging, threaded replies, emoji reactions, typing indicators, direct messages with RLS, admin-gated announcements, channel CRUD with archive, confetti/celebration system, interactive demo with guided tour, dark-themed UI with animations, mobile responsive panels, and seed script
- QA: Build verified locally (npm run build clean), manual smoke test (signup, send messages, reactions, threads, DMs, typing indicators, channel creation, admin announcement gate, mobile nav, demo tour), deployed to Vercel
- Post-review fixes: Claude addressed all reviewer feedback — auth-gated SELECT policies, admin-only announcements with RLS enforcement, DM implementation, mobile thread/member visibility, channel rename/archive

## Test plan

- [x] `npm run build` passes
- [x] Sign up and send messages in real-time
- [x] Emoji reactions add/remove correctly
- [x] Thread replies appear in side panel (desktop + mobile)
- [x] Direct messages: send, receive, private to sender/recipient
- [x] Typing indicators show and disappear
- [x] Channel creation, rename, archive works
- [x] Admin-only announcements: non-admin sees lock, cannot post
- [x] Anon key cannot read data without authentication
- [x] Members panel shows online/away/offline with DM button
- [x] Mobile responsive (hamburger nav, full-screen panels)
- [x] Demo mode with guided tour works without signup
- [x] Slash commands trigger confetti/emoji rain
- [x] Production deploy at https://cohort-comms-rho.vercel.app