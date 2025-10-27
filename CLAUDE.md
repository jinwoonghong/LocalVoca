# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**CheckVoca** is a local-first vocabulary learning application using IndexedDB as the single source of truth (SSOT). The system consists of:
- **Core** (`packages/core`): Data models, Dexie storage, SM-2 spaced repetition, local event broadcasting
- **Web App** (`apps/web`): Management/quiz SPA with manual sync UI
- **Chrome Extension** (`apps/extension`): Word selection/definition lookup/local storage + web handoff
- **GAS Mobile** (optional): Mobile-friendly quiz interface via Google Apps Script

## Architecture Principles

### Local-First Design
- IndexedDB (via Dexie) is the single source of truth
- All core functionality works offline (network = 0)
- Cloud sync is **manual and optional** via Push/Pull operations
- BroadcastChannel `checkvoca-cache` broadcasts `word:updated` events for immediate UI updates across tabs

### Data Flow
```
Extension → Core (local storage) → Web handoff → Web displays lists/quizzes
Sync button → Backend (Firestore/Drive) Push/Pull
```

### Key Data Models

**WordEntry**:
- Unique ID format: `normalizedWord::url`
- Includes: word, context, contextSnapshot (sentences array), definitions, phonetic, audioUrl
- Tracking: viewCount, lastViewedAt, createdAt, updatedAt
- Soft delete via `deletedAt` (tombstone pattern)

**ReviewState**:
- SM-2 algorithm: nextReviewAt, interval, easeFactor, repetitions, history[]

## Synchronization Protocol

### Manual Sync Strategy
- **Pull**: Fetch cloud documents where `updatedAt > lastPulledAt` (paginated) → merge to local
- **Push**: Upload local changes where `updatedAt > lastPushedAt` → upsert/delete on cloud
- **Merge Rules**: LWW (Last-Write-Wins) based on `updatedAt`; tombstone (`deletedAt`) takes precedence

### Sync State
```typescript
syncState: {
  backend: 'firestore' | 'drive',
  lastPulledAt?: number,
  lastPushedAt?: number
}
```

### Backend Options
- **Firestore**: `users/{uid}/words`, `users/{uid}/reviews` with `updatedAt`, `deletedAt` fields
- **Drive (Apps Script)**: Full snapshot JSON storage/restore (phase 1); incremental sync (phase 2)

## Environment Variables

- `VITE_AUTO_CLOUD_SYNC`: `0` (default) or `1` - controls automatic cloud sync
- `VITE_SYNC_BACKEND`: `firestore` (default) or `drive` - selects sync backend

## Development Commands

### Testing Strategy
- **Unit tests**: SM-2 algorithm, delta calculation, LWW merge logic, tombstone handling, Dexie repo CRUD
- **Integration tests**: Extension→Web handoff event reception, Firestore Pull/Push roundtrip with pagination
- **Manual scenarios**: Offline functionality (word add/quiz/CSV export), sync button success/failure paths
- **Performance regression**: Seed 10K words, measure list/search/quiz response times

### Performance Targets
- Support up to 10,000 words with responsive list/search/quiz operations
- Maintain data integrity through snapshot versioning, LWW merge, tombstone propagation

## Critical Implementation Details

### Snapshot Format
```typescript
{
  snapshotVersion: 2,
  wordEntries: WordEntry[],
  reviewStates: ReviewState[],
  ...
}
```

### Dexie Indexes
- `word_entries`: `&id, normalizedWord, url, createdAt, updatedAt, lastViewedAt`
- `review_states`: `&id, wordId, nextReviewAt`

### UI Components

**Extension Popup**: Word search → definition display → save to local DB → optional web quiz handoff

**Web /words**: List/search/tags, include toggle, bulk edit, sync dropdown (upload/download + status)

**Web /quiz**: Card display → answer toggle → SM-2 rating → view count increment, keyboard shortcuts (next/show/rate), debug panel (Ctrl+D)

## Data Integrity Requirements

- Snapshot versioning for backward compatibility
- LWW (Last-Write-Wins) merge strategy with conflict detection
- Tombstone deletion propagation across sync operations
- Privacy-first: local storage by default, sync only with explicit user consent
