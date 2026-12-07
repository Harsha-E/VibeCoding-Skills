---
name: prompt-enhancer
description: Transform brief development requests into clear, detailed requirements by analyzing project context. Present the enhanced requirements to the user for confirmation before implementation.
---

# Prompt Enhancer

Transform brief development requests into clear, detailed requirements by analyzing project context. Present the enhanced requirements to the user for confirmation before implementation.

## When to Use This Skill
Use this skill when:
- User provides a brief development request like "로그인 기능 만들어줘", "API 추가해줘"
- Request lacks specific implementation details
- User uploads project files or mentions "the project"
- Task requires understanding project architecture

## Core Workflow

### Step 1: Analyze Project Context
Check for uploaded files:
- `view /mnt/user-data/uploads` (or the equivalent local workspace files)

Gather key information:
- Project structure and organization
- Technology stack (package.json, pubspec.yaml, requirements.txt, etc.)
- Existing patterns (state management, API calls, routing)
- Code conventions (naming, file structure)
- Similar existing features

### Step 2: Extract Request Intent
From the user's brief request, identify:
- Feature type: New feature, bug fix, refactoring, API integration
- Scope: Single screen, full flow, backend + frontend
- Dependencies: Related features or systems

### Step 3: Build Enhanced Requirements
Create a structured requirement document with:

```markdown
# [기능명] 구현 요구사항

## 📋 프로젝트 컨텍스트
- Framework: [detected framework and version]
- Architecture: [detected pattern]
- State Management: [detected library]
- Key Libraries: [list relevant dependencies]

## 🎯 구현 범위
### 주요 기능
- [Main feature 1]
- [Main feature 2]
- [Main feature 3]

### 파일 구조
```
[Expected file structure based on project]
```

## 📝 상세 요구사항

### 1. [Layer/Component Name]
- **위치:** [File path]
- **목적:** [What it does]
- **구현 내용:**
  - [Specific requirement 1]
  - [Specific requirement 2]
- **기존 패턴 따르기:** [Reference to existing pattern]

### 2. [Next Layer/Component]
...

## ✅ 성공 기준
- [ ] [Acceptance criteria 1]
- [ ] [Acceptance criteria 2]
- [ ] [Acceptance criteria 3]
- [ ] 기존 코드 스타일 및 아키텍처 일관성 유지
- [ ] 모든 주요 기능에 대한 테스트 작성

## 🔍 확인 사항
- [Any questions or clarifications needed]
- [Assumptions made]

---
이 요구사항으로 진행할까요? 수정이 필요한 부분이 있다면 말씀해주세요.
```

### Step 4: Present to User
**Important:** After creating the enhanced requirements, present them to the user and ask for confirmation:

> 위 요구사항을 분석해서 정리했습니다. 
> 이대로 진행해도 될까요? 
> 수정하거나 추가할 내용이 있으면 말씀해주세요!

**Do NOT implement until the user confirms.** The goal is to clarify requirements first.

## Analysis Patterns by Stack

### Flutter Projects
**Detect:** `pubspec.yaml`, `lib/` directory

**Key context to gather:**
- State management (Riverpod, Bloc, Provider, GetX)
- Architecture (Clean Architecture, MVVM, MVC)
- Navigation (go_router, auto_route, Navigator)
- Network (Dio, http)
- Local storage (Hive, SharedPreferences, SQLite)

**Enhanced requirements should include:**
- **Presentation Layer:** Screens, State (StateNotifier/Bloc/Controller), reusable widgets
- **Domain Layer:** Entities, UseCases, Repository Interfaces
- **Data Layer:** Models (fromJson/toJson), Repository Implementation, DataSources
- **Navigation:** Routes and navigation method
- **성공 기준:** State management, widget styles, API error handling, loading states, widget tests.

### Next.js/React Projects
**Detect:** `package.json` with "next" or "react"

**Key context to gather:**
- Next.js version (App Router vs Pages Router)
- State management (Zustand, Redux, Context)
- Styling (Tailwind, CSS Modules, styled-components)
- API approach (Next.js API routes, external API)
- TypeScript usage

**Enhanced requirements should include:**
- **UI Components:** Paths, props interface, styling
- **State Management:** Store structure, actions
- **API Layer:** Endpoints, HTTP methods, TypeScript response types
- **Routing:** Route paths, dynamic segments
- **성공 기준:** TypeScript type safety, reusable components, responsive design, SEO optimization, unit/integration tests.

### Python (Django/FastAPI) Projects
**Detect:** `requirements.txt`, `manage.py`, `main.py`

**Key context to gather:**
- Framework (Django, FastAPI, Flask)
- ORM (SQLAlchemy, Django ORM, Tortoise)
- Authentication approach
- API documentation (OpenAPI/Swagger)

**Enhanced requirements should include:**
- **Models/Schema:** Fields, types, relationships
- **Views/Endpoints:** Routes, methods, request/response schemas
- **Business Logic:** Services, input validation
- **Database:** Migrations
- **성공 기준:** Automated API documentation, request validation, error handling with proper status codes, authentication applied, tests.

## Tips for Effective Enhancement

### Always Ask for Clarification
If the project context is unclear or insufficient:
> 프로젝트 파일을 업로드해주시면 더 정확한 요구사항을 만들 수 있습니다.
> 또는 다음 정보를 알려주세요:
> - 사용 중인 프레임워크
> - 상태 관리 라이브러리
> - 기존 프로젝트 구조

### Include Visual Examples
When helpful, mention existing screens/components:
- 기존 ProfileScreen과 유사한 레이아웃으로 구현
- AppBar 스타일 동일
- TextFormField 디자인 재사용
- PrimaryButton 컴포넌트 사용

### Highlight Dependencies
**🔗 연관 기능:**
- UserRepository: 사용자 정보 조회에 재사용
- TokenStorage: 기존 토큰 저장 로직 활용
- ErrorHandler: 공통 에러 처리 적용

### Reference Files
For detailed patterns:
- Enhancement patterns: `references/enhancement-patterns.md`
- Framework guides: `references/framework-guides.md`
