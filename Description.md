### Screen shot showing history of commits



### 5 screenshots taken over time showing the changes in your Issue board as work was done on the project.



### List each major code file and describe its function.

### `client/src/main.jsx`
* Entry point of the React application that bootstraps the UI in the browser.  
* Imports global styles (Bootstrap and index.css) so they apply to every component.  
* Creates the React root attached to the #root element in index.html.  
* Renders the top-level <App /> component wrapped in React’s StrictMode for extra runtime checks.  

### `client/src/App.jsx`
* Defines the overall app structure, routing, and navigation using react-router-dom.  
* Wraps all routes in AuthProvider so authentication state is available throughout the app.  
* Protects key pages (/photos, /recipes/:id, /analytics) behind a ProtectedRoute that requires login.  
* Initializes Google Analytics once and tracks page views whenever the route changes.  

### `client/src/context/AuthContext/jsx`
* Implements the global authentication context for the app, exposing `user`, `accessToken`, and auth helpers.  
* Handles the Google OAuth flow: builds the auth URL, redirects to Google, and processes the redirect callback.  
* Uses the returned access token to fetch the user’s profile from Google and stores it in React state.  
* Persists user info and access token in `localStorage` so sessions survive page refreshes.  
* Provides `signInWithGoogle` and `logout` methods and delays rendering children until auth loading is complete.  

### `client/src/components/PhotoGallery.jsx`
* Main dashboard where users import food photos from Google Photos and view their saved recipe photos.  
* Integrates with Google Photos Picker, then downloads chosen images and uploads them to Firebase Storage via the backend.  
* Fetches the user’s saved recipes from the backend, displaying them as cards with title, tags, time, and AI status.  
* Provides search and multiple filters (cooking time, calories, allergens, popular tags) to narrow down recipes.  
* Manages local selection of photos and triggers saving them as recipes so they persist across sessions.  

### `client/src/components/RecipeDetail.jsx`
* Displays detailed information for a single recipe photo, including image, tags, ingredients, steps, and metadata.  
* Loads the recipe either from navigation state or by fetching it from the backend using the route ID and user email.  
* Calls backend endpoints that use Vision API to detect tags and Gemini to generate a full structured recipe.  
* Handles legacy AI responses by parsing JSON stored inside text fields to recover ingredients and steps.  
* Shows loading and error states, and controls the “Ask AI for Recipe” button and nutrition/allergen panels.  

### `server/index.js` 
* Main backend entry point that starts the Node/Express server for the Smart Recipe Tagger app.  
* Defines REST endpoints under `/api/recipes` for listing, creating, deleting, and fetching individual recipe records.  
* Implements routes that connect to external services: downloading images, running Vision analysis, and calling Gemini to generate recipes.  
* Handles integration with your database (e.g., MongoDB) and storage (e.g., Firebase) to persist recipe metadata and image URLs.  
* Configures middleware such as JSON parsing, CORS, and error handling to support the React frontend and secure API calls.  
