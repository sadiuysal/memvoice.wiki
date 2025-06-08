# Contribution Guide

Welcome to the MemVoice contribution guide! This comprehensive guide covers everything you need to know about contributing to the project, from setting up your development environment to submitting high-quality pull requests.

## 📜 Code of Conduct

This project adheres to a professional code of conduct. By participating, you agree to:
- Use welcoming and inclusive language
- Be respectful of differing viewpoints and experiences
- Accept constructive criticism gracefully
- Focus on what's best for the community
- Show empathy towards other community members

## 🚀 Getting Started

### Prerequisites
- **Node.js** 18+ and npm
- **Python** 3.11+
- **Git** for version control
- **Docker** (optional, for local development)
- **API Keys** for OpenAI, ElevenLabs, Pinecone, Zep

### Local Development Setup

#### 1. Fork and Clone
```bash
git clone https://github.com/your-username/memvoice.git
cd memvoice
```

#### 2. Environment Configuration
```bash
cp .env.example .env
# Edit .env with your API keys and configuration
```

#### 3. Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

#### 4. Frontend Setup
```bash
cd frontend
npm install
```

#### 5. Start Development Servers
```bash
# Terminal 1: Backend
cd backend && uvicorn src.main:app --reload

# Terminal 2: Frontend  
cd frontend && npm run dev
```

## 🔄 Development Workflow

### Branching Strategy
We use Git flow-based branching:
- **`main`** - Production-ready code
- **`develop`** - Integration branch for features
- **`feature/*`** - Feature development branches
- **`bugfix/*`** - Bug fix branches
- **`hotfix/*`** - Production hotfixes

### Creating a New Feature

#### 1. Create Feature Branch
```bash
git checkout develop
git pull origin develop
git checkout -b feature/your-feature-name
```

#### 2. Development Process
- Write tests for new functionality
- Follow coding standards (see below)
- Update documentation as needed
- Ensure all acceptance criteria are met

#### 3. Testing Your Changes
```bash
# Run all tests
npm run test:all

# Backend tests
cd backend && pytest

# Frontend tests
cd frontend && npm test

# E2E tests
npm run test:e2e
```

#### 4. Commit Your Changes
```bash
git add .
git commit -m "feat: add new feature description"
```

#### 5. Create Pull Request
```bash
git push origin feature/your-feature-name
# Create PR through GitHub interface
```

### Commit Message Convention
We follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `test`: Adding or updating tests
- `build`: Build system changes
- `ci`: CI configuration changes

**Examples:**
```
feat(voice): add real-time voice processing
fix(memory): resolve token optimization bug
docs(api): update authentication documentation
test(frontend): add voice interface unit tests
```

## 🎨 Coding Standards

### Python (Backend)

#### Tools & Configuration
- **Black** for code formatting
- **isort** for import sorting
- **flake8** for linting
- **mypy** for type checking
- **bandit** for security analysis

#### Running Quality Checks
```bash
cd backend
black .
isort .
flake8 .
mypy .
bandit -r . -x tests/
```

#### Style Guidelines
- Follow PEP 8 style guide
- Use type hints for all function signatures
- Write docstrings for classes and functions
- Prefer composition over inheritance
- Keep functions small and focused

#### Example Code
```python
from typing import Optional
from pydantic import BaseModel

class MemoryRequest(BaseModel):
    """Request model for memory operations."""
    
    content: str
    user_id: str
    session_id: Optional[str] = None
    
    def process_content(self) -> str:
        """Process and clean the content."""
        return self.content.strip().lower()
```

### TypeScript/JavaScript (Frontend)

#### Tools & Configuration
- **ESLint** for linting
- **Prettier** for code formatting
- **TypeScript** for type checking

#### Running Quality Checks
```bash
cd frontend
npm run lint
npm run lint:fix
npm run type-check
npm run format
```

#### Style Guidelines
- Use functional components with hooks
- Prefer named exports over default exports
- Use TypeScript interfaces for props and state
- Follow React best practices and patterns
- Keep components small and reusable

#### Example Code
```typescript
interface VoiceRecorderProps {
  onRecordingComplete: (audioBlob: Blob) => void;
  isRecording: boolean;
}

export const VoiceRecorder: React.FC<VoiceRecorderProps> = ({
  onRecordingComplete,
  isRecording,
}) => {
  const [mediaRecorder, setMediaRecorder] = useState<MediaRecorder | null>(null);
  
  const startRecording = useCallback(async () => {
    // Implementation
  }, []);
  
  return (
    <button onClick={startRecording} disabled={isRecording}>
      {isRecording ? 'Recording...' : 'Start Recording'}
    </button>
  );
};
```

## 🧪 Testing Guidelines

### Testing Strategy
We follow a testing pyramid approach:
- **Unit Tests (70%)** - Individual functions and components
- **Integration Tests (20%)** - Component interactions
- **End-to-End Tests (10%)** - Complete user workflows

### Backend Testing (pytest)

#### Test Structure
```
tests/
├── unit/           # Unit tests
├── integration/    # Integration tests  
├── fixtures/       # Test fixtures
└── conftest.py     # Pytest configuration
```

#### Running Tests
```bash
cd backend
pytest                     # All tests
pytest tests/unit/         # Unit tests only
pytest --cov=src          # With coverage
pytest -k "test_memory"    # Specific tests
```

#### Writing Tests
```python
import pytest
from src.services.memory import MemoryService

class TestMemoryService:
    def test_add_memory(self):
        # Arrange
        service = MemoryService()
        content = "Test memory content"
        
        # Act
        result = service.add_memory(content)
        
        # Assert
        assert result.success is True
        assert result.memory_id is not None
```

### Frontend Testing (Jest + React Testing Library)

#### Test Structure
```
tests/
├── unit/           # Component unit tests
├── integration/    # Integration tests
├── e2e/           # Playwright E2E tests
└── __mocks__/     # Mock implementations
```

#### Running Tests
```bash
cd frontend
npm test                    # All tests
npm run test:watch         # Watch mode
npm run test:coverage      # With coverage
npm run test:e2e          # E2E tests
```

#### Writing Tests
```typescript
import { render, screen } from '@testing-library/react';
import { VoiceInterface } from '@/components/VoiceInterface';

describe('VoiceInterface', () => {
  it('should render record button', () => {
    render(<VoiceInterface />);
    const recordButton = screen.getByRole('button', { name: /record/i });
    expect(recordButton).toBeInTheDocument();
  });
});
```

### Test Coverage Requirements
- **Minimum Coverage**: 80% for all new code
- **Critical Components**: 90%+ coverage required
- **Integration Tests**: Must cover all API endpoints
- **E2E Tests**: Must cover major user workflows

## 🔄 Pull Request Process

### Before Submitting
1. Create an issue first (unless trivial change)
2. Follow the branching strategy
3. Write tests for new functionality
4. Update documentation as needed
5. Run all tests and ensure they pass
6. Check code quality tools pass

### PR Description Template
Use our comprehensive template that includes:
- **Description** of changes
- **Type of change** (feature, bugfix, etc.)
- **Testing** completed
- **Screenshots** (if applicable)
- **Checklist** of requirements

### Review Process
1. **Automated Checks** must pass (CI/CD)
2. **Code Review** by maintainers
3. **Testing Verification** on review environment
4. **Approval** required before merge

### Merge Requirements Checklist
- [ ] All automated checks pass
- [ ] Code review approved
- [ ] Tests added for new functionality
- [ ] Documentation updated
- [ ] No merge conflicts
- [ ] Performance benchmarks met (if applicable)

## 📝 Issue Guidelines

### Issue Types
- **🐛 Bug Report** - Report a bug
- **✨ Feature Request** - Request a new feature
- **📋 Task** - Development task
- **🎯 Epic** - Large feature or initiative
- **📚 Documentation** - Documentation improvements

### Writing Good Issues

#### For Bug Reports
- Provide clear steps to reproduce
- Include expected vs actual behavior
- Add screenshots or error messages
- Specify environment details

#### For Feature Requests
- Describe the problem you're solving
- Explain the proposed solution
- Consider alternative approaches
- Define acceptance criteria

## 📚 Documentation Requirements

### Code Documentation
- **Python**: Docstrings for all classes and functions
- **TypeScript**: JSDoc comments for complex functions
- **API**: OpenAPI/Swagger specifications
- **Components**: Props and usage documentation

### Project Documentation
When contributing, update relevant documentation:
- **README.md** for setup changes
- **API docs** for new endpoints
- **Architecture docs** for system changes
- **User guides** for new features

## 🚀 Release Process

### Version Numbering
We follow [Semantic Versioning](https://semver.org/):
- **MAJOR**: Incompatible API changes
- **MINOR**: Backwards-compatible functionality
- **PATCH**: Backwards-compatible bug fixes

### Contributing to Releases
- Features go to `develop` branch
- Release branches created from `develop`
- Hotfixes go directly to `main`
- All changes require PR review

## 🆘 Getting Help

### Resources
1. **Documentation** in `/docs` directory
2. **GitHub Issues** for bug reports and features
3. **GitHub Discussions** for general questions
4. **Wiki** for comprehensive guides

### Contact
- **Issues**: [GitHub Issues](https://github.com/sadiuysal/memvoice/issues)
- **Discussions**: [GitHub Discussions](https://github.com/sadiuysal/memvoice/discussions)

## 🔗 Additional Resources

### Development Resources
- **[Development Plan](./Development-Plan)** - Project roadmap and phases
- **[Technical Architecture](./Architecture)** - System architecture details
- **[Project Management](./Project-Management)** - Workflow and issue tracking

### External Documentation
- **[Complete Contributing Guide](../blob/main/docs/CONTRIBUTING.md)** - Full contribution guidelines
- **[Project Summary](../blob/main/docs/COMPREHENSIVE_PROJECT_SUMMARY.md)** - Project status overview

---

Thank you for contributing to MemVoice! Your efforts help build a better voice AI platform for everyone. 🎉