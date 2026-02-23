# ⚡ FastAPI - Modern Async Web Framework

A **high-performance async web API** showcasing FastAPI's modern Python features including automatic API documentation, data validation, async/await, WebSockets, and production-grade deployment patterns for building scalable microservices.

## 🎯 Overview

This project demonstrates:
- ✅ Async/await design patterns
- ✅ Pydantic data validation
- ✅ Automatic OpenAPI documentation
- ✅ Dependency injection
- ✅ WebSocket real-time communication
- ✅ JWT authentication
- ✅ CORS & security middleware
- ✅ Background tasks
- ✅ Database integration (async SQLAlchemy)

## 🏗️ Architecture

### FastAPI Application Structure
```
fastapi_app/
├── main.py              # Application entry point
├── config.py            # Configuration
├── requirements.txt     # Dependencies
├── app/
│   ├── __init__.py
│   ├── models.py        # Pydantic models
│   ├── database.py      # Database setup
│   ├── dependencies.py  # Dependency injection
│   ├── routers/         # API routes
│   │   ├── users.py
│   │   ├── posts.py
│   │   └── health.py
│   ├── schemas/         # Request/Response schemas
│   │   ├── user.py
│   │   └── post.py
│   └── utils/           # Helper functions
│       └── security.py
├── tests/               # Unit & integration tests
└── docker-compose.yml   # Local development
```

### Tech Stack
| Component | Technology |
|-----------|-----------|
| **Framework** | FastAPI 0.95+ |
| **Server** | Uvicorn (async ASGI) |
| **Validation** | Pydantic v2 |
| **Database** | SQLAlchemy async, PostgreSQL |
| **Auth** | JWT, python-jose |
| **Documentation** | Swagger UI, ReDoc |
| **Testing** | pytest, Testclient |
| **Deployment** | Docker, Kubernetes |

## ⚙️ Core Components

### Application Setup

```python
# main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZIPMiddleware
from contextlib import asynccontextmanager
from app.database import engine, Base
from app.routers import users, posts, health
import logging

# Setup logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Lifespan context manager (startup/shutdown)
@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    logger.info("Starting up FastAPI application...")
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield
    # Shutdown
    logger.info("Shutting down...")
    await engine.dispose()

# Create FastAPI app with lifespan
app = FastAPI(
    title="FastAPI Application",
    description="High-performance async API",
    version="1.0.0",
    lifespan=lifespan
)

# Add middleware
app.add_middleware(GZIPMiddleware, minimum_size=1000)
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000", "https://example.com"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Include routers
app.include_router(health.router, tags=["Health"])
app.include_router(users.router, prefix="/api/v1/users", tags=["Users"])
app.include_router(posts.router, prefix="/api/v1/posts", tags=["Posts"])

@app.get("/", tags=["Root"])
async def root():
    """Root endpoint"""
    return {
        "message": "Welcome to FastAPI",
        "docs": "/docs",
        "redoc": "/redoc"
    }
```

### Configuration Management

```python
# config.py
from pydantic_settings import BaseSettings
from typing import Optional
import os

class Settings(BaseSettings):
    """Application configuration"""
    
    # API Configuration
    API_TITLE: str = "FastAPI App"
    API_VERSION: str = "1.0.0"
    DEBUG: bool = False
    
    # Database
    DATABASE_URL: str = os.getenv(
        "DATABASE_URL",
        "postgresql+asyncpg://user:password@localhost/fastapi_db"
    )
    
    # Security
    SECRET_KEY: str = os.getenv(
        "SECRET_KEY",
        "change-me-in-production"
    )
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    
    # CORS
    ALLOWED_ORIGINS: list[str] = [
        "http://localhost:3000",
        "http://localhost:8000",
    ]
    
    class Config:
        env_file = ".env"
        case_sensitive = True

# Global settings instance
settings = Settings()
```

## 📊 Data Validation with Pydantic

### Request & Response Models

```python
# app/schemas/user.py
from pydantic import BaseModel, EmailStr, Field
from typing import Optional
from datetime import datetime

class UserBase(BaseModel):
    """Base user schema"""
    username: str = Field(
        ...,
        min_length=3,
        max_length=50,
        description="Username (3-50 characters)"
    )
    email: EmailStr = Field(
        ...,
        description="Valid email address"
    )
    full_name: Optional[str] = Field(
        None,
        max_length=100,
        description="Full name"
    )

class UserCreate(UserBase):
    """User creation schema (with password)"""
    password: str = Field(
        ...,
        min_length=8,
        max_length=100,
        description="Password (min 8 characters)"
    )

class UserUpdate(BaseModel):
    """User update schema (all optional)"""
    email: Optional[EmailStr] = None
    full_name: Optional[str] = None

class UserResponse(UserBase):
    """User response schema"""
    id: int
    created_at: datetime
    is_active: bool
    
    class Config:
        # This tells Pydantic to serialize SQLAlchemy models
        from_attributes = True

class UserList(BaseModel):
    """Paginated user list"""
    items: list[UserResponse]
    total: int
    page: int
    pages: int
```

### Validation Examples

```python
# app/schemas/post.py
from pydantic import BaseModel, Field, field_validator
from typing import Optional
from datetime import datetime

class PostCreate(BaseModel):
    title: str = Field(
        ...,
        min_length=5,
        max_length=200,
        description="Post title"
    )
    content: str = Field(
        ...,
        min_length=10,
        description="Post content"
    )
    tags: Optional[list[str]] = Field(
        None,
        max_items=10,
        description="Post tags"
    )
    
    @field_validator('tags')
    @classmethod
    def validate_tags(cls, v):
        """Custom validator for tags"""
        if v:
            # Ensure tags are lowercase and unique
            return [tag.lower() for tag in set(v)]
        return v

class PostResponse(PostCreate):
    id: int
    author_id: int
    created_at: datetime
    updated_at: datetime
    
    class Config:
        from_attributes = True
```

## 🔌 API Routes

### RESTful Endpoints

```python
# app/routers/users.py
from fastapi import APIRouter, Depends, HTTPException, status, Query
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select
from app.database import get_session
from app.models import User
from app.schemas.user import (
    UserCreate, UserResponse, UserList, UserUpdate
)
from app.dependencies import get_current_user, hash_password
import logging

logger = logging.getLogger(__name__)
router = APIRouter()

@router.post(
    "",
    response_model=UserResponse,
    status_code=status.HTTP_201_CREATED,
    summary="Create new user"
)
async def create_user(
    user_create: UserCreate,
    session: AsyncSession = Depends(get_session)
):
    """
    Create a new user.
    
    - **username**: Unique username (3-50 chars)
    - **email**: Valid email address
    - **password**: Minimum 8 characters
    """
    
    # Check if user exists
    stmt = select(User).where(User.email == user_create.email)
    result = await session.execute(stmt)
    if result.scalar_one_or_none():
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Email already registered"
        )
    
    # Create new user
    user = User(
        username=user_create.username,
        email=user_create.email,
        password_hash=hash_password(user_create.password)
    )
    
    session.add(user)
    await session.commit()
    await session.refresh(user)
    
    logger.info(f"New user created: {user.username}")
    return user

@router.get(
    "",
    response_model=UserList,
    summary="List all users"
)
async def list_users(
    skip: int = Query(0, ge=0, description="Number to skip"),
    limit: int = Query(10, ge=1, le=100, description="Max items"),
    session: AsyncSession = Depends(get_session)
):
    """Get paginated list of users"""
    
    # Get total count
    count_stmt = select(User)
    result = await session.execute(count_stmt)
    total = len(result.scalars().all())
    
    # Get paginated results
    stmt = select(User).offset(skip).limit(limit)
    result = await session.execute(stmt)
    users = result.scalars().all()
    
    pages = (total + limit - 1) // limit  # Ceiling division
    
    return UserList(
        items=users,
        total=total,
        page=skip // limit + 1,
        pages=pages
    )

@router.get("/{user_id}", response_model=UserResponse)
async def get_user(
    user_id: int = Query(..., gt=0),
    session: AsyncSession = Depends(get_session)
):
    """Get specific user by ID"""
    stmt = select(User).where(User.id == user_id)
    result = await session.execute(stmt)
    user = result.scalar_one_or_none()
    
    if not user:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="User not found"
        )
    
    return user

@router.put("/{user_id}", response_model=UserResponse)
async def update_user(
    user_id: int,
    user_update: UserUpdate,
    current_user: User = Depends(get_current_user),
    session: AsyncSession = Depends(get_session)
):
    """Update user (must be authenticated)"""
    
    # Check authorization
    if current_user.id != user_id:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Not authorized to update this user"
        )
    
    # Find user
    stmt = select(User).where(User.id == user_id)
    result = await session.execute(stmt)
    user = result.scalar_one_or_none()
    
    if not user:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="User not found"
        )
    
    # Update fields
    if user_update.email:
        user.email = user_update.email
    if user_update.full_name:
        user.full_name = user_update.full_name
    
    await session.commit()
    await session.refresh(user)
    
    logger.info(f"User updated: {user.username}")
    return user
```

## 🔐 Authentication & Dependencies

### JWT Authentication

```python
# app/dependencies.py
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthenticationCredentials
from jose import JWTError, jwt
from datetime import datetime, timedelta, timezone
from passlib.context import CryptContext
from app.config import settings
from app.models import User
from app.database import get_session
import logging

logger = logging.getLogger(__name__)

# Password hashing
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(password: str) -> str:
    return pwd_context.hash(password)

def verify_password(plain_password: str, hashed: str) -> bool:
    return pwd_context.verify(plain_password, hashed)

def create_access_token(data: dict, expires_delta: timedelta = None) -> str:
    """Create JWT access token"""
    to_encode = data.copy()
    
    if expires_delta:
        expire = datetime.now(timezone.utc) + expires_delta
    else:
        expire = datetime.now(timezone.utc) + timedelta(
            minutes=settings.ACCESS_TOKEN_EXPIRE_MINUTES
        )
    
    to_encode.update({"exp": expire})
    encoded_jwt = jwt.encode(
        to_encode,
        settings.SECRET_KEY,
        algorithm=settings.ALGORITHM
    )
    
    return encoded_jwt

# HTTP Bearer security scheme
security = HTTPBearer()

async def get_current_user(
    credentials: HTTPAuthenticationCredentials = Depends(security),
    session: AsyncSession = Depends(get_session)
) -> User:
    """Dependency for getting current authenticated user"""
    
    token = credentials.credentials
    
    try:
        payload = jwt.decode(
            token,
            settings.SECRET_KEY,
            algorithms=[settings.ALGORITHM]
        )
        user_id: int = payload.get("sub")
        if user_id is None:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Invalid authentication credentials"
            )
    except JWTError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid token"
        )
    
    # Get user from database
    stmt = select(User).where(User.id == user_id)
    result = await session.execute(stmt)
    user = result.scalar_one_or_none()
    
    if user is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="User not found"
        )
    
    return user
```

## 🔌 WebSockets

### Real-time Communication

```python
# app/routers/websocket.py
from fastapi import APIRouter, WebSocket, WebSocketDisconnect
import json
import logging

logger = logging.getLogger(__name__)
router = APIRouter()

class ConnectionManager:
    """Manage WebSocket connections"""
    
    def __init__(self):
        self.active_connections: dict[str, list[WebSocket]] = {}
    
    async def connect(self, websocket: WebSocket, room_id: str):
        await websocket.accept()
        if room_id not in self.active_connections:
            self.active_connections[room_id] = []
        self.active_connections[room_id].append(websocket)
        logger.info(f"Client connected to room {room_id}")
    
    def disconnect(self, websocket: WebSocket, room_id: str):
        self.active_connections[room_id].remove(websocket)
        logger.info(f"Client disconnected from room {room_id}")
    
    async def broadcast(self, message: dict, room_id: str):
        """Send message to all clients in room"""
        for connection in self.active_connections.get(room_id, []):
            try:
                await connection.send_json(message)
            except Exception as e:
                logger.error(f"Error broadcasting: {e}")

manager = ConnectionManager()

@router.websocket("/ws/{room_id}")
async def websocket_endpoint(websocket: WebSocket, room_id: str):
    """WebSocket endpoint for real-time chat"""
    await manager.connect(websocket, room_id)
    
    try:
        while True:
            data = await websocket.receive_text()
            message = json.loads(data)
            
            # Broadcast to room
            await manager.broadcast({
                "type": "message",
                "data": message,
                "room_id": room_id
            }, room_id)
    
    except WebSocketDisconnect:
        manager.disconnect(websocket, room_id)
```

## 🚀 Testing

### Pytest Integration

```python
# tests/test_users.py
import pytest
from fastapi.testclient import TestClient
from main import app
from app.database import get_session
from app.models import User
from app.schemas.user import UserCreate

@pytest.fixture
def client():
    return TestClient(app)

@pytest.fixture
async def test_user(async_session):
    """Create test user"""
    user = User(
        username="testuser",
        email="test@example.com",
        password_hash="hashed_password"
    )
    async_session.add(user)
    await async_session.commit()
    return user

def test_create_user(client):
    """Test user creation"""
    response = client.post(
        "/api/v1/users",
        json={
            "username": "newuser",
            "email": "new@example.com",
            "password": "password123"
        }
    )
    assert response.status_code == 201
    assert response.json()["username"] == "newuser"

def test_get_user_not_found(client):
    """Test getting non-existent user"""
    response = client.get("/api/v1/users/9999")
    assert response.status_code == 404

def test_list_users(client):
    """Test user listing with pagination"""
    response = client.get(
        "/api/v1/users?skip=0&limit=10"
    )
    assert response.status_code == 200
    assert "items" in response.json()
```

## 🌟 Interview Talking Points

### Q: Why FastAPI over Flask/Django?
```
FastAPI Advantages:
✓ Async by default (non-blocking I/O)
✓ Built-in data validation (Pydantic)
✓ Automatic API documentation (Swagger, ReDoc)
✓ ~2-3x faster than Django
✓ Modern Python (dataclasses, type hints)
✓ Perfect for APIs and microservices
```

### Q: How to handle database transactions?
```python
# Async transaction context
async with engine.begin() as conn:
    result = await conn.execute(query)
    # Auto-commit on exit or rollback on error
```

## 🌟 Portfolio Value

✅ Modern async Python mastery
✅ High-performance API design
✅ Type safety with Pydantic
✅ JWT authentication patterns
✅ Real-time WebSocket capabilities
✅ Production-grade async database
✅ Automatic API documentation
✅ Cloud-native architecture

## 📄 License

MIT License - Educational Use

---

**Next Development**:
1. GraphQL integration
2. API rate limiting
3. Caching strategies
4. Message queue (RabbitMQ/Redis)
5. Kubernetes deployment
