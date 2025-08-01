## 🗄️ Database Schema

### Entity-Relationship Diagram

\`\`\`mermaid title="LMS Database Schema" type="diagram"
erDiagram
    users {
        uuid id PK
        string email UK
        string full_name
        string avatar_url
        string role
        timestamp created_at
        timestamp updated_at
    }
    
    courses {
        uuid id PK
        string title
        text description
        string thumbnail_url
        decimal price
        string difficulty_level
        integer duration_hours
        uuid instructor_id FK
        boolean is_published
        timestamp created_at
        timestamp updated_at
    }
    
    enrollments {
        uuid id PK
        uuid user_id FK
        uuid course_id FK
        timestamp enrolled_at
        decimal progress_percentage
        boolean completed
        timestamp completed_at
    }
    
    lessons {
        uuid id PK
        uuid course_id FK
        string title
        text content
        string video_url
        integer order_index
        integer duration_minutes
        timestamp created_at
        timestamp updated_at
    }
    
    user_progress {
        uuid id PK
        uuid user_id FK
        uuid lesson_id FK
        boolean completed
        timestamp completed_at
        integer watch_time_seconds
    }
    
    categories {
        uuid id PK
        string name
        string slug UK
        text description
        string icon_url
        timestamp created_at
    }
    
    course_categories {
        uuid id PK
        uuid course_id FK
        uuid category_id FK
    }
    
    reviews {
        uuid id PK
        uuid user_id FK
        uuid course_id FK
        integer rating
        text comment
        timestamp created_at
        timestamp updated_at
    }
    
    certificates {
        uuid id PK
        uuid user_id FK
        uuid course_id FK
        string certificate_url
        timestamp issued_at
        string verification_code UK
    }
    
    %% Core Relationships
    users ||--o{ courses : "instructs"
    users ||--o{ enrollments : "enrolls"
    users ||--o{ user_progress : "tracks"
    users ||--o{ reviews : "writes"
    users ||--o{ certificates : "earns"
    
    courses ||--o{ enrollments : "has"
    courses ||--o{ lessons : "contains"
    courses ||--o{ course_categories : "belongs_to"
    courses ||--o{ reviews : "receives"
    courses ||--o{ certificates : "awards"
    
    categories ||--o{ course_categories : "includes"
    lessons ||--o{ user_progress : "tracks"
\`\`\`

### Core Entities

#### 👤 Users
- **Purpose**: Store user profiles and authentication data
- **Key Fields**: id, email, full_name, role (student/instructor/admin)
- **Relationships**: Can create courses, enroll in courses, track progress

#### 📚 Courses  
- **Purpose**: Store course information and metadata
- **Key Fields**: title, description, price, difficulty_level, instructor_id
- **Relationships**: Belongs to instructor, has enrollments and lessons

#### 📝 Enrollments
- **Purpose**: Track student-course relationships and progress
- **Key Fields**: user_id, course_id, progress_percentage, completed
- **Relationships**: Links users to courses they're enrolled in

#### 📖 Lessons
- **Purpose**: Individual content units within courses
- **Key Fields**: course_id, title, content, video_url, order_index
- **Relationships**: Belongs to course, tracks user progress

#### 📊 User Progress
- **Purpose**: Track completion status for individual lessons
- **Key Fields**: user_id, lesson_id, completed, watch_time_seconds
- **Relationships**: Links users to specific lesson completion data

### Database Features

- **Row Level Security (RLS)**: Comprehensive security policies
- **Referential Integrity**: Foreign key constraints and cascading deletes
- **Indexing Strategy**: Optimized indexes for query performance
- **Data Validation**: Check constraints and business rule enforcement
