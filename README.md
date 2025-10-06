Metadata Catalog System

A comprehensive metadata extraction and catalog system that automatically processes datasets and documents, extracts both existing and AI-enhanced metadata, and provides intelligent search and discovery capabilities through a modern web interface.

Overview

This system provides:

Automated metadata extraction from datasets (CSV, JSON, Parquet, Excel) and documents (PDF, Word, Text, etc.)
AI-enhanced metadata using local LLM analysis for summaries, categorization, and insights
Intelligent search with both keyword and semantic search capabilities
Interactive dashboard built with Streamlit for easy metadata exploration
RESTful API for programmatic access and integration
Scalable architecture using Docker containers and microservices
Architecture

┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Streamlit UI  │    │   Catalog API    │    │  Metadata Store │
│     (GUI)       │◄──►│   (FastAPI)      │◄──►│  (PostgreSQL +  │
└─────────────────┘    └──────────────────┘    │   Elasticsearch)│
                                │               └─────────────────┘
                                ▼
                    ┌──────────────────────┐
                    │  Metadata Extractors │
                    ├──────────────────────┤
                    │ Dataset Extractor    │
                    │ (Pandas + AI)        │
                    ├──────────────────────┤
                    │ Document Extractor   │
                    │ (Apache Tika + AI)   │
                    └──────────────────────┘
Quick Start

Prerequisites

Windows 11

Windows 11 with WSL2 enabled
Docker Desktop for Windows (latest version)
Git for Windows
Python 3.11+
uv package manager (will be installed automatically)
8GB RAM minimum (16GB recommended)
20GB free disk space
Ubuntu Linux

Ubuntu 20.04+ (22.04 LTS recommended)
Docker Engine (will be installed automatically)
Git
Python 3.11+
uv package manager (will be installed automatically)
8GB RAM minimum (16GB recommended)
20GB free disk space
Installation

For Windows 11:

Clone the repository:

# Option 1: SSH (recommended if you have SSH keys set up)
git clone git@github.com:your-username/metadata-catalog-system.git

# Option 2: HTTPS with Personal Access Token
git clone https://github.com/your-username/metadata-catalog-system.git

# Option 3: GitHub CLI
gh repo clone your-username/metadata-catalog-system

cd metadata-catalog-system
Check system requirements:

chmod +x scripts/check-requirements.sh
./scripts/check-requirements.sh
Run the setup script (installs uv and dependencies):

chmod +x scripts/setup.sh
./scripts/setup.sh
Deploy the system:

chmod +x scripts/deploy.sh
./scripts/deploy.sh
For Ubuntu Linux:

Clone the repository:

# Option 1: SSH (recommended if you have SSH keys set up)
git clone git@github.com:your-username/metadata-catalog-system.git

# Option 2: HTTPS with Personal Access Token  
git clone https://github.com/your-username/metadata-catalog-system.git

# Option 3: GitHub CLI
gh repo clone your-username/metadata-catalog-system

cd metadata-catalog-system
Check system requirements:

chmod +x scripts/check-requirements-ubuntu.sh
./scripts/check-requirements-ubuntu.sh
Run the Ubuntu setup script:

chmod +x scripts/setup-ubuntu.sh
./scripts/setup-ubuntu.sh
Deploy the system:

chmod +x scripts/deploy-ubuntu.sh
./scripts/deploy-ubuntu.sh
Note: If you see Docker permission warnings, logout and login again, or run:

newgrp docker
Access Applications (Both Platforms):

Web Interface: http://localhost:8501
API Documentation: http://localhost:8000/docs
API Health Check: http://localhost:8000/health
First Steps

Upload sample data:

Navigate to the "Upload Files" tab in the web interface
Upload the sample files from data/samples/
Monitor processing in the task status
Explore the catalog:

Use the "Search & Discovery" tab to find metadata
Try searches like "sales", "product", or "CSV"
Use semantic search for AI-powered results
View analytics:

Check the "Dashboard" for system overview
Review data quality metrics
Explore file format distributions
🔧 Development Setup with uv

Prerequisites for Development

Windows 11:

# Check Python version (3.11+ required)
python --version

# uv will be installed automatically by setup.sh
# Or install manually:
curl -LsSf https://astral.sh/uv/install.sh | sh
Ubuntu:

# Check Python version (3.11+ required)
python3 --version

# Install system dependencies
sudo apt update
sudo apt install -y python3.11 python3.11-venv build-essential curl

# uv will be installed automatically by setup-ubuntu.sh
# Or install manually:
curl -LsSf https://astral.sh/uv/install.sh | sh
Development Commands with uv (Both Platforms)

# Install all dependencies
uv sync --dev

# Install dependencies for a specific service
cd services/catalog-api
uv sync --dev

# Add a new dependency
uv add fastapi

# Add a development dependency
uv add --dev pytest

# Remove a dependency
uv remove requests

# Update dependencies
uv sync --upgrade

# Run commands in the uv environment
uv run pytest
uv run black services/
uv run streamlit run services/streamlit-ui/app.py
Running Tests with uv

Windows:

# Run all tests
./scripts/test.sh

# Or run specific test categories with uv
uv run pytest tests/unit/ -v
uv run pytest tests/integration/ -v

# Run with coverage
uv run pytest --cov=services tests/
Ubuntu:

# Run all tests (can reuse Windows test script)
./scripts/test.sh

# Or create Ubuntu-specific test script if needed
./scripts/test-ubuntu.sh

# Or run specific test categories with uv
uv run pytest tests/unit/ -v
uv run pytest tests/integration/ -v

# Run with coverage
uv run pytest --cov=services tests/
Code Quality with uv (Both Platforms)

# Format code
uv run black services/

# Lint code
uv run flake8 services/

# Type checking
uv run mypy services/catalog-api/app/

# Security check
uv run bandit -r services/
uv run safety check

# Run all quality checks
uv run pre-commit run --all-files
Features

Metadata Extraction

Dataset Metadata

File Properties: Size, format, creation/modification dates
Schema Analysis: Column types, relationships, constraints
Data Quality: Completeness, accuracy, consistency scores
Statistical Profiling: Min/max, distributions, correlations
AI Enhancement: Semantic labeling, use case suggestions, privacy classification
Document Metadata

File Properties: Size, format, author, creation date
Content Analysis: Page count, word count, language detection
Structure Detection: Tables, images, headers, links
AI Enhancement: Topic extraction, entity recognition, sentiment analysis
Search and Discovery

Full-text Search: Search across all metadata fields
Semantic Search: AI-powered similarity matching
Faceted Filtering: Filter by type, format, date, quality score
Advanced Queries: Boolean operators, field-specific searches
Similarity Recommendations: Find related items
User Interface

Dashboard: System overview, statistics, recent activity
Search Interface: Advanced search with filters and facets
Upload Manager: Drag-and-drop file uploads with progress tracking
Analytics Views: Data quality dashboards, usage statistics
Administration: System health, configuration, maintenance
API Capabilities

RESTful API: Full CRUD operations for metadata
Async Processing: Background tasks for large file processing
Batch Operations: Process entire directories
Webhook Support: Integration with external systems
OpenAPI Documentation: Interactive API documentation
System Components

Core Services

Service	Description	Technology
Catalog API	Main API server and business logic	FastAPI, SQLAlchemy
Dataset Extractor	Processes CSV, JSON, Parquet, Excel files	Pandas, ydata-profiling
Document Extractor	Processes PDF, Word, text documents	Apache Tika, spaCy
Streamlit UI	Web interface for users	Streamlit, Plotly
Celery Workers	Background task processing	Celery, Redis
Data Storage

Component	Purpose	Technology
PostgreSQL	Structured metadata storage	PostgreSQL 15
Elasticsearch	Full-text search and analytics	Elasticsearch 8.11
Redis	Caching and task queue	Redis 7
Ollama	Local LLM inference	Ollama (Llama2/Mistral)
AI/ML Components

Local LLM: Ollama with Llama2 for text analysis
Embeddings: Sentence Transformers for semantic search
NLP Processing: spaCy for entity extraction
Data Profiling: ydata-profiling for automated dataset analysis
Package Management with uv

Fast Installation: uv is 10-100x faster than pip
Better Resolution: Advanced dependency resolution
Lock Files: Reproducible builds with uv.lock
Virtual Environments: Automatic virtual environment management
Cross-platform: Works on Windows, macOS, and Linux
Project Structure

metadata-catalog-system/
├── docker-compose.yml              # Docker orchestration
├── .env.example                    # Environment template
├── pyproject.toml                  # Root project configuration (uv)
├── uv.lock                        # Root lock file
├── README.md                       # This file
├── .github/
│   └── workflows/
│       └── ci.yml                  # CI/CD pipeline with uv
├── services/
│   ├── catalog-api/                # Main API service
│   │   ├── Dockerfile             # Updated for uv
│   │   ├── pyproject.toml         # Service dependencies
│   │   ├── uv.lock               # Service lock file
│   │   ├── app/
│   │   │   ├── main.py            # FastAPI application
│   │   │   ├── models/            # Pydantic models
│   │   │   ├── routers/           # API routes
│   │   │   └── services/          # Business logic
│   ├── dataset-extractor/          # Dataset processing
│   │   ├── Dockerfile             # Updated for uv
│   │   ├── pyproject.toml         # Service dependencies
│   │   ├── uv.lock               # Service lock file
│   │   ├── extractor/
│   │   │   ├── main.py            # Dataset processor
│   │   │   ├── ai_enhancer.py     # AI metadata enhancement
│   │   │   └── quality_analyzer.py # Data quality analysis
│   ├── document-extractor/         # Document processing
│   │   ├── Dockerfile             # Updated for uv
│   │   ├── pyproject.toml         # Service dependencies
│   │   ├── uv.lock               # Service lock file
│   │   ├── extractor/
│   │   │   ├── main.py            # Document processor
│   │   │   └── ai_enhancer.py     # AI metadata enhancement
│   └── streamlit-ui/               # Web interface
│       ├── Dockerfile             # Updated for uv
│       ├── pyproject.toml         # Service dependencies
│       ├── uv.lock               # Service lock file
│       ├── app.py                 # Main Streamlit app
│       └── pages/                 # Additional pages
├── tests/
│   ├── unit/                      # Unit tests
│   ├── integration/               # Integration tests
│   └── conftest.py               # Test configuration
├── scripts/
│   ├── setup.sh                  # Windows setup with uv
│   ├── setup-ubuntu.sh           # Ubuntu setup with uv
│   ├── check-requirements.sh     # Windows requirements checker
│   ├── check-requirements-ubuntu.sh # Ubuntu requirements checker
│   ├── test.sh                   # Test runner (both platforms)
│   ├── deploy.sh                 # Windows deployment
│   └── deploy-ubuntu.sh          # Ubuntu deployment
├── data/
│   ├── samples/                  # Sample data files
│   ├── datasets/                 # Dataset storage
│   └── documents/                # Document storage
└── docs/
    ├── api.md                    # API documentation
    ├── deployment.md             # Deployment guide
    └── user-guide.md            # User manual
uv Package Manager Benefits

Why uv?

Speed: 10-100x faster than pip for dependency resolution and installation
Reliability: Better dependency resolution algorithm prevents conflicts
Reproducibility: Lock files ensure consistent builds across environments
Modern: Written in Rust, actively maintained by Astral
Compatibility: Drop-in replacement for pip with better UX
uv Commands Reference

# Project management
uv init                    # Initialize new project
uv sync                    # Install dependencies from lock file
uv sync --dev             # Install with dev dependencies
uv sync --upgrade         # Update dependencies

# Dependency management
uv add <package>          # Add dependency
uv add --dev <package>    # Add dev dependency
uv remove <package>       # Remove dependency
uv tree                   # Show dependency tree
uv lock                   # Update lock file

# Environment management
uv run <command>          # Run command in project environment
uv python install 3.11   # Install Python version
uv venv                   # Create virtual environment

# Tool management
uv tool install <tool>    # Install CLI tool
uv tool run <tool>        # Run tool without installing
CI/CD Pipeline with uv

GitHub Actions Integration

The CI/CD pipeline is updated to use uv for faster builds:

- name: Install uv
  uses: astral-sh/setup-uv@v2
  with:
    version: "latest"
    enable-cache: true

- name: Install dependencies
  run: uv sync --all-extras --dev
Benefits in CI/CD

Faster builds: Reduced CI time from dependency caching
Consistent environments: Lock files ensure reproducible builds
Better error handling: Clear error messages for dependency conflicts
Parallel installation: uv can install dependencies concurrently
Configuration

Environment Variables

Variable	Description	Default
POSTGRES_PASSWORD	Database password	catalog_password
API_SECRET_KEY	API encryption key	Auto-generated
CATALOG_API_URL	API base URL	http://localhost:8000
OLLAMA_URL	LLM service URL	http://localhost:11434
REDIS_URL	Redis connection URL	redis://localhost:6379
ELASTICSEARCH_URL	Search service URL	http://localhost:9200
ENVIRONMENT	Deployment environment	development
DEBUG	Enable debug mode	true
LOG_LEVEL	Logging level	INFO
UV_CACHE_DIR	uv cache directory	.uv-cache
UV_PYTHON_PREFERENCE	Python preference	only-managed
File Formats Supported

Datasets

CSV: Comma-separated values with auto-detection
JSON: JavaScript Object Notation arrays/objects
Parquet: Apache Parquet columnar format
Excel: .xlsx and .xls spreadsheets
TSV: Tab-separated values
SQLite: SQLite database files
Documents

PDF: Portable Document Format
Word: .docx and .doc Microsoft Word
Text: Plain text files (.txt, .md)
HTML: Web pages and HTML documents
RTF: Rich Text Format
ODT: OpenDocument Text
Troubleshooting

Common Issues

uv Installation Issues

# Reinstall uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows: Add to PATH
export PATH="$HOME/.cargo/bin:$PATH"

# Ubuntu: Add to shell profile
echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Verify installation
uv --version
Dependency Conflicts

# Clear cache and reinstall
rm -rf .uv-cache/
uv sync --refresh

# Check for conflicts
uv tree --show-incompatible
Services Won't Start

Windows:

# Check Docker status
docker info

# Check service logs
docker-compose logs -f [service-name]

# Restart services
docker-compose restart
Ubuntu:

# Check Docker status
sudo systemctl status docker

# Start Docker if not running
sudo systemctl start docker

# Check service logs
docker-compose logs -f [service-name]
# Or if user not in docker group:
sudo docker-compose logs -f [service-name]

# Restart services
docker-compose restart
Docker Permission Issues (Ubuntu)

# Add user to docker group
sudo usermod -aG docker $USER

# Apply group changes
newgrp docker

# Or logout and login again

# Verify group membership
groups | grep docker
Lock File Issues

# Regenerate lock files
rm uv.lock
uv lock

# For services
cd services/catalog-api
rm uv.lock
uv lock
Port Conflicts

Windows:

# Check port usage
netstat -an | findstr :8501

# Stop conflicting services
# Or change ports in docker-compose.yml
Ubuntu:

# Check port usage
ss -tuln | grep :8501

# Find process using port
sudo lsof -i :8501

# Kill process if needed
sudo kill -9 <PID>
Memory Issues

Windows:

# Increase Docker memory allocation
# Docker Desktop → Settings → Resources → Memory
Ubuntu:

# Check memory usage
free -h

# Check swap
swapon --show

# Add swap if needed (Ubuntu)
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
Platform-Specific Issues

Windows/WSL2 Issues

WSL2 not enabled: Run wsl --install as administrator
Docker Desktop not starting: Check Hyper-V is enabled
Path issues: Use forward slashes in paths
Line endings: Set git config --global core.autocrlf true
Ubuntu Issues

Python version conflicts: Use update-alternatives to manage Python versions
Docker installation: Follow Ubuntu-specific Docker installation guide
Systemd services: Use systemctl commands for service management
Firewall: Configure UFW for production deployments
Getting Help

Windows:

Check Logs: docker-compose logs -f
Health Check: Visit http://localhost:8000/health
System Status: docker-compose ps
Windows Event Viewer: Check for Docker Desktop issues
WSL Status: wsl --status
Ubuntu:

Check Logs: docker-compose logs -f or sudo docker-compose logs -f
Health Check: Visit http://localhost:8000/health
System Status: docker-compose ps or sudo docker-compose ps
System Logs: sudo journalctl -xeu docker
Service Status: sudo systemctl status docker
Both Platforms:

uv Documentation: https://docs.astral.sh/uv/
GitHub Issues: Report bugs and feature requests
Documentation: Check docs/ directory
Contributing

Development Workflow with uv

Fork the repository

Create a feature branch: git checkout -b feature-name

Set up development environment:

Windows:

uv sync --dev
uv run pre-commit install
Ubuntu:

uv sync --dev
uv run pre-commit install
# Ensure Docker permissions
sudo usermod -aG docker $USER
newgrp docker
Make changes and add tests

Run quality checks:

uv run black services/
uv run flake8 services/
uv run pytest
Update dependencies if needed: uv lock

Commit changes: Use conventional commit format

Push and create PR

Contribution Guidelines

Code Style: Follow Black formatting and PEP 8
Testing: Add tests for new features
Documentation: Update docs for user-facing changes
Security: Follow security best practices
Performance: Consider performance implications
Dependencies: Use uv for all dependency management
Platform Support: Test on both Windows and Ubuntu when possible
Development Environment

Windows:

# Install development dependencies
uv sync --dev

# Set up pre-commit hooks
uv run pre-commit install

# Run in development mode
docker-compose -f docker-compose.dev.yml up

# Add new dependencies
uv add --dev pytest-mock

# Run development server with auto-reload
uv run uvicorn app.main:app --reload
Ubuntu:

# Install development dependencies
uv sync --dev

# Set up pre-commit hooks
uv run pre-commit install

# Run in development mode (handle Docker permissions)
docker-compose -f docker-compose.dev.yml up
# Or: sudo docker-compose -f docker-compose.dev.yml up

# Add new dependencies
uv add --dev pytest-mock

# Run development server with auto-reload
uv run uvicorn app.main:app --reload
📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

Acknowledgments

uv package manager by Astral for fast Python package management
Apache Tika for document processing
Ollama for local LLM inference
FastAPI for the robust API framework
Streamlit for the intuitive web interface
Elasticsearch for powerful search capabilities
PostgreSQL for reliable data storage
📞 Support

For support and questions:

Documentation: Check the docs/ directory
Issues: GitHub Issues for bug reports
Discussions: GitHub Discussions for questions
uv Documentation: https://docs.astral.sh/uv/
Email: [your-email@domain.com]
Built with and uv for efficient metadata management

Deploy the system:

chmod +x scripts/deploy.sh
./scripts/deploy.sh
Access the applications:

Web Interface: http://localhost:8501
API Documentation: http://localhost:8000/docs
API Health Check: http://localhost:8000/health
First Steps

Upload sample data:

Navigate to the "Upload Files" tab in the web interface
Upload the sample files from data/samples/
Monitor processing in the task status
Explore the catalog:

Use the "Search & Discovery" tab to find metadata
Try searches like "sales", "product", or "CSV"
Use semantic search for AI-powered results
View analytics:

Check the "Dashboard" for system overview
Review data quality metrics
Explore file format distributions
Development Setup

Prerequisites for Development

# Install Python 3.11+
python --version

# Install development dependencies
pip install -r requirements-dev.txt

# Install pre-commit hooks
pre-commit install
Running Tests

# Run all tests
./scripts/test.sh

# Run specific test categories
python -m pytest tests/unit/ -v
python -m pytest tests/integration/ -v

# Run with coverage
python -m pytest --cov=services tests/
Code Quality

# Format code
black services/

# Lint code
flake8 services/

# Type checking
mypy services/catalog-api/app/

# Security check
bandit -r services/
safety check
Features

Metadata Extraction

Dataset Metadata

File Properties: Size, format, creation/modification dates
Schema Analysis: Column types, relationships, constraints
Data Quality: Completeness, accuracy, consistency scores
Statistical Profiling: Min/max, distributions, correlations
AI Enhancement: Semantic labeling, use case suggestions, privacy classification
Document Metadata

File Properties: Size, format, author, creation date
Content Analysis: Page count, word count, language detection
Structure Detection: Tables, images, headers, links
AI Enhancement: Topic extraction, entity recognition, sentiment analysis
Search and Discovery

Full-text Search: Search across all metadata fields
Semantic Search: AI-powered similarity matching
Faceted Filtering: Filter by type, format, date, quality score
Advanced Queries: Boolean operators, field-specific searches
Similarity Recommendations: Find related items
User Interface

Dashboard: System overview, statistics, recent activity
Search Interface: Advanced search with filters and facets
Upload Manager: Drag-and-drop file uploads with progress tracking
Analytics Views: Data quality dashboards, usage statistics
Administration: System health, configuration, maintenance
API Capabilities

RESTful API: Full CRUD operations for metadata
Async Processing: Background tasks for large file processing
Batch Operations: Process entire directories
Webhook Support: Integration with external systems
OpenAPI Documentation: Interactive API documentation
System Components

Core Services

Service	Description	Technology
Catalog API	Main API server and business logic	FastAPI, SQLAlchemy
Dataset Extractor	Processes CSV, JSON, Parquet, Excel files	Pandas, ydata-profiling
Document Extractor	Processes PDF, Word, text documents	Apache Tika, spaCy
Streamlit UI	Web interface for users	Streamlit, Plotly
Celery Workers	Background task processing	Celery, Redis
Data Storage

Component	Purpose	Technology
PostgreSQL	Structured metadata storage	PostgreSQL 15
Elasticsearch	Full-text search and analytics	Elasticsearch 8.11
Redis	Caching and task queue	Redis 7
Ollama	Local LLM inference	Ollama (Llama2/Mistral)
AI/ML Components

Local LLM: Ollama with Llama2 for text analysis
Embeddings: Sentence Transformers for semantic search
NLP Processing: spaCy for entity extraction
Data Profiling: ydata-profiling for automated dataset analysis
Project Structure

metadata-catalog-system/
├── docker-compose.yml              # Docker orchestration
├── .env.example                    # Environment template
├── README.md                       # This file
├── .github/
│   └── workflows/
│       └── ci.yml                  # CI/CD pipeline
├── services/
│   ├── catalog-api/                # Main API service
│   │   ├── Dockerfile
│   │   ├── app/
│   │   │   ├── main.py            # FastAPI application
│   │   │   ├── models/            # Pydantic models
│   │   │   ├── routers/           # API routes
│   │   │   └── services/          # Business logic
│   │   └── requirements.txt
│   ├── dataset-extractor/          # Dataset processing
│   │   ├── Dockerfile
│   │   ├── extractor/
│   │   │   ├── main.py            # Dataset processor
│   │   │   ├── ai_enhancer.py     # AI metadata enhancement
│   │   │   └── quality_analyzer.py # Data quality analysis
│   │   └── requirements.txt
│   ├── document-extractor/         # Document processing
│   │   ├── Dockerfile
│   │   ├── extractor/
│   │   │   ├── main.py            # Document processor
│   │   │   └── ai_enhancer.py     # AI metadata enhancement
│   │   └── requirements.txt
│   └── streamlit-ui/               # Web interface
│       ├── Dockerfile
│       ├── app.py                 # Main Streamlit app
│       ├── pages/                 # Additional pages
│       └── requirements.txt
├── tests/
│   ├── unit/                      # Unit tests
│   ├── integration/               # Integration tests
│   └── conftest.py               # Test configuration
├── scripts/
│   ├── setup.sh                  # Initial setup
│   ├── test.sh                   # Test runner
│   └── deploy.sh                 # Deployment script
├── data/
│   ├── samples/                  # Sample data files
│   ├── datasets/                 # Dataset storage
│   └── documents/                # Document storage
└── docs/
    ├── api.md                    # API documentation
    ├── deployment.md             # Deployment guide
    └── user-guide.md            # User manual
Security

Data Protection

No data storage: Only metadata and links are stored
Input sanitization: All user inputs are validated
Privacy classification: Automatic detection of sensitive data
Access controls: Role-based access (future enhancement)
System Security

Container isolation: Each service runs in isolated containers
Network segmentation: Services communicate through defined networks
Secrets management: Environment variables for sensitive data
Security scanning: Automated vulnerability scanning in CI/CD
Performance

Optimization Features

Async processing: Non-blocking API operations
Background tasks: Large file processing in background
Caching layer: Redis for frequently accessed data
Database indexing: Optimized queries with proper indexes
Horizontal scaling: Multiple worker instances supported
Performance Benchmarks

API Response Time: < 200ms for typical requests
File Processing: ~1MB/second for text documents
Search Performance: < 100ms for metadata searches
Memory Usage: ~2GB RAM for full system
Disk Usage: ~5GB for base installation
CI/CD Pipeline

Automated Testing

Unit Tests: Component-level testing with pytest
Integration Tests: End-to-end API testing
Performance Tests: Load testing with Apache Bench
Security Scans: Vulnerability scanning with Trivy and Bandit
Code Quality: Linting, formatting, and type checking
Quality Gates

Code Coverage: Minimum 80% test coverage
Security: No high-severity vulnerabilities
Performance: API response time < 500ms
Code Quality: All linting checks pass
Deployment Process

Pre-commit Hooks: Run tests and quality checks
GitHub Actions: Full CI pipeline on push/PR
Container Builds: Automated Docker image builds
Security Scanning: Container vulnerability scanning
Integration Testing: Full system testing
Deployment: Automated deployment on release
Scaling and Production

Horizontal Scaling

API Servers: Multiple FastAPI instances behind load balancer
Workers: Scale Celery workers based on queue length
Database: Read replicas for better performance
Search: Elasticsearch cluster for high availability
Monitoring and Observability

Health Checks: Built-in health endpoints
Logging: Structured logging with correlation IDs
Metrics: Prometheus metrics (future enhancement)
Tracing: Request tracing (future enhancement)
Production Deployment

Load Balancer: nginx or cloud load balancer
SSL/TLS: HTTPS termination at load balancer
Database: Managed PostgreSQL service
Backup: Automated database and configuration backups
Monitoring: Application and infrastructure monitoring
Configuration

Environment Variables

Variable	Description	Default
POSTGRES_PASSWORD	Database password	catalog_password
API_SECRET_KEY	API encryption key	Auto-generated
CATALOG_API_URL	API base URL	http://localhost:8000
OLLAMA_URL	LLM service URL	http://localhost:11434
REDIS_URL	Redis connection URL	redis://localhost:6379
ELASTICSEARCH_URL	Search service URL	http://localhost:9200
ENVIRONMENT	Deployment environment	development
DEBUG	Enable debug mode	true
LOG_LEVEL	Logging level	INFO
File Formats Supported

Datasets

CSV: Comma-separated values with auto-detection
JSON: JavaScript Object Notation arrays/objects
Parquet: Apache Parquet columnar format
Excel: .xlsx and .xls spreadsheets
TSV: Tab-separated values
SQLite: SQLite database files
Documents

PDF: Portable Document Format
Word: .docx and .doc Microsoft Word
Text: Plain text files (.txt, .md)
HTML: Web pages and HTML documents
RTF: Rich Text Format
ODT: OpenDocument Text
Troubleshooting

Common Issues

Services Won't Start

# Check Docker status
docker info

# Check service logs
docker-compose logs -f [service-name]

# Restart services
docker-compose restart
Out of Memory

# Check memory usage
docker stats

# Increase Docker memory allocation
# Docker Desktop → Settings → Resources → Memory
Port Conflicts

# Check port usage
netstat -an | findstr :8501

# Stop conflicting services
# Or change ports in docker-compose.yml
File Processing Fails

Check file format support
Verify file isn't corrupted
Check worker logs: docker-compose logs celery-worker
Ensure sufficient disk space
Getting Help

Check Logs: docker-compose logs -f
Health Check: Visit http://localhost:8000/health
System Status: docker-compose ps
GitHub Issues: Report bugs and feature requests
Documentation: Check docs/ directory
Contributing

Development Workflow

Fork the repository
Create a feature branch: git checkout -b feature-name
Make changes and add tests
Run quality checks: ./scripts/test.sh
Commit changes: Use conventional commit format
Push and create PR
Contribution Guidelines

Code Style: Follow Black formatting and PEP 8
Testing: Add tests for new features
Documentation: Update docs for user-facing changes
Security: Follow security best practices
Performance: Consider performance implications
Development Environment

# Install development dependencies
pip install -r requirements-dev.txt

# Set up pre-commit hooks
pre-commit install

# Run in development mode
docker-compose -f docker-compose.dev.yml up
License

This project is licensed under the MIT License - see the LICENSE file for details.

Acknowledgments

Apache Tika for document processing
Ollama for local LLM inference
FastAPI for the robust API framework
Streamlit for the intuitive web interface
Elasticsearch for powerful search capabilities
PostgreSQL for reliable data storage
📞 Support

For support and questions:

Documentation: Check the docs/ directory
Issues: GitHub Issues for bug reports
Discussions: GitHub Discussions for questions
Email: [your-email@domain.com]
Built with for efficient metadata management