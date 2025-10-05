## Smart Recipe Tagger – Proposal

**Course:** CS651 | Web Systems  
**Project 2 – Group Proposal**

**Group Members:**
- Sai Vijay Nagarur
- Sahith Reddy
- Moksha Shah
- Aryan Bhagat

---

## Proposal Document

[View Full Proposal PDF](https://github.com/VIJAYRUR/cs651-project2-smart-recipe-tagger/blob/main/Proposal/Proposal.pdf)

---

## Project Overview

**Smart Recipe Tagger** is a Single Page Application (SPA) that connects to a user's Pinterest account to analyze food pins using Google Vision and Google Gemini APIs.

- **Google Vision API** detects food items and ingredients
- **Google Gemini API** generates short recipe summaries and tags (e.g., Italian, Dessert, Vegetarian)
- **Google Firestore** stores all processed data
- Built with **React** (frontend) and **Node.js/Express** (backend)
- Deployed on **Google Cloud Run**
- Linked from the group's Project 1 static website

---

## Interface Mockups

### Login Page
![Login Page](https://github.com/VIJAYRUR/cs651-project2-smart-recipe-tagger/blob/main/Mockups/Login.png)

### Board Selection
![Board Selection](https://github.com/VIJAYRUR/cs651-project2-smart-recipe-tagger/blob/main/Mockups/Board%20Selection.png)

### Analysis Dashboard
![Analysis Dashboard](https://github.com/VIJAYRUR/cs651-project2-smart-recipe-tagger/blob/main/Mockups/Analysis%20Dashboard.png)

### Recipe Detail View
![Recipe Detail](https://github.com/VIJAYRUR/cs651-project2-smart-recipe-tagger/blob/main/Mockups/Recipe%20Detail%20View.png)

### Analytics Page
![Analytics](https://github.com/VIJAYRUR/cs651-project2-smart-recipe-tagger/blob/main/Mockups/Analytics%20Page.png)

---

## System Architecture

![System Diagram](https://github.com/VIJAYRUR/cs651-project2-smart-recipe-tagger/blob/main/System_Design/system%20design%20diagram.png)

The Smart Recipe Tagger app connects a user's Pinterest food pins to Google's AI services. The React frontend sends requests to a Node/Express backend, which retrieves images from the Pinterest API, analyzes them with Google Vision to detect ingredients, and uses Google Gemini to generate short recipe summaries and tags. All processed data is stored in Google Firestore and displayed back to the user. All API calls are logged in Google Cloud for analytics and monitoring.

---

## System Design

- Pinterest login via OAuth 2.0
- Automated image processing via Google Vision API
- AI-generated recipe summaries and tags via Gemini API
- Data storage and retrieval using Google Firestore
- Interactive React dashboard for browsing and filtering results
- Comprehensive logging via Google Cloud Logging for analytics

---

## Technology Stack

**Frontend:** React SPA  
**Backend:** Node.js + Express  
**Database:** Google Firestore  
**External APIs:** Pinterest API, Google Vision API, Google Gemini API  
**Deployment:** Google Cloud Run  
**Monitoring:** Google Cloud Logging

---

## Flow of Control

**Step 1-2:** User authenticates via Pinterest OAuth. Backend retrieves food-related pins and image URLs.

**Step 3a:** Backend checks Firestore and skips pins that have already been processed.

**Step 3b:** New pins are sent to Google Vision API to detect food types, ingredients, and cuisine labels.

**Step 4:** Vision results are passed to Google Gemini API, which generates short recipe summaries and category tags (e.g., Italian, Dessert, Vegetarian).

**Step 5:** Combined Vision and Gemini results are stored in Firestore as structured documents containing pinId, imageUrl, visionLabels, geminiSummary, and tags.

**Step 6:** The React Dashboard retrieves and displays the processed pins with summaries, images, and filtering options.

**Analytics:** All API calls and interactions are logged in Google Cloud Logging for performance tracking and analytics reporting.

---

## Project Status

**Proposal Submitted:** October 4, 2025  
**Next Steps:** Implementation phase, Firestore database setup, API integration, and frontend development