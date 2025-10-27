# SmartHire - Intelligent Recruitment Platform

## 🚀 Project Overview
SmartHire is a comprehensive AI-powered recruitment web application that leverages Natural Language Processing (NLP) to streamline the connection between candidates and recruiters.

## 🏗️ Architecture
- **Frontend**: Angular 17 + Tailwind CSS
- **Backend**: Spring Boot 3 + Spring Security
- **Database**: PostgreSQL
- **AI Service**: Python Flask + NLP
- **Cache**: Redis

## 🛠️ Quick Start

### Prerequisites
- Docker & Docker Compose
- Java 17+
- Node.js 18+
- Python 3.9+

### Initial Setup
1. Clone the repository
2. Run: `docker-compose up -d postgres redis`
3. The database will be initialized automatically

### Services
- PostgreSQL: `localhost:5432`
- Redis: `localhost:6379`
- AI Service: `localhost:5000`

## 📁 Project Structure
SmartHire/
├── backend/ # Spring Boot application
├── frontend/ # Angular application
├── ai-service/ # Python AI microservice
└── docker-compose.yml