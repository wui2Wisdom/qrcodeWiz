# QR Code Wizard 🧙‍♂️

[![GitHub](https://img.shields.io/badge/GitHub-wui2Wisdom-blue?logo=github)](https://github.com/wui2Wisdom)

A professional Docker-based QR Code generator built with Python. This project demonstrates modern development practices including containerization, comprehensive testing, and professional code quality standards.

## 🎯 Features

- **QR Code Generation**: Creates QR codes linking to your GitHub profile
- **Docker Integration**: Fully containerized application with Docker and Docker Compose
- **Professional Development Practices**:
  - **Code formatting** with Black
  - **Linting** with Flake8 
  - **Type checking** with MyPy
  - **Testing** with Pytest (98% coverage)
  - **Proper project configuration** with pyproject.toml

## 🚀 Quick Start

### Local Development

```bash
# Clone the repository
git clone https://github.com/wui2Wisdom/qrcodeWiz.git
cd qrcodeWiz

# Install dependencies
pip install -r requirements.txt

# Generate QR code with default URL (your GitHub profile)
python main.py

# Generate QR code with custom URL  
python main.py --url https://github.com/wui2Wisdom
```

### Docker Usage

```bash
# Build the Docker image
docker build -t qr-wizard .

# Run with default settings
docker run -v ./qr_codes:/app/qr_codes qr-wizard

# Run with custom URL
docker run -v ./qr_codes:/app/qr_codes qr-wizard --url https://github.com/wui2Wisdom

# Using Docker Compose
docker-compose up
```

## 📋 Development Tools

```bash
# Format code
python -m black .

# Check code style
python -m flake8 main.py tests/

# Type checking
python -m mypy main.py

# Run tests
python -m pytest

# Run tests with coverage
python -m pytest --cov=main --cov-report=term-missing
```

## 📸 Generated QR Code

![QR Code for GitHub Profile](qr_codes/QRCode_20251104032323.png)

*QR Code linking to https://github.com/wui2Wisdom*

## 📊 Successful Execution Log

**QR Code Generation Log:**
```
2025-11-04 03:23:23,079 - INFO - QR code successfully saved to /app/qr_codes/QRCode_20251104032323.png
```

**Docker Compose Execution:**
```
[+] Running 1/1
 ✔ Container qrcodeWiz-qr_code_app-1  Created            0.0s 
Attaching to qr_code_app-1
qr_code_app-1  | 2025-11-04 03:24:00,889 - INFO - QR code successfully saved to /app/qr_codes/QRCode_20251104032400.png   
qr_code_app-1 exited with code 0
```

## 🐳 Docker Commands Reference

### Building and Running

```bash
# Build the image
docker build -t qr-wizard .

# Run container in detached mode
docker run -d --name qr-generator qr-wizard

# Run with environment variables
docker run -d --name qr-generator \
  -e QR_DATA_URL='https://github.com/wui2Wisdom' \
  -e QR_CODE_DIR='qr_codes' \
  -e FILL_COLOR='blue' \
  -e BACK_COLOR='yellow' \
  qr-wizard

# Share volume for QR code output
docker run -d --name qr-generator \
  -v ./qr_codes:/app/qr_codes \
  qr-wizard

# Set custom URL from command line
docker run -v ./qr_codes:/app/qr_codes qr-wizard --url https://github.com/wui2Wisdom
```

### Container Management

```bash
# List running containers
docker ps

# Stop container
docker stop qr-generator

# Remove container
docker rm qr-generator

# View container logs
docker logs qr-generator

# List images
docker images

# Remove image
docker rmi qr-wizard
```

## 🏗️ Project Structure

```
qrcodeWiz/
├── main.py                 # Main QR code generator
├── requirements.txt        # Python dependencies
├── pyproject.toml         # Project configuration
├── Dockerfile             # Docker image definition
├── docker-compose.yml     # Docker Compose configuration
├── tests/                 # Test suite
│   ├── __init__.py
│   └── test_main.py
├── qr_codes/              # Generated QR code output
└── readme.md              # This file
```

## ⚙️ Configuration

The application can be customized using environment variables:

- `QR_CODE_DIR`: Directory for saving QR codes (default: "qr_codes")
- `FILL_COLOR`: QR code fill color (default: "red")
- `BACK_COLOR`: QR code background color (default: "white")

## 🧪 Testing

This project maintains 98% test coverage:

```bash
# Run all tests
python -m pytest

# Run with verbose output
python -m pytest -v

# Run with coverage report
python -m pytest --cov=main --cov-report=term-missing
```

## 🔧 Requirements

- Python 3.8+
- Docker
- Dependencies listed in `requirements.txt`

## 📄 License

This project is for educational purposes as part of a Docker and Python development assignment.

## 👨‍💻 Author

**wui2Wisdom** - [GitHub Profile](https://github.com/wui2Wisdom)

---
*Built with ❤️ using Python, Docker, and modern development practices*
