# AI PDF Summarizer using n8n & Google Gemini

An AI-powered PDF Summarizer built with **n8n** and **Google Gemini**. Users can upload a PDF, receive an AI-generated summary, and automatically get the result via email.

---

## Overview

This workflow automates document analysis using Google Gemini. It extracts text from uploaded PDF files, generates a structured summary, and sends the summary directly to the user's email.

---

## Features

- PDF upload through n8n Form
- Automatic PDF text extraction
- AI-powered document summarization using Google Gemini
- Structured summary generation
- Automatic email delivery using Gmail
- No coding required for end users
- Cloud-based workflow automation

---

## Workflow

User Uploads PDF
↓
Extract Text from PDF
↓
Google Gemini Analysis
↓
Generate Summary
↓
Send Summary via Gmail

---

## Tech Stack

- n8n
- Google Gemini API
- Gmail API
- Extract from PDF Node
- Basic LLM Chain
- Google Gemini Chat Model

---

## Use Cases

- Research Paper Summarization
- Academic Documents
- Business Reports
- Project Documentation
- Meeting Notes
- Technical Documents

---

## Project Structure

On Form Submission
↓
Extract from PDF
↓
Basic LLM Chain
↓
Google Gemini Chat Model
↓
Gmail (Send Summary)
↓
Form Ending

---

## Output

The workflow generates:

- Document Title
- Executive Summary
- Key Points
- Important Facts
- Conclusion

The generated summary is automatically delivered to the user's email.

---

## Requirements

- n8n Cloud / Self-hosted n8n
- Google Gemini API Key
- Gmail Account
- Google Gemini Chat Model
- Gmail Credential

---

## Future Improvements

- Multi-language support
- OCR for scanned PDFs
- Multi-file upload
- Chat with PDF
- Vector Database Integration
- RAG-based Question Answering
- Download Summary as PDF
- User Authentication
- Dashboard & Analytics

---

## Author

**Aoboni**

B.Sc(Engg) in Computer Science & Engineering

Interested in AI Automation, Workflow Automation, Agentic AI, and Intelligent Systems, Software Engineering.

