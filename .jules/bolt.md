# Bolt's Journal

## 2024-05-22 - Initial Setup
**Learning:** Initialized Bolt's journal.
**Action:** Always check this file for critical learnings before starting.

## 2024-05-22 - Gemini API Caching
**Learning:** API calls were re-triggered on every button click. Implemented `localStorage` caching with `simpleHash`.
**Action:** Always wrap `localStorage` in try/catch blocks and use hash-based keys for prompt caching.
