# MayoMix API

**The backend powering MayoMix — a music discovery and social review platform.**

MayoMix is a music-focused social platform inspired by [Letterboxd](https://letterboxd.com/). It allows users to discover music, build curated taste lists, review albums, connect with other listeners, and explore what their connections are listening to.

This repository contains the FastAPI backend responsible for authentication, user management, music metadata integration, reviews, taste lists, connections, and activity feeds.

The frontend is maintained separately in [mayomix-f](https://github.com/ammarbhat/mayomix-f).

---

## Features

### Authentication and user management
- JWT-based authentication using OAuth2 password flow.
- Secure password hashing with Argon2.
- User registration, login, and account deletion.
- Profile editing and public user profiles.
- Username search.
- Password changes with current-password verification.
- Protected resources with authenticated user identification.

### Music discovery
- Search for albums, artists, and songs using the MusicBrainz API.
- Retrieve detailed album metadata.
- Fetch album tracklists and recording information.
- Album artwork integration through the Cover Art Archive.
- Album metadata caching to reduce unnecessary external requests.

### Reviews and ratings
- Album reviews with ratings from 1–10.
- Review descriptions up to 400 characters.
- One review per user per album.
- Review creation, editing, and deletion.
- Public user and album review collections.
- Top-rated album aggregation.

### Personal taste
- Curated ranked lists of albums, artists, songs, and genres.
- Ranked entries with individual categories.
- Liked music entries.
- Validation of ranking limits and duplicate entries.

### Social features
- Send and manage connection requests.
- Accept and remove connections.
- View pending and sent requests.
- Check connection status.
- Browse an activity feed containing reviews from connected users.

### Infrastructure and reliability
- SQLAlchemy 2.0 database models.
- Alembic database migrations.
- Docker-based deployment.
- Structured request logging.
- Request IDs for request tracing.
- Slow-request warnings.
- Global exception handling.
- Better Stack log integration.
- Database health checks.
- Pytest-based automated testing.

---

## Tech Stack

| Component | Technology |
|---|---|
| Backend framework | FastAPI |
| Language | Python 3.14+ |
| ORM | SQLAlchemy 2.0 |
| Database | PostgreSQL / SQLite |
| Migrations | Alembic |
| Validation | Pydantic |
| Authentication | JWT / OAuth2 |
| Password hashing | pwdlib / Argon2 |
| HTTP client | HTTPX |
| External music data | MusicBrainz |
| Album artwork | Cover Art Archive |
| Testing | Pytest |
| Package management | uv |
| Containerization | Docker |
| Logging | Python logging / Better Stack |

---

## Architecture

MayoMix follows a resource-oriented API architecture, with separate routers responsible for different application domains.

```text
mayomix/
│
├── alembic/
│   ├── versions/
│   └── env.py
│
├── docs/
│   ├── DEVNOTE.md
│   ├── PRIVACY_POLICY.md
│   └── TERMS_OF_SERVICE.md
│
├── src/
│   ├── routers/
│   │   ├── auth.py
│   │   ├── users.py
│   │   ├── music.py
│   │   ├── reviews.py
│   │   ├── taste.py
│   │   ├── connections.py
│   │   ├── activity.py
│   │   ├── health.py
│   │   └── docs.py
│   │
│   ├── config.py
│   ├── database.py
│   ├── dependencies.py
│   ├── logger.py
│   ├── models.py
│   ├── schemas.py
│   └── main.py
│
├── tests/
│
├── alembic.ini
├── Dockerfile
├── pyproject.toml
└── uv.lock
```

### Database design

The application separates user-owned data from externally sourced music metadata.

The main database entities include:

- **User:** Account information, credentials, profile details, and favorite genres.
- **Review:** Album ratings and written reviews associated with users.
- **TasteEntry:** Ranked music entries and liked items.
- **Connection:** User-to-user connection requests and accepted connections.
- **CachedEntity:** Cached album metadata indexed by MusicBrainz ID.

MusicBrainz identifiers (MBIDs) are used to reference external music entities rather than maintaining a complete local music catalog.

Database constraints enforce important application invariants, including unique usernames, unique emails, duplicate review prevention, and unique taste-list rankings.

---

## Key Engineering Decisions

### 1. Authentication and resource ownership

MayoMix uses OAuth2 password authentication with JWT access tokens.

Passwords are hashed using Argon2 through `pwdlib`.

Authenticated users are identified through the JWT bearer token. Protected endpoints derive the current user from the token rather than trusting user IDs supplied by the client.

The token subject contains the authenticated user's database ID.

### 2. SQLAlchemy 2.0

Database models use SQLAlchemy's modern declarative mapping style:

- `Mapped`
- `mapped_column`
- Declarative models
- `select()` statements

Database constraints are used as a second layer of protection beyond application-level validation.

### 3. External API integration

MusicBrainz provides the music metadata used throughout the application.

The backend integrates with:

- MusicBrainz for album, artist, and recording information.
- Cover Art Archive for album artwork.

External requests are performed using HTTPX.

MusicBrainz requests pass through a shared asynchronous semaphore and request pacing mechanism, which serializes outbound requests and maintains approximately one second between requests.

### 4. Metadata caching

Album metadata is cached in the database using its MusicBrainz ID as the cache key.

The cache has a 13-day time-to-live (TTL).

This reduces repeated metadata requests and provides a fallback to previously cached album information when upstream requests fail.

### 5. Database migrations

Alembic manages database schema changes.

Models are maintained separately from migration history, allowing schema changes to be reviewed and applied consistently across environments.

### 6. Request logging and observability

The application uses Python's standard logging infrastructure with a Better Stack integration.

HTTP middleware generates a unique UUID request ID for every request.

Request logs include:

- Request ID
- HTTP method
- Request path
- Response status code
- Processing time

Requests taking longer than four seconds are logged as warnings.

Database health failures are logged as errors.

Global exception handlers provide consistent responses for database integrity conflicts and unexpected server exceptions.

---

## Getting Started

### Prerequisites

- Python 3.14 or later
- [uv](https://docs.astral.sh/uv/)
- PostgreSQL or SQLite

### 1. Clone the repository

```bash
git clone https://github.com/ammarbhat/mayomix.git

cd mayomix
```

### 2. Install dependencies

```bash
uv sync
```

### 3. Configure environment variables

Create a `.env` file in the project root.

| Variable | Description |
|---|---|
| `DATABASE_URL` | SQLAlchemy database connection URL |
| `SECRET_KEY` | JWT signing secret |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Access token lifetime |
| `ALGORITHM` | JWT signing algorithm |
| `ORIGINS` | Allowed frontend origins |
| `MUSICBRAINZ_USER_AGENT` | MusicBrainz application identification |
| `BETTER_STACK_TOKEN` | Better Stack source token |
| `BETTER_STACK_HOST` | Better Stack ingestion host |

Example configuration:

```env
DATABASE_URL=sqlite:///./mayomix.db
SECRET_KEY=your-long-random-secret
ACCESS_TOKEN_EXPIRE_MINUTES=30
ALGORITHM=HS256
ORIGINS=http://localhost:5173
MUSICBRAINZ_USER_AGENT=MayoMix/1.0 (contact@example.com)
BETTER_STACK_TOKEN=your-token
BETTER_STACK_HOST=your-host
```

Replace the example values with your own credentials.

**Important:** The current configuration declares `ORIGINS` as a string and passes it directly to FastAPI's CORS middleware. For multiple origins, configure this setting and its parsing appropriately before deployment.

Never commit your `.env` file or expose your JWT signing secret.

### 4. Apply database migrations

```bash
uv run alembic upgrade head
```

This creates or upgrades the database schema to the latest migration.

### 5. Start the development server

```bash
uv run fastapi dev
```

The API will be available at:

```text
http://127.0.0.1:8000
```

### 6. Run tests

```bash
uv run pytest
```

---

## API Documentation

FastAPI provides interactive API documentation.

Once the server is running:

| Documentation | URL |
|---|---|
| Swagger UI | `/docs` |
| ReDoc | `/redoc` |
| OpenAPI schema | `/openapi.json` |

### API Resource Overview

| Resource | Base path | Responsibility |
|---|---|---|
| Authentication | `/token` | Login and token generation |
| Users | `/users` | Registration, profiles, search, and account management |
| Music search | `/search` | Album, artist, and song discovery |
| Albums | `/albums` | Album details and reviews |
| Reviews | `/users/me/reviews` | Review management |
| Taste | `/users/me/taste` | Personal music collections |
| Connections | `/connections` | Social connections and requests |
| Activity | `/activity` | Connection activity feed |
| Health | `/health` | Database connectivity |

For exact request bodies, response schemas, authentication requirements, and query parameters, refer to the generated OpenAPI documentation.

---

## Docker Deployment

MayoMix includes a Dockerfile for containerized deployment.

The image uses Python 3.14 slim, with uv for dependency installation.

The Docker build:

1. Installs the project dependencies using the committed lockfile.
2. Copies the application source, migrations, and documentation.
3. Creates a non-root application user.
4. Runs the application as that user.

On container startup, database migrations are applied before Uvicorn starts serving requests.

### Build the image

```bash
docker build -t mayomix-api .
```

### Run the container

```bash
docker run -p 10000:10000 \
  --env-file .env \
  mayomix-api
```

The container uses the `PORT` environment variable when provided, defaulting to port `10000`.

For production deployments, provide the environment variables through your hosting platform's secret/configuration management and use a persistent PostgreSQL database.

---

## Testing

The project uses pytest and FastAPI's testing utilities.

The test suite uses isolated database configuration and dependency overrides to avoid relying on the production database.

Run the full suite:

```bash
uv run pytest
```

---

## Current Limitations

Some areas remain under development:

- No email verification or password-reset workflow.
- No JWT refresh-token or server-side token-revocation mechanism.
- No profile-image upload service.
- MusicBrainz search results are largely returned in their upstream response format.
- Search results do not currently have a dedicated persistent cache.
- Pagination and empty-result response conventions are not fully standardized.
- Some legacy database queries still use SQLAlchemy's older query interface.
- External API integrations could benefit from broader failure and edge-case testing.

---

## Future Improvements

- Standardize API response structures.
- Improve pagination consistency.
- Expand integration and external-service failure tests.
- Improve caching behavior and cache invalidation.
- Continue migrating database queries to SQLAlchemy 2.0-style statements.
- Improve database error handling consistency.
- Expand security and authentication features.
- Improve observability and request tracing.

---

## Related Repository

**Frontend:** [ammarbhat/mayomix-f](https://github.com/ammarbhat/mayomix-f)

The frontend is built with React 19, Vite, and TanStack Query and communicates with this API.

---

## Credits

- [MusicBrainz](https://musicbrainz.org/) — Music metadata.
- [Cover Art Archive](https://coverartarchive.org/) — Album artwork.
- [FastAPI](https://fastapi.tiangolo.com/) — Backend framework.
- [SQLAlchemy](https://www.sqlalchemy.org/) — Database toolkit and ORM.

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.