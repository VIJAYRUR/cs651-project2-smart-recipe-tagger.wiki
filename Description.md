### Screen shot showing history of commits
<img width="323" height="65" alt="image" src="https://github.com/user-attachments/assets/a5dd35da-d00d-4d23-bbd3-aa7c91db1394" />
<img width="1229" height="667" alt="image" src="https://github.com/user-attachments/assets/83f9635d-0acc-44ef-9c4f-dee8d1cf4f4d" />


### 5 screenshots taken over time showing the changes in your Issue board as work was done on the project.
Planning Phase: 
<img width="1296" height="491" alt="image" src="https://github.com/user-attachments/assets/cbaf2387-2da6-4810-ab76-c96e1be33d7a" />

Authentication Phase:
<img width="1222" height="417" alt="image" src="https://github.com/user-attachments/assets/08f62844-bc11-473f-ae6a-72f37f3b182f" />

Photos + Vision Phase:
<img width="1131" height="490" alt="image" src="https://github.com/user-attachments/assets/aea5d696-4f6a-4866-a1c3-4d19984818e3" />

Gemini + Processing Phase:
<img width="1199" height="453" alt="image" src="https://github.com/user-attachments/assets/5a816259-1709-4a43-8b19-cdff411ee3fc" />

Deployment + Analytics Phase:
<img width="1184" height="519" alt="image" src="https://github.com/user-attachments/assets/019c5fff-f956-4304-ac23-b3cca290be7f" />




### List each major code file and describe its function.

`client/src/main.jsx`
* Entry point of the React application that bootstraps the UI in the browser.  
* Imports global styles (Bootstrap and index.css) so they apply to every component.  
* Creates the React root attached to the #root element in index.html.  
* Renders the top-level <App /> component wrapped in React’s StrictMode for extra runtime checks.  

`client/src/App.jsx`
* Defines the overall app structure, routing, and navigation using react-router-dom.  
* Wraps all routes in AuthProvider so authentication state is available throughout the app.  
* Protects key pages (/photos, /recipes/:id, /analytics) behind a ProtectedRoute that requires login.  
* Initializes Google Analytics once and tracks page views whenever the route changes.  

`client/src/context/AuthContext/jsx`
* Implements the global authentication context for the app, exposing `user`, `accessToken`, and auth helpers.  
* Handles the Google OAuth flow: builds the auth URL, redirects to Google, and processes the redirect callback.  
* Uses the returned access token to fetch the user’s profile from Google and stores it in React state.  
* Persists user info and access token in `localStorage` so sessions survive page refreshes.  
* Provides `signInWithGoogle` and `logout` methods and delays rendering children until auth loading is complete.  

`client/src/components/PhotoGallery.jsx`
* Main dashboard where users import food photos from Google Photos and view their saved recipe photos.  
* Integrates with Google Photos Picker, then downloads chosen images and uploads them to Firebase Storage via the backend.  
* Fetches the user’s saved recipes from the backend, displaying them as cards with title, tags, time, and AI status.  
* Provides search and multiple filters (cooking time, calories, allergens, popular tags) to narrow down recipes.  
* Manages local selection of photos and triggers saving them as recipes so they persist across sessions.  

`client/src/components/RecipeDetail.jsx`
* Displays detailed information for a single recipe photo, including image, tags, ingredients, steps, and metadata.  
* Loads the recipe either from navigation state or by fetching it from the backend using the route ID and user email.  
* Calls backend endpoints that use Vision API to detect tags and Gemini to generate a full structured recipe.  
* Handles legacy AI responses by parsing JSON stored inside text fields to recover ingredients and steps.  
* Shows loading and error states, and controls the “Ask AI for Recipe” button and nutrition/allergen panels.  

`server/index.js` 
* Main backend entry point that starts the Node/Express server for the Smart Recipe Tagger app.  
* Defines REST endpoints under `/api/recipes` for listing, creating, deleting, and fetching individual recipe records.  
* Implements routes that connect to external services: downloading images, running Vision analysis, and calling Gemini to generate recipes.  
* Handles integration with your database (e.g., MongoDB) and storage (e.g., Firebase) to persist recipe metadata and image URLs.  
* Configures middleware such as JSON parsing, CORS, and error handling to support the React frontend and secure API calls.  
