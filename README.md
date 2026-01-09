# Distributed Request Analyzer

An AI-assisted backend observability system designed to analyze high-volume HTTP request traffic,
generate performance metrics using SQL analytics, and provide AI-generated debugging insights
with mandatory human review.

## Problem Statement
Modern backend systems handle millions to billions of requests daily.
Debugging latency spikes and failures using raw logs is slow and error-prone.
This project demonstrates a scalable approach to request analysis with AI-assisted insights.

## High-Level Architecture
Client → FastAPI → SQL Database → Metrics Engine → LLM Analyzer → Human Review

## Key Features
- Request ingestion and structured logging
- SQL-based latency and error analytics
- AI-assisted performance analysis
- Human-in-the-loop validation of AI suggestions

## Tech Stack
- Backend: Python, FastAPI
- Database: PostgreSQL / SQLite
- AI: LLM APIs
- Infra: Docker, Docker Compose
