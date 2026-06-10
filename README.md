# CareConnect – Mini Healthcare Support Web App

## 🏥 Overview
CareConnect is a concept-level healthcare support portal built as part of an NGO internship assignment. It demonstrates a patient/volunteer registration form and an AI-powered FAQ chatbot.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| AI Feature | Anthropic Claude API (claude-sonnet-4) |
| Deployment | Netlify (drag & drop) / Vercel / GitHub Pages |
| No frameworks | Zero dependencies — runs in any browser |

---

## 🤖 AI Feature: CareBot FAQ Chatbot

**Concept**: Instead of a static FAQ page, users can ask any health or service-related question and get a real-time AI response.

**How it works:**
1. User types a question in the chat interface
2. The question is sent to the Anthropic Claude API with a custom system prompt
3. CareBot responds as a healthcare NGO assistant — helpful, warm, concise
4. Full conversation history is maintained for context-aware responses

**Why this is useful for an NGO:**
- Reduces load on human support staff
- Available 24/7 without extra cost
- Handles registration queries, service info, and basic health guidance instantly
- Easily customizable with NGO-specific information

---

## 📋 Features

### Registration Form
- Patient / Volunteer / Caregiver registration types
- Personal info: name, DOB, gender, phone, email, address
- Health info: blood group, primary concern, allergies/notes
- Emergency contact details
- Consent checkbox
- Form validation + success message with reference ID

### AI Chatbot
- Real Claude AI integration via Anthropic API
- Quick-question buttons for common FAQs
- Streaming-style chat interface
- System prompt tuned for healthcare NGO context
- Graceful fallback if API key not set

---

## 🎯 NGO Use Case

This app addresses real healthcare NGO needs:
- **Registration**: Digitizes patient/volunteer onboarding, replacing paper forms
- **AI Chatbot**: Handles common queries (hours, services, docs needed) without staff intervention
- **Accessibility**: Works on mobile, no app download needed
- **Scalable**: The same codebase can be extended with a database backend

---

## 📁 File Structure
```
index.html        ← Complete single-file app (HTML + CSS + JS)
README.md         ← This file
```



