# Offline and Sync

Kavindu's old tracker had no cloud sync (A-05), and his connection is intermittent. FundTrail is **offline-first**: every create, edit, delete and read works with no network, and saving offline looks exactly like saving online.

**Sources:** [`Docs/Architecture.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/Architecture.pdf) §4 · [ADR-0004](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/adr/0004-offline-room-mirror.md) · [`Docs/testing/offline.pdf`](https://github.com/PulithThewmika/Fundtrail-android/blob/main/Docs/testing/offline.pdf)

![Write and sync path](https://github.com/user-attachments/assets/88884e8a-e5d8-4ad1-9f14-06d5b9158861)

## Principles

- **Firestore is the source of truth.** Room is a read mirror and can be rebuilt from Firestore at any time.
- **Only two things write to Room:** the sync listeners and sign-out. Repositories never write Room directly, so it can't drift into a second source of truth.
- **Firestore's local cache is the offline queue.** Persistence is always on.

```mermaid
sequenceDiagram
    participant UI as Screen / ViewModel
    participant UC as Use case
    participant Repo as Repository
    participant FS as Firestore (local cache + server)
    participant Sync as SyncManager
    participant Room as Room

    UI->>UC: save(entry)
    UC->>Repo: add(entry)
    Repo->>FS: set() with client-generated ID
    Note over FS: Applied to the local cache at once,<br/>queued on disk while offline
    Repo-->>UI: Success ("saved")
    FS-->>Sync: snapshot (from cache, later from server)
    Sync->>Room: upsert in one transaction
    Room-->>UI: Flow emits, the screen updates
```

## Writes: UI → Firestore

- Repositories use `set`, `update` or a `WriteBatch` and **don't wait for the server**. The write lands in the local cache immediately and is queued on disk; the queue survives restarts.
- **Document IDs are generated on the client**, so nothing needs a round trip.
- **Writes that must succeed together use one batch** (invoice receipt, recurring confirm, saving a goal).
- **No transactions** (`runTransaction` needs the server). Batches, deterministic IDs and increments instead.
- **Conflicts:** last write wins per field. Updates send only changed fields, so two devices editing different fields don't clash.
- **A write the server rejects** is rolled back in the local cache; the listener delivers the reverted document and Room corrects itself.

## Sync listeners: Firestore → Room

- One snapshot listener per collection plus one on the profile, in `data/sync`, running in the application scope.
- They start when a user signs in and stop when they sign out.
- **Unfiltered:** the first snapshot delivers everything, then only changes. Firestore resumes incrementally after a reconnect.
- Each snapshot is applied to Room **in one Room transaction**: added or modified → upsert; removed or soft-deleted → delete the row.
- Pending server timestamps are read as estimates, and mappers are null-safe.

## Sync status and screen states

The data layer exposes a `SyncStatus` with `initialSyncDone`, `isOnline` and `lastError`. Every load-and-display screen maps it with one shared helper:

| Room has data | Initial sync done | Online | Shown |
|---|---|---|---|
| yes | — | — | **Content** |
| no | yes | — | **Empty** (the user really has nothing yet) |
| no | no | yes | **Loading** (first sync on this device) |
| no | no | no | **"You're offline. Connect once to load your data."** |

- **No blank screen offline.** Every combination renders something.
- **One app-wide offline banner**, driven by `isOnline`.
- **Content always wins.** Sync problems never replace data; a listener error is a non-blocking snackbar.
- **Forms never block on connectivity.**

## Sign-out

`SignOutUseCase` runs these steps in order:

1. **Check for unsynced writes** with a short timeout. If some are still queued, ask: "Some changes haven't synced yet and will be lost if you sign out."
2. **Stop the sync listeners.**
3. **Sign out** of Firebase Auth.
4. **Clear Firestore's local cache** (`terminate()` then `clearPersistence()`), so the previous user's documents and queued writes don't stay on the device.
5. **Clear Room**, including the sync status.
6. **Turn off the app lock** setting and return to sign-in with the back stack cleared.

Because `terminate()` invalidates the Firestore instance, data classes inject `Provider<FirebaseFirestore>` and call `get()` per operation.

## Verified on a device

The airplane-mode sequence from #87, run on a Pixel emulator (API 37):

<table>
  <tr>
    <td align="center"><img src="https://github.com/user-attachments/assets/d64a5fc0-9d49-4c96-8b33-37ea95721385" width="190"><br><sub>1. Create account</sub></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/60b02aa6-faa7-42f2-a8b0-6af2525a8adc" width="190"><br><sub>2. Offline banner</sub></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/d00baa7a-60de-4688-8a61-046442d6d96c" width="190"><br><sub>3. Saved in under 1 s</sub></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/989a9970-f5fa-47fa-9809-9a5b98b9b444" width="190"><br><sub>4. History offline</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/user-attachments/assets/127dc101-9301-4f97-adb6-5f0fa10037da" width="190"><br><sub>5. Reopened offline</sub></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/dc96ca17-9d4c-4c95-9a3a-331c7e78514c" width="190"><br><sub>6. Reconnected</sub></td>
    <td align="center"><img src="https://github.com/user-attachments/assets/326ca7d0-b1f4-43b3-a742-41a74cf2e913" width="190"><br><sub>7. Synced back after a fresh sign-in</sub></td>
    <td></td>
  </tr>
</table>

1. Register a new user; default accounts and categories are created.
2. Airplane mode on: the offline banner appears immediately.
3. Add an expense offline: it shows on the dashboard and in History in under a second.
4. Force-stop and reopen while still offline: the entry is still there (it is in Room).
5. Reconnect: the banner clears.
6. Sign out (which clears Room) and sign back in: the entry comes back from Firestore, proving it synced.

## Out of scope

Per-entry "not synced yet" markers, a retry UI for rejected writes, and a count of queued changes.
