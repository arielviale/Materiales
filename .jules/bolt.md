# Bolt's Journal

## 2024-05-22 - Initial Setup
**Learning:** Initialized Bolt's journal.
**Action:** Always check this file for critical learnings before starting.

## 2024-05-22 - Gemini API Caching Pattern
**Learning:** High-latency GenAI calls were uncached, leading to redundant network requests and poor UX on reload.
**Action:** Implemented `localStorage` caching with `simpleHash` for prompt keys. Always check for caching mechanisms on expensive third-party API calls in client-side apps.
