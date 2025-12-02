## Smart Recipe Tagger – Proposal

**Course:** CS651 | Web Systems  
**Project 2 – Group Proposal**

**Group Members:**
- Sai Vijay Nagarur
- Sahith Reddy
- Moksha Shah
- Aryan Bhagat


## Project Overview

Smart Recipe Tagger is now a web application that integrates with Google Photos to analyze food images and generate recipe suggestions using AI. Users authenticate with their Google account, browse their personal photo library, select food images, and receive AI-generated recipe insights.

This updated implementation replaces the earlier Pinterest+Node.js architecture with a more streamlined and privacy-friendly client-side model using Firebase Authentication, Google Photos Library API, and AI-based recipe recognition.

What the Updated System Does?
Google Login using Firebase Authentication

Connects to Google Photos and retrieves the user’s photos

* Displays a responsive photo gallery with multi-image selection
* AI-based recipe recognition (upcoming) using models such as:
  * Google Gemini Vision
  * OpenAI Vision APIs
  * Food classification/ingredient extraction models
* Future features: recipe details, saved collections, analytics dashboard
---

## Interface Mockups

### Login Page
<img width="1467" height="741" alt="image" src="https://github.com/user-attachments/assets/5307cea0-5bb5-4035-b944-52bc3d20549b" />


### Photo Selection
<img width="623" height="842" alt="image" src="https://github.com/user-attachments/assets/c9dc1a1f-fa51-4015-88dd-1b4cc555a9d5" />

### Dashboard
<img width="997" height="431" alt="image" src="https://github.com/user-attachments/assets/ce6f425f-8074-4d14-a939-1135611f9bae" />

### Detail View
<img width="1036" height="749" alt="image" src="https://github.com/user-attachments/assets/8b96b17d-7850-4109-b703-d39cd09faa18" />

### Analysis Dashboard
<img width="1016" height="642" alt="image" src="https://github.com/user-attachments/assets/23c7370c-b5b9-45ae-b77d-c47475807c64" />
<img width="1034" height="768" alt="image" src="https://github.com/user-attachments/assets/5600a047-3538-4c48-9a3e-c1414d0a3f52" />


---

## System Architecture

![System Diagram](https://github.com/VIJAYRUR/cs651-project2-smart-recipe-tagger/blob/main/System_Design/system%20design%20diagram.png)

The Smart Recipe Tagger app connects a user's Pinterest food pins to Google's AI services. The React frontend sends requests to a Node/Express backend, which retrieves images from the Pinterest API, analyzes them with Google Vision to detect ingredients, and uses Google Gemini to generate short recipe summaries and tags. All processed data is stored in Google Firestore and displayed back to the user. All API calls are logged in Google Cloud for analytics and monitoring.

---

## System Architecture

The updated Smart Recipe Tagger architecture is built around Google Photos + Firebase Authentication, removing the previous dependency on Pinterest.

<img width="715" height="553" alt="image" src="https://github.com/user-attachments/assets/b0bbfc85-051b-485b-8ee1-58bca3da1ba4" />



---

## Technology Stack

**Frontend:** React SPA  
**Backend:** Node.js + Express  
**Database:** Google Firestore  
**External APIs:** Google Vision API, Google Gemini API  
**Deployment:** Google Cloud Run - GAE

---

## Flow of Control

**Step 1: Google Login**

User signs in using Google OAuth via Firebase Authentication.

**Step 2: Google Photos Access**

The app requests read-only access to the user’s Google Photos library.

**Step 3: Photo Retrieval**

Photos are fetched using:
photoslibrary.readonly scope
Pagination for large libraries
Real-time gallery rendering

**Step 4: User Image Selection**

User selects one or more images for recipe analysis.

**Step 5: AI Analysis (Upcoming Implementation)**

For each selected image:
Image is processed by an AI Vision model
Food items and ingredients are extracted
A recipe summary is generated.
Tags/categories (e.g., “Dessert”, “Italian”, “Vegetarian”) are assigned

**Step 6: Display Results**

Results will be shown in an interactive UI with:
Detected food item(s)
Suggested recipe
Ingredients list
Confidence scores
Tags