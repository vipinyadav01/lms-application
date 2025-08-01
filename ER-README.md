# Complete LMS Database Schema

This document outlines the Entity-Relationship (ER) diagram for the Learning Management System (LMS) database schema. The diagram includes all entities and their relationships.

\`\`\`mermaid title="Complete LMS Database Schema" type="diagram"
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
    
    quizzes {
        uuid id PK
        uuid lesson_id FK
        string title
        text description
        integer passing_score
        integer time_limit_minutes
        timestamp created_at
        timestamp updated_at
    }
    
    quiz_questions {
        uuid id PK
        uuid quiz_id FK
        string question_text
        string question_type
        json options
        string correct_answer
        integer points
        integer order_index
    }
    
    quiz_attempts {
        uuid id PK
        uuid user_id FK
        uuid quiz_id FK
        json answers
        integer score
        boolean passed
        timestamp started_at
        timestamp completed_at
    }
    
    discussions {
        uuid id PK
        uuid course_id FK
        uuid user_id FK
        string title
        text content
        boolean is_pinned
        timestamp created_at
        timestamp updated_at
    }
    
    discussion_replies {
        uuid id PK
        uuid discussion_id FK
        uuid user_id FK
        text content
        timestamp created_at
        timestamp updated_at
    }
    
    notifications {
        uuid id PK
        uuid user_id FK
        string type
        string title
        text message
        json data
        boolean read
        timestamp created_at
    }
    
    %% Relationships
    users ||--o{ courses : "instructs"
    users ||--o{ enrollments : "enrolls"
    users ||--o{ user_progress : "tracks"
    users ||--o{ reviews : "writes"
    users ||--o{ certificates : "earns"
    users ||--o{ quiz_attempts : "attempts"
    users ||--o{ discussions : "creates"
    users ||--o{ discussion_replies : "replies"
    users ||--o{ notifications : "receives"
    
    courses ||--o{ enrollments : "has"
    courses ||--o{ lessons : "contains"
    courses ||--o{ course_categories : "belongs_to"
    courses ||--o{ reviews : "receives"
    courses ||--o{ certificates : "awards"
    courses ||--o{ discussions : "has"
    
    categories ||--o{ course_categories : "includes"
    
    lessons ||--o{ user_progress : "tracks"
    lessons ||--o{ quizzes : "contains"
    
    quizzes ||--o{ quiz_questions : "has"
    quizzes ||--o{ quiz_attempts : "attempted"
    
    quiz_questions ||--o{ quiz_attempts : "answered_in"
    
    discussions ||--o{ discussion_replies : "has"

