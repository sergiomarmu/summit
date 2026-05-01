<div align="center">

# 🏔️ Summit

**A social network for mountain lovers.**
Share your peaks, routes, and adventures with the community.

![Status](https://img.shields.io/badge/status-in%20design-yellow)
![Platform](https://img.shields.io/badge/platform-Android-green)
![Backend](https://img.shields.io/badge/backend-Go-blue)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

</div>

---

## 📖 About

Summit is an open-source project built to **learn by doing**. The goal is to go through the full process of designing and building a real app — from system design decisions to actual implementation — covering both mobile and backend.

The app itself is a mountain-themed social network — think Twitter, but for hikers and alpinists. The domain is just the vehicle. The real focus is on understanding how to design scalable mobile systems, make architecture decisions, and build production-quality Android and backend code.

---

## ⚙️ Stack

| Layer | Technology |
|---|---|
| 📱 Android | Kotlin · Jetpack Compose · MVI |
| ⚙️ Backend | Go · REST API |
| 🗄️ Database | TBD |
| 🔐 Auth | TBD |

---

## 📁 Project structure

```
summit/
├── android/       # Android app (Kotlin + Compose)
├── backend/       # Go REST API
└── docs/          # Architecture decisions & diagrams
```

---

## 🧩 System Design

> Designed following a structured 5-step Mobile System Design framework.

---

### Step 1 — Define requirements

#### ✅ Functional requirements (v1)

| # | Feature |
|---|---------|
| 1 | User can see a list of posts (feed) |
| 2 | User can see the detail of a post |
| 3 | User can like posts — from both feed and detail screen |
| 4 | User can create posts with images |
| 5 | User can follow other users |
| 6 | User can view their own profile |
| 7 | User can register and log in |

#### 🔜 Out of scope (v2)

- Comments on posts
- Search users / mountains
- Push notifications
- Map & route tracking

#### 🛡️ Non-functional requirements

| Category | Requirement |
|---|---|
| **Offline support** | Users can browse the feed without connectivity |
| **Offline support** | Posts created offline are queued and synced when back online |
| **Performance** | Feed is paginated and images are cached |
| **Performance** | Images load lazily and progressively |
| **Reliability** | Offline-created posts are never lost — persistent queue until sync |
| **Battery & data** | Background sync is optimized to avoid battery drain |
| **Battery & data** | Images are compressed before upload |

---

### Step 2 — API contract

- **Protocol:** HTTP REST
- **Format:** JSON

#### Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v1/posts` | Get feed (paginated by cursor) |
| `GET` | `/v1/posts/{postId}` | Get post detail |
| `POST` | `/v1/posts` | Create a post |
| `POST` | `/v1/posts/{postId}/interactions` | Add interaction |
| `DELETE` | `/v1/posts/{postId}/interactions` | Remove interaction |
| `GET` | `/v1/users/{userId}` | Get user profile |
| `GET` | `/v1/users/me` | Get own profile |
| `POST` | `/v1/auth/register` | Register |
| `POST` | `/v1/auth/login` | Login |
| `POST` | `/v1/auth/refresh` | Refresh access token |

---

#### `GET /v1/posts` — Feed

> Cursor-based pagination. Pass `nextCursor` to load the next page.

<details>
<summary>Response</summary>

```json
{
  "posts": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "author": {
        "id": "user456",
        "username": "sergibcn",
        "avatarUrl": "https://cdn.summit.app/avatars/user456.jpg"
      },
      "content": "Reached the summit of Mont Blanc! 🏔️",
      "contentUrl": "https://cdn.summit.app/posts/img1.jpg",
      "likesCount": 42,
      "likedByMe": true,
      "location": "Pedraforca, Catalonia",
      "createdAt": "2026-05-01T10:00:00Z"
    }
  ],
  "nextCursor": "eyJpZCI6IjU1MGU4NDAwIn0=",
  "hasMore": true
}
```

</details>

---

#### `GET /v1/posts/{postId}` — Post detail

<details>
<summary>Response</summary>

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "author": {
    "id": "user456",
    "username": "sergibcn",
    "avatarUrl": "https://cdn.summit.app/avatars/user456.jpg"
  },
  "content": "Reached the summit of Mont Blanc! 🏔️",
  "contentUrl": "https://cdn.summit.app/posts/img1.jpg",
  "likesCount": 42,
  "likedByMe": true,
  "location": "Pedraforca, Catalonia",
  "createdAt": "2026-05-01T10:00:00Z"
}
```

</details>

---

#### `POST /v1/posts` — Create post

> The client generates the UUID before sending. This enables offline support — the post has an ID before it reaches the server.
> Images are uploaded to external storage (e.g. S3) first. Only the resulting `contentUrl` is sent here.

<details>
<summary>Request</summary>

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "content": "Reached the summit of Mont Blanc! 🏔️",
  "contentUrl": "https://cdn.summit.app/posts/img1.jpg",
  "location": "Pedraforca, Catalonia"
}
```

</details>

<details>
<summary>Response</summary>

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "author": {
    "id": "user456",
    "username": "sergibcn",
    "avatarUrl": "https://cdn.summit.app/avatars/user456.jpg"
  },
  "content": "Reached the summit of Mont Blanc! 🏔️",
  "contentUrl": "https://cdn.summit.app/posts/img1.jpg",
  "likesCount": 0,
  "likedByMe": false,
  "location": "Pedraforca, Catalonia",
  "createdAt": "2026-05-01T10:00:00Z"
}
```

</details>

---

#### `POST /v1/posts/{postId}/interactions` — Add interaction

<details>
<summary>Request</summary>

```json
{
  "id": "interaction-uuid",
  "type": "like"
}
```

</details>

<details>
<summary>Response</summary>

```json
{
  "likesCount": 43,
  "likedByMe": true
}
```

</details>

---

#### `DELETE /v1/posts/{postId}/interactions` — Remove interaction

<details>
<summary>Request</summary>

```json
{
  "id": "interaction-uuid",
  "type": "like"
}
```

</details>

<details>
<summary>Response</summary>

```json
{
  "likesCount": 42,
  "likedByMe": false
}
```

</details>

---

#### `GET /v1/users/{userId}` — User profile

<details>
<summary>Response</summary>

```json
{
  "id": "user456",
  "username": "sergibcn",
  "bio": "Weekend alpinist and peak bagger 🏔️",
  "avatarUrl": "https://cdn.summit.app/avatars/user456.jpg",
  "postsCount": 34
}
```

</details>

---

#### `GET /v1/users/me` — Own profile

> Same response as `GET /v1/users/{userId}`.

---

#### `POST /v1/auth/register` — Register

<details>
<summary>Request</summary>

```json
{
  "username": "sergibcn",
  "email": "sergi@summit.app",
  "password": "superSecurePassword"
}
```

</details>

<details>
<summary>Response</summary>

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "dGhpcyBpcyBhIHJlZnJlc2ggdG9rZW4...",
  "user": {
    "id": "user456",
    "username": "sergibcn",
    "email": "sergi@summit.app",
    "avatarUrl": null
  }
}
```

</details>

---

#### `POST /v1/auth/login` — Login

<details>
<summary>Request</summary>

```json
{
  "email": "sergi@summit.app",
  "password": "superSecurePassword"
}
```

</details>

<details>
<summary>Response</summary>

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "dGhpcyBpcyBhIHJlZnJlc2ggdG9rZW4...",
  "user": {
    "id": "user456",
    "username": "sergibcn",
    "email": "sergi@summit.app",
    "avatarUrl": "https://cdn.summit.app/avatars/user456.jpg"
  }
}
```

</details>

---

#### `POST /v1/auth/refresh` — Refresh access token

<details>
<summary>Request</summary>

```json
{
  "refreshToken": "dGhpcyBpcyBhIHJlZnJlc2ggdG9rZW4..."
}
```

</details>

<details>
<summary>Response</summary>

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "dGhpcyBpcyBhIHJlZnJlc2ggdG9rZW4..."
}
```

</details>

---

### Step 3 — System architecture

> 🚧 Work in progress

---

### Step 4 — Deep dive

> 🚧 Work in progress

---

### Step 5 — Decisions & tradeoffs

> 🚧 Work in progress

---

<div align="center">

🟡 **Currently in design phase**

</div>
