# Collaboration Service Architecture

```
                         SESSION CREATION
                         ================

  +-----------+    SSE: MATCH_FOUND     +-----------+
  | Client A  |<------------------------| Matching  |
  +-----------+                         | Service   |
       |                                |  (Redis   |
       |                                |   Queue)  |
  +-----------+    SSE: MATCH_FOUND     |           |
  | Client B  |<------------------------+-----------+
  +-----------+
       |    |
       |    +------ WebSocket (ws://<host>/<sessionId>?token=<JWT>) ------+
       |                                                                  |
       +------ WebSocket (ws://<host>/<sessionId>?token=<JWT>) ----+     |
                                                                    |     |
                                                                    v     v
                                                          +-------------------+
                                                          |  Collaboration    |
                                                          |  Server (:1999)   |
                                                          |                   |
                                                          |  - Firebase JWT   |
                                                          |    verification   |
                                                          |  - Yjs Doc +      |
                                                          |    Awareness      |
                                                          |  - Session state  |
                                                          |    (max 2 users)  |
                                                          +--------+----------+
                                                                   |
                                                                   v
                                                          +-------------------+
                                                          |  Redis            |
                                                          |                   |
                                                          |  active_session:  |
                                                          |  <uid> -> roomId  |
                                                          |  (1hr TTL)        |
                                                          +-------------------+


                         REAL-TIME SESSION
                         =================

  +-----------+                              +-----------+
  | Client A  |  <-- Binary: Yjs Sync -->    | Client B  |
  | CodeMirror|  <-- JSON: chat,     -->     | CodeMirror|
  |           |       language change        |           |
  +-----------+                              +-----------+
       \                                         /
        \          +-------------------+        /
         +-------->| Collaboration     |<------+
                   | Server            |
                   |                   |
                   | Binary frames:    |
                   |   Yjs doc sync    |
                   |   Cursor awareness|
                   |                   |
                   | JSON frames:      |
                   |   join            |
                   |   chat            |
                   |   language-change |
                   |   end-session     |
                   +-------------------+


                         SESSION ENDING
                         ==============

  +-----------+   "end-session"    +-------------------+   "session-ended"   +-----------+
  | Client A  | -----------------> | Collaboration     | -----------------> | Client B  |
  +-----------+                    | Server            |                    +-----------+
                                   |                   |                         |
                                   | 1. Mark ended     |                         |
                                   | 2. Broadcast      |                         v
                                   | 3. Close conns    |                    Save attempt
                                   | 4. Destroy Yjs    |                    Redirect to
                                   | 5. Delete Redis   |                    /match
                                   |    session lock   |
                                   +-------------------+
```

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Real-time sync | **Yjs** (CRDT) + y-protocols |
| Transport | **WebSocket** (ws library) |
| Code editor | **CodeMirror 6** + y-codemirror.next |
| Auth | **Firebase Auth** (JWT verified via JWKS) |
| Session locking | **Redis** (active_session key with TTL) |
| Server runtime | **Node.js** + TypeScript |
| Client framework | **Next.js** (React) |
