# ### Summary of Implementation - Analytics


I implemented custom Google-style analytics on both the frontend and backend of the Smart Recipe Tagger application.
Because the project uses a custom backend and does not require GA4, I tracked analytics by:

Frontend → Writing user actions (photo selections, Vision requests, Gemini requests, navigation events) into a Firestore logs collection.

Backend → Logging every Vision API call, Gemini recipe generation, errors, and success events.

The following events are tracked and visible in the GA4 event panel:

* page_view
* Google_photos_picker
* photos_api_call
* Vision_api
* Gemini_api
* gemini_api_call

This gives full visibility into user behavior and system performance.

1.1. Metric 1: Images Analyzed (Vision API Calls)
1.1.a
<img width="1077" height="635" alt="image" src="https://github.com/user-attachments/assets/88a36028-46c6-427a-97d9-f233ce6bae85" />

1.1.b
This metric tracks how many photos users sent to the Vision API. High counts indicate strong usage of the core feature — selecting photos and extracting food-related tags. The trend confirms that users frequently test different images and engage with Google Photos integration.

1.1.c Limitations
Overcounts occur when the same photo is analyzed multiple times.
Failed Vision calls are only counted if error logging occurred.
Small user base limits trend accuracy.

1.2 Metric 2: Gemini Recipe Generations
1.2.a
<img width="510" height="442" alt="image" src="https://github.com/user-attachments/assets/1ffc1af9-b440-432a-824e-36b3a96e1aa6" />

1.2.b
This metric captures how often users request AI-generated recipes. The consistency between Vision calls and Gemini calls shows the full pipeline is being used properly. Fewer Gemini events compared to Vision suggests users sometimes stop after viewing Vision tags.

1.2.c Limitations
Does not categorize recipe types (Italian, vegetarian, dessert).
Does not reflect failed Gemini calls unless logged.
Small dataset.

1.3 Metric 3: Page Views (User Engagement)
1.3.a
<img width="1118" height="569" alt="image" src="https://github.com/user-attachments/assets/06b021bc-4b2e-43b2-adf8-b100749561c6" />

1.3.b
This metric shows how often users navigated through the application (home → gallery → recipe details).
A total of 7 page views indicates active exploration of the interface, especially while testing the Google Photos integration and AI features.

1.3.c Limitations
Counts repeated refreshes as separate views
Does not differentiate between authenticated vs unauthenticated sessions


# Section 2: Google Logging

<img width="1147" height="583" alt="image" src="https://github.com/user-attachments/assets/1dde9c44-1561-4e23-a559-a24cdd41959e" />

Because this project uses Firebase + a custom backend, I implemented logging at two levels:

Frontend Logging
* Logs user actions (photo selection, Vision calls, Gemini calls)
* Uses Firestore logs collection or console output
* Tracks navigation and errors

Backend Logging
* Logs Vision API calls
* Logs Gemini API calls
* Logs errors with timestamps
* Logs success/failure events
This provides a complete view of how the application behaves.

Commands to Run for cloud logs: 
gcloud run services logs read smart-recipe-tagger --region us-central1

Console Logging for local:
<img width="797" height="607" alt="image" src="https://github.com/user-attachments/assets/166bb7de-6fe8-4c4a-b2ad-19b2673bf3f3" />

