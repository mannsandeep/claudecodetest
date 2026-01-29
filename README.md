# Claude Code Test

A Node.js based project to test Claude Code CLI capabilities.

## Project Overview

This project is a React application designed to demonstrate multi-agent communication and context processing.

## Architecture

### Frontend (React)

The application consists of two main pages:

1. **Home Page**
   - Contains a text input field
   - Submit button to send text for processing
   - Communicates with the backend agent system

2. **Results Page**
   - Receives and displays the processed context from the backend
   - Shows the output from the agent pipeline

### Backend (Node.js)

The backend implements a multi-agent system:

1. **First Agent (Context Analyzer)**
   - Receives text input from the home page
   - Analyzes and finds the context of the submitted text
   - Passes the processed context to the second agent

2. **Second Agent (Context Distributor)**
   - Receives context from the first agent
   - Sends the processed context to the second page
   - Manages the data flow to the frontend

## Purpose

This project serves as a testing ground for exploring Claude Code CLI capabilities, including:
- Multi-agent architecture
- Frontend-backend communication
- Context processing and distribution
- React application development
