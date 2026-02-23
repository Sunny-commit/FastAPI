# FastAPI - Asynchronous Web Framework Implementation

A comprehensive set of FastAPI projects demonstrating modern REST API development patterns, advanced features, and real-world applications using Python's high-performance async framework.

## Overview

This repository contains multiple FastAPI implementations showcasing production-grade API development. FastAPI combines high performance with easy development, including automatic interactive API documentation and full async/await support.

## Featured Projects

### 1. **Choose-Your-Own-Story Backend**
An interactive storytelling API that uses generative AI to create dynamic, branching narratives.

**Features:**
- Dynamic story generation with multiple paths
- User choice tracking and history
- AI-powered narrative branching
- Real-time story progression
- Character and setting persistence

## Key Features

### Core FastAPI Features
✅ **Async/Await Support** - Non-blocking I/O operations
✅ **Automatic API Documentation** - Swagger UI and ReDoc
✅ **Data Validation** - Pydantic models with JSON Schema
✅ **Type Hints** - Full Python type annotation support
✅ **Dependency Injection** - Modular and testable code
✅ **Security** - Built-in OAuth2, JWT support
✅ **CORS Handling** - Cross-origin request management
✅ **Error Handling** - Comprehensive exception handling

### Application Features
✅ **Story Generation** - AI-powered narrative creation
✅ **Choice Tracking** - User decision history
✅ **Session Management** - Multi-user story sessions
✅ **Endpoint Versioning** - API version management
✅ **Response Streaming** - Real-time data delivery
✅ **Request Validation** - Automatic input validation
✅ **Rate Limiting** - Request throttling
✅ **Logging** - Comprehensive application logging

## Technology Stack

### Core Framework
- **FastAPI 0.109+**: Modern async web framework
- **Python 3.8+**: Programming language
- **Uvicorn**: ASGI server for high performance

### Data & Validation
- **Pydantic 2.0+**: Data validation and serialization
- **SQLAlchemy**: Database ORM (optional)
- **Alembic**: Database migrations (optional)

### API Documentation
- **Swagger UI**: Interactive API documentation
- **ReDoc**: Alternative documentation
- **OpenAPI 3.0**: API specification

### AI Integration
- **LangChain**: LLM orchestration
- **OpenAI**: GPT models for story generation
- **Anthropic Claude**: Alternative LLM provider

### Utilities
- **Python-Dotenv**: Environment configuration
- **Requests**: HTTP client for external APIs
- **Pytest**: Testing framework
- **httpx**: Async HTTP client

## Project Structure

```
FastAPI/
├── choose-your-own-story/
│   ├── backend/
│   │   ├── app.py                 # Main FastAPI application
│   │   ├── main.py                # Entry point
│   │   ├── config.py              # Configuration management
│   │   ├── models/
│   │   │   ├── story.py          # Story data models
│   │   │   ├── choice.py         # Choice models
│   │   │   └── user.py           # User models
│   │   ├── schemas/
│   │   │   ├── story_schema.py   # Pydantic schemas
│   │   │   └── choice_schema.py  # Choice schemas
│   │   ├── routes/
│   │   │   ├── story.py          # Story endpoints
│   │   │   ├── choice.py         # Choice endpoints
│   │   │   ├── user.py           # User endpoints
│   │   │   └── health.py         # Health check
│   │   ├── services/
│   │   │   ├── story_service.py  # Story logic
│   │   │   ├── ai_service.py     # AI integration
│   │   │   └── user_service.py   # User management
│   │   ├── database/
│   │   │   ├── init.py           # DB initialization
│   │   │   ├── models.py         # SQLAlchemy models
│   │   │   └── session.py        # Session management
│   │   ├── utils/
│   │   │   ├── exceptions.py     # Custom exceptions
│   │   │   ├── logging.py        # Logging config
│   │   │   └── validators.py     # Custom validators
│   │   ├── middleware/
│   │   │   ├── logging.py        # Request/response logging
│   │   │   ├── error_handler.py  # Error middleware
│   │   │   └── auth.py           # Authentication
│   │   ├── tests/
│   │   │   ├── test_stories.py   # Story tests
│   │   │   ├── test_choices.py   # Choice tests
│   │   │   └── test_integration.py
│   │   ├── requirements.txt       # Dependencies
│   │   ├── .env.example          # Environment template
│   │   └── README.md             # Project documentation
│   └── frontend/ (Optional)
├── README.md
└── requirements.txt (Root-level dependencies)
```

## Installation & Setup

### Prerequisites
```
- Python 3.8+
- pip and virtualenv
- PostgreSQL (optional, SQLite for dev)
- Redis (optional, for caching)
```

### Setup Instructions

1. **Clone the Repository**
```bash
git clone https://github.com/Sunny-commit/FastAPI.git
cd FastAPI
```

2. **Create Virtual Environment**
```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
```

3. **Install Dependencies**
```bash
cd choose-your-own-story/backend
pip install -r requirements.txt
```

4. **Configure Environment Variables**

Create `.env` file:
```env
# Application
DEBUG=True
APP_NAME="Choose Your Own Story API"
APP_VERSION="1.0.0"

# Database
DATABASE_URL=sqlite:///./test.db
# Or for PostgreSQL:
# DATABASE_URL=postgresql://user:password@localhost/dbname

# API Keys
OPENAI_API_KEY=your_openai_key_here
LANGCHAIN_API_KEY=your_langchain_key_here

# Server
HOST=0.0.0.0
PORT=8000

# Security
SECRET_KEY=your-super-secret-key-change-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# CORS
CORS_ORIGINS=["http://localhost:3000","http://localhost:8080"]

# Logging
LOG_LEVEL=INFO
```

5. **Initialize Database**
```bash
python -m alembic upgrade head
# Or for SQLite (development):
python app.py --init-db
```

6. **Run Development Server**
```bash
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

Application opens at:
- API: `http://localhost:8000`
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## API Endpoints

### Story Endpoints

```http
# Create new story
POST /api/v1/stories
Content-Type: application/json

{
  "title": "The Adventure Begins",
  "initial_prompt": "You wake up in a mysterious forest...",
  "genre": "fantasy"
}

Response:
{
  "story_id": "uuid",
  "title": "The Adventure Begins",
  "current_scene": "Scene description...",
  "choices": [
    {"id": "1", "text": "Go left"},
    {"id": "2", "text": "Go right"}
  ]
}
```

```http
# Get story status
GET /api/v1/stories/{story_id}

# Make a choice in story
POST /api/v1/stories/{story_id}/choices/{choice_id}

# Get story history
GET /api/v1/stories/{story_id}/history

# List all user stories
GET /api/v1/stories/user/{user_id}
```

### User Endpoints

```http
# Register user
POST /api/v1/users/register
{
  "username": "user123",
  "email": "user@example.com",
  "password": "securepassword"
}

# Get user profile
GET /api/v1/users/{user_id}

# Update preferences
PUT /api/v1/users/{user_id}/preferences
```

### Health Check

```http
GET /api/v1/health

Response:
{
  "status": "healthy",
  "version": "1.0.0",
  "timestamp": "2026-02-23T12:00:00Z"
}
```

## Data Models

### Pydantic Schemas

```python
# Story Schema
class StoryCreate(BaseModel):
    title: str
    initial_prompt: str
    genre: str
    max_turns: Optional[int] = 50

class StoryResponse(BaseModel):
    story_id: str
    title: str
    current_scene: str
    turn_count: int
    choices: List[ChoiceResponse]
    created_at: datetime
    
    class Config:
        from_attributes = True

# Choice Schema
class ChoiceResponse(BaseModel):
    id: str
    text: str
    consequence: str

# User Schema
class UserCreate(BaseModel):
    username: str
    email: EmailStr
    password: str

class UserResponse(BaseModel):
    id: str
    username: str
    email: str
    created_at: datetime
```

## API Documentation Example

### Choose Your Own Story Flow

```
1. User Registration
   POST /api/v1/users/register
   
2. Create Story
   POST /api/v1/stories
   Returns: story_id, initial_scene, choices
   
3. Make Choice
   POST /api/v1/stories/{story_id}/choices/{choice_id}
   
4. Receive New Scene
   AI generates next scene based on choice
   New choices presented
   
5. Repeat Steps 3-4
   Continue story progression
   
6. End Story
   Story concludes or player exits
   Results saved to database
```

## Async/Await Implementation

### Async Endpoint Example

```python
from fastapi import FastAPI, BackgroundTasks
from sqlalchemy.ext.asyncio import AsyncSession

app = FastAPI()

@app.post("/api/v1/stories")
async def create_story(
    story: StoryCreate,
    db: AsyncSession = Depends(get_db),
    background_tasks: BackgroundTasks
):
    # Create story in database
    db_story = await db.execute(
        insert(Story).values(**story.dict())
    )
    
    # Generate initial scene asynchronously
    background_tasks.add_task(
        generate_initial_scene,
        db_story.story_id
    )
    
    return {"story_id": db_story.story_id, "status": "Creating..."}
```

## AI Integration

### LangChain Integration for Story Generation

```python
from langchain.llms import OpenAI
from langchain.chains import LLMChain
from langchain.prompts import PromptTemplate

class StoryGenerator:
    def __init__(self):
        self.llm = OpenAI(model_name="gpt-3.5-turbo")
        self.prompt = PromptTemplate(
            input_variables=["scene", "choice"],
            template="Continue the story: {scene}\nUser chose: {choice}"
        )
        self.chain = LLMChain(llm=self.llm, prompt=self.prompt)
    
    async def generate_next_scene(self, scene: str, choice: str):
        result = await self.chain.arun(scene=scene, choice=choice)
        return result
```

## Dependency Injection

### Custom Dependencies

```python
from fastapi import Depends, HTTPException, status
from sqlalchemy.ext.asyncio import AsyncSession

async def get_db() -> AsyncSession:
    async with SessionLocal() as session:
        try:
            yield session
        finally:
            await session.close()

async def get_current_user(
    token: str = Depends(oauth2_scheme)
) -> User:
    payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
    user_id = payload.get("sub")
    user = await get_user(user_id)
    if not user:
        raise HTTPException(status_code=401)
    return user

@app.post("/api/v1/stories")
async def create_story(
    story: StoryCreate,
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
):
    ...
```

## Error Handling

### Custom Exceptions

```python
from fastapi import HTTPException, status

class StoryNotFoundError(HTTPException):
    def __init__(self):
        super().__init__(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Story not found"
        )

class InvalidChoiceError(HTTPException):
    def __init__(self):
        super().__init__(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Invalid choice"
        )

# Usage
@app.get("/api/v1/stories/{story_id}")
async def get_story(story_id: str):
    story = await get_story_from_db(story_id)
    if not story:
        raise StoryNotFoundError()
    return story
```

## Testing

### Unit Tests with Pytest

```python
import pytest
from fastapi.testclient import TestClient

@pytest.fixture
def client():
    return TestClient(app)

def test_create_story(client):
    response = client.post(
        "/api/v1/stories",
        json={
            "title": "Test Story",
            "initial_prompt": "Once upon a time...",
            "genre": "fantasy"
        }
    )
    assert response.status_code == 201
    assert response.json()["title"] == "Test Story"

def test_get_nonexistent_story(client):
    response = client.get("/api/v1/stories/invalid-id")
    assert response.status_code == 404
```

Run tests:
```bash
pytest tests/ -v
pytest tests/ --cov=app  # With coverage
```

## Performance Optimization

### Caching with Redis

```python
from fastapi_cache2 import FastAPICache2
from fastapi_cache2.backends.redis import RedisBackend

@app.get("/api/v1/stories/{story_id}")
@cached(namespace="stories", expire=3600)
async def get_story(story_id: str):
    return await db.get_story(story_id)
```

### Database Query Optimization

```python
# Use SQLAlchemy selectinload for eager loading
from sqlalchemy.orm import selectinload

stmt = select(Story).options(
    selectinload(Story.choices),
    selectinload(Story.user)
)
```

### Pagination

```python
@app.get("/api/v1/stories/user/{user_id}")
async def list_user_stories(
    user_id: str,
    skip: int = 0,
    limit: int = 10
):
    stories = await db.query(Story)\
        .filter(Story.user_id == user_id)\
        .offset(skip)\
        .limit(limit)\
        .all()
    return stories
```

## Deployment

### Docker

```dockerfile
FROM python:3.11

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

Docker Compose:
```yaml
version: '3.8'
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql://user:password@db/fastapi_db
    depends_on:
      - db
      - redis
  
  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: password
      POSTGRES_DB: fastapi_db
  
  redis:
    image: redis:7
```

### Production Server (Gunicorn + Uvicorn)

```bash
pip install gunicorn
gunicorn -w 4 -k uvicorn.workers.UvicornWorker -b 0.0.0.0:8000 app:app
```

## Monitoring & Logging

### Structured Logging

```python
import logging
from logging.config import dictConfig

import logging

logging_config = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "default": {
            "format": "%(asctime)s - %(name)s - %(levelname)s - %(message)s",
        },
    },
    "handlers": {
        "default": {
            "formatter": "default",
            "class": "logging.StreamHandler",
            "stream": "ext://sys.stdout",
        },
    },
    "root": {
        "level": "INFO",
        "handlers": ["default"],
    },
}

dictConfig(logging_config)
logger = logging.getLogger(__name__)
```

## Security Best Practices

✅ **Authentication** - JWT tokens with expiration
✅ **Authorization** - Role-based access control
✅ **Input Validation** - Pydantic models
✅ **CORS** - Restricted origins
✅ **Rate Limiting** - Endpoint throttling
✅ **Secrets Management** - Environment variables
✅ **SQL Injection** - Parameterized queries
✅ **HTTPS** - TLS/SSL in production

## API Versioning

```python
# v1 routes
@app.get("/api/v1/stories")
async def list_stories_v1():
    ...

# v2 routes (when needed)
@app.get("/api/v2/stories")
async def list_stories_v2():
    ...
```

## Documentation Examples

### Swagger UI Customization

```python
app = FastAPI(
    title="Choose Your Own Story API",
    description="AI-powered interactive storytelling API",
    version="1.0.0",
    docs_url="/docs",
    redoc_url="/redoc"
)
```

## Contributing

1. Fork repository
2. Create feature branch
3. Write tests for new features
4. Ensure all tests pass
5. Submit pull request

## Future Enhancements

- [ ] Streaming responses for real-time updates
- [ ] WebSocket support for live narratives
- [ ] Multi-turn conversation memory
- [ ] Story branching analytics
- [ ] User preference learning
- [ ] Story export to multiple formats
- [ ] Community story sharing
- [ ] Advanced authentication (OAuth2)

## Troubleshooting

### Common Issues

**CORS Errors**
- Check CORS_ORIGINS in .env
- Verify frontend URL matches allowed origins

**Database Connection Failed**
- Verify DATABASE_URL is correct
- Check database service is running
- Review connection permissions

**API Documentation Not Loading**
- Ensure FastAPI is running
- Try clearing browser cache
- Check if docs_url is enabled

## License

MIT License - Free for educational and commercial use

## Author

Pateti Chandu (Sunny-commit)

## Support

- GitHub Issues for bug reports
- Discussions for feature requests
- Documentation wiki for examples

## Quick References

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Pydantic Documentation](https://docs.pydantic.dev/)
- [SQLAlchemy Documentation](https://docs.sqlalchemy.org/)
- [OpenAPI Specification](https://spec.openapis.org/)

---

**Building High-Performance APIs with FastAPI** ⚡🚀

Production-ready, type-safe, and documented APIs at your fingertips.
