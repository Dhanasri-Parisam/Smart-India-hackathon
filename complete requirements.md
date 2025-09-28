Short summary & primary goals

Goal: Build Pragnaa, an offline-first Progressive Web App (PWA) + Android app (single codebase), optimized for low-end devices and low bandwidth. Key features: localized content (multiple regional languages), adaptive curriculum, LMS (lessons, quizzes, micro-learning), teacher dashboard (attendance, live meetings), smart attendance (including SMS fallback), offline caching & sync, analytics, and basic AI personalization. These are all drawn from the PPT. 

SIH_PPT cc-1

2) Feature list (developer-ready)

Core (student-facing)

Sign up / Login (phone + OTP, local auth fallback)

Profile (class, school, language)

Localized lesson library (video/audio/text) — NCERT-aligned

Course progress & adaptive learning path (AI recommendation)

Quizzes & micro-learning (short quizzes, MCQs)

Offline download for lessons & quizzes

Local notes/highlights

Discussion / Q&A per lesson (sync when online)

Live meetings (low-bandwidth mode + recorded sessions)

Notifications & SMS reminders for offline users

Teacher dashboard

Class management (students, sections)

Smart attendance (QR, Bluetooth, manual; SMS fallback)

Create/assign lessons & quizzes

Track student performance & analytics

Host/launch live sessions (WebRTC/Socket.IO fallback)

Local content upload (teacher uploads content to device for offline sync)

Admin (school/district)

Onboard schools & teachers

Content management (Strapi or CMS)

Reporting & analytics (usage, attendance, engagement)

Device management & sync status

Platform & infra features

PWA + Android (React, or Flutter/React Native)

Offline-first: IndexedDB (browser) + local persistent storage (mobile)

Background sync & conflict resolution

SMS gateway fallback for attendance & critical alerts

Lightweight AI personalization endpoints (recommendations)

Multi-language support (i18next)

Scalable backend (stateless API, Redis cache, job queue for sync)

Security: role-based auth, TLS, safe data storage

3) Architecture & tech stack (recommended)

Single-code approach (fastest): React for web (Next.js) as PWA + React Native (Expo) for Android sharing many components & design tokens. Alternatively use Flutter to share UI more fully — pick team preference.

Recommended stack

Frontend web (PWA): Next.js + React + Tailwind CSS + Workbox service worker + IndexedDB (idb) for offline data

Mobile app: React Native (Expo) or Flutter (if you prefer Flutter). I’ll show React Native snippets.

Backend: Node.js + Express (or NestJS) + JWT auth + REST + GraphQL optional

Realtime: Socket.IO for chat/teacher presence, WebRTC for live meetings (SFU like mediasoup or Jitsi for scale)

Database: PostgreSQL (relational for users/content), MongoDB for flexible content metadata if needed, Redis for sessions/queues

CMS for content: Strapi (headless CMS) or Sanity

AI: Python microservices using TensorFlow / PyTorch or call external APIs (ChatGPT / Gemini) for personalization

Deployment: AWS (ECS/EKS), GCP, or Vercel (frontend). Use Cloudflare for CDN.

SMS gateway: Twilio / Fast2SMS (India)

Analytics: custom (Pandas/Strapi) + Google Analytics (when online)

4) Database schema (core tables)

Below are the essential tables for PostgreSQL (simplified).

users
- id (uuid)
- name
- phone
- email
- role (student/teacher/admin)
- password_hash
- language
- school_id
- class
- created_at, updated_at

schools
- id, name, district, address, timezone

lessons
- id, title, description, language, grade, content_type (video/audio/text),
- content_url (cdn/path), duration, size_bytes, created_by, tags

courses
- id, title, grade, language, lesson_ids (array), created_at

quizzes
- id, lesson_id, questions (json), passing_score, created_by
- questions: [{id, text, options[], correct_index, marks}]

student_progress
- id, user_id, lesson_id, status (not_started/in_progress/completed),
- score, last_viewed_at, local_changes bool

attendance
- id, school_id, class, date, present_list (json), recorded_by, method (QR/SMS/manual)

sync_queue
- id, device_id, payload_type, payload_json, status, retries


(Use file storage for large media; keep metadata in DB.)

5) API endpoints (REST) — minimal set (expand as needed)

Auth

POST /api/auth/otp/request — send OTP

POST /api/auth/otp/verify — verify phone OTP (returns JWT)

POST /api/auth/login — email/password (for teachers/admins)

POST /api/auth/refresh — refresh token

Users

GET /api/users/me

PUT /api/users/me

Lessons & Courses

GET /api/courses (filter by grade, lang)

GET /api/courses/:id

GET /api/lessons/:id

POST /api/lessons (teacher/admin)

GET /api/lessons/:id/download (signed URL to CDN)

Quizzes

POST /api/quizzes/:id/submit (store result, score)

GET /api/quizzes/:id/result

Attendance

POST /api/attendance (payload, supports offline queued sync)

GET /api/attendance/school/:id?date=YYYY-MM-DD

Sync

POST /api/sync/push — push local events (attendance, progress)

GET /api/sync/pull?since=timestamp — get server changes

AI personalization

POST /api/ai/recommendations — {user_id, recent_activity} -> list of lesson_ids

Admin

GET /api/admin/reports/usage — analytics

All endpoints must accept If-Modified-Since/ETags to reduce data transfer.

6) Offline-first & PWA strategy (critical for rural)

Key patterns

Cache static shell: HTML, CSS, JS via service worker (App Shell).

Cache content assets: video/audio smaller bitrate versions, using runtime caching.

Download for offline: allow teacher / student to "download lesson" — store metadata (IndexedDB) and media in Cache API or use FileSystem API (mobile).

IndexedDB: store lesson progress, quiz answers, attendance records locally; mark synced: false and push to server when online.

Background Sync: Use Background Sync API (where available) + periodic sync via native app background jobs.

Conflict resolution: server wins for content; merge for attendance and progress using timestamps and device_id.

Low-bandwidth media: store multi-bitrate resources and default to the smallest on 2G.

SMS fallback: attendance: when no connectivity, push attendance to SMS gateway using teacher mobile to receive -> server ingests via API (teacher sends SMS to central number with structured template), or the app triggers the teacher's phone SMS via intent (careful on privacy).

Service Worker: use Workbox for common routing and caching strategies.

7) Starter code & examples
7.1 manifest.json (PWA)
{
  "name": "Pragnaa - Digital Learning",
  "short_name": "Pragnaa",
  "start_url": "/?utm_source=homescreen",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#0ea5a4",
  "icons": [
    {"src": "/icons/icon-192.png","sizes":"192x192","type":"image/png"},
    {"src": "/icons/icon-512.png","sizes":"512x512","type":"image/png"}
  ],
  "description": "Offline-first learning app for rural students"
}

7.2 Simple service worker using Workbox (register in Next.js)

/src/service-worker.js

import {precacheAndRoute} from 'workbox-precaching';
import {registerRoute} from 'workbox-routing';
import {NetworkFirst, CacheFirst, StaleWhileRevalidate} from 'workbox-strategies';

// Precache build assets
precacheAndRoute(self.__WB_MANIFEST || []);

// API requests - NetworkFirst to get updates but fallback to cache
registerRoute(
  ({url}) => url.pathname.startsWith('/api/'),
  new NetworkFirst({cacheName: 'api-cache', networkTimeoutSeconds: 10})
);

// Media assets - CacheFirst (large expiration)
registerRoute(
  ({request}) => request.destination === 'video' || request.destination === 'audio',
  new CacheFirst({
    cacheName: 'media-cache',
    plugins: [
      // expiration plugin if desired
    ]
  })
);

// Fallback offline page
self.addEventListener('install', (event) => {
  // optional: precache offline.html
});


Register SW (Next.js / React):

if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('/service-worker.js')
      .then(reg => console.log('SW registered', reg))
      .catch(err => console.log('SW failed', err));
  });
}

7.3 IndexedDB helper example (idb)
import { openDB } from 'idb';
export const dbPromise = openDB('pragnaa-db', 1, {
  upgrade(db) {
    db.createObjectStore('progress', {keyPath: 'id'});
    db.createObjectStore('syncQueue', {keyPath: 'id', autoIncrement: true});
  }
});

7.4 React (Next.js) app structure (suggested)
/src
  /components
    LessonCard.jsx
    VideoPlayer.jsx
  /pages
    index.jsx
    /lessons/[id].jsx
    /teacher/dashboard.jsx
  /lib
    api.js
    idb.js
  /service-worker.js
public/
  manifest.json
  icons/

7.5 React Native skeleton (Expo) — main screens

App.js (simplified)

import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createStackNavigator } from '@react-navigation/stack';
import Home from './screens/Home';
import Lesson from './screens/Lesson';
import TeacherDashboard from './screens/TeacherDashboard';
const Stack = createStackNavigator();

export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator initialRouteName="Home">
        <Stack.Screen name="Home" component={Home}/>
        <Stack.Screen name="Lesson" component={Lesson}/>
        <Stack.Screen name="TeacherDashboard" component={TeacherDashboard}/>
      </Stack.Navigator>
    </NavigationContainer>
  );
}


Each screen should reuse shared components (cards, buttons) to keep UI consistent with web. Use react-native-web to share some components and styles.

8) Security, privacy & accessibility

All network calls over HTTPS

JWT + refresh tokens; minimal PII on device; encrypt sensitive local storage using device storage encryption (Keychain / Keystore)

RBAC: student/teacher/admin permissions enforced server-side

Accessibility: large fonts, high contrast, keyboard navigation for web; support for screen readers

Data retention and opt-in for analytics (privacy policy & consent)

9) AI / personalization & analytics

Personalization: send user progress to AI microservice (/api/ai/recommendations) which returns next best lessons and quizzes; keep model lightweight (rule-based + simple collaborative filtering initial).

Analytics: collect event logs (local first), batch upload to analytics service when online; store anonymized events for dashboards (Pandas or BigQuery).

Offline ML: small heuristics on-device for immediate suggestions (e.g., "repeat last quiz", "watch simpler lesson").

10) Testing & CI/CD

Unit tests: Jest (JS), Detox / React Native Testing Library for mobile

E2E: Playwright (web) + Detox (mobile)

CI: GitHub Actions to run tests, lint, build

Deploy web on Vercel (Next.js) or Netlify; backend on AWS ECS or Heroku; mobile builds via EAS (Expo Application Services) or Fastlane

11) Deployment & low-cost hosting tips (for pilot)

Use Vercel for web hosting (free tier for prototypes) + AWS S3/CloudFront for media

Use Firebase Auth / Firestore for quick MVP but plan to migrate to custom backend for richer features

Use low-cost object storage (Backblaze, DigitalOcean Spaces) if budget-limited

12) Two single-copy prompts you can paste into an AI dev assistant or a human dev to generate the full app/website
A) Master prompt — Build the full app (PWA + Android)

Build a production-ready Progressive Web App (PWA) and cross-platform Android app called Pragnaa — an offline-first digital learning platform for rural school students (based on the attached PPT: Pragnaa — Digital Learning platform for Rural School Students in Nabha). Use Next.js for the web PWA (React + Tailwind), and React Native (Expo) for Android, sharing UI components where feasible. Implement the following features exactly:

Auth: phone+OTP for students; email/password for teachers/admins; JWT tokens.

Student flows: localized lesson library (NCERT-aligned), download lessons for offline use, progress tracking, adaptive learning recommendations (AI microservice), quizzes with local scoring, discussion threads per lesson, live meeting playback.

Teacher flows: class management, smart attendance (QR/manual/Bluetooth), create/assign lessons/quizzes, analytics dashboard, ability to upload content locally for offline students. Include SMS fallback for attendance when offline.

Admin flows: school onboarding, content management (headless CMS integration), reports on usage and attendance.

Offline-first behavior: service worker + Workbox caching, IndexedDB for progress and queued events, background sync to push local changes to server, conflict resolution rules. Provide multi-bitrate media and automatic low-bitrate selection for 2G/3G.

API: deliver a REST API with endpoints for auth, lessons, courses, quizzes, attendance, sync, and AI recommendations. Provide OpenAPI/Swagger docs.

AI: implement a simple recommendations endpoint (can be rule-based) and wire up an endpoint to call an external model (ChatGPT/Gemini) for content suggestions; include placeholders for training data.

Localization: support at least Punjabi and English, enable dynamic switching stored in user profile.

Security: enforce TLS, RBAC, encrypted local storage on mobile, server-side validation.

DevOps: include GitHub Actions for build/test; deploy web on Vercel, backend on AWS or Render; include a simple script to build Android app (EAS or Gradle).

Deliverables: full repo structure for web and mobile, Dockerfile for backend, detailed DB schema (SQL), full API spec (OpenAPI v3), service worker code, idb helper utilities, example sync logic, and seed scripts to populate demo content. Also include CI/CD config and deployment steps.

Prioritize offline reliability and low-bandwidth performance, and ensure UI components are reusable across web and mobile. Provide a README that explains how to run locally, run tests, and deploy a minimal pilot for 500–1000 students. Use the PPT as the functional spec (Pragnaa). 

SIH_PPT cc-1

B) UI prompt — generate identical UI for website (from app)

Generate a pixel-perfect responsive UI for Pragnaa website that matches the Android app UI. Tech: Next.js + Tailwind CSS. Provide:

A living styleguide (colors, typography, spacing, components) and reusable React components (Button, Card, LessonList, VideoPlayer, QuizCard, TeacherDashboard Widgets).

Desktop and mobile responsive pages: Home (course discovery), Course page, Lesson page (video + notes + quiz), Downloads, Teacher Dashboard (attendance, create lesson), Admin Dashboard (analytics).

PWA manifest + icons + service worker registration.

Accessibility: ARIA labels, keyboard navigation, contrast checks, font-size scaling.

Provide mock JSON data & a demo page that simulates offline usage (use the IndexedDB helper). The UI should support Punjabi and English text placeholders.

Output must include a Figma JSON export or component-level CSS (Tailwind classes), and the mapped React components for reuse in React Native via react-native-web or a shared component library.

13) Quick implementation priority for an MVP (what to build first)

Auth (phone OTP), user profiles, school onboarding.

Lesson listing + lesson viewing with download for offline.

IndexedDB sync + service worker caching + basic sync API.

Quizzes (local) and student progress tracking.

Teacher dashboard with attendance (manual + QR).

AI recommendation endpoint (rule-based v1).

Live meeting playback + recorded lessons.
