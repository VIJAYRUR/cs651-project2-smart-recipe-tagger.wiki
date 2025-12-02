### Results for users in our team (Aryan, Vijay): 

<img width="550" height="613" alt="image" src="https://github.com/user-attachments/assets/a0aa6b69-8ce2-4b12-a676-0ba95ab4c919" />

<img width="550" height="624" alt="image" src="https://github.com/user-attachments/assets/acf2ee01-7384-40c5-abc0-4c6483511860" />



**SHOWING A SCREEN SHOT after adding a new image to the SocialNetwork X account and the resulting change in output when running the Application**

Adding a new photo: 
<img width="550" height="550" alt="image" src="https://github.com/user-attachments/assets/4ac419fc-f55b-407e-a73d-89aacf3fab4b" />

Trying to select a new photo:
<img width="550" height="550" alt="image" src="https://github.com/user-attachments/assets/d52d8f17-4c43-44cf-a19e-23c3568505d2" />


### Screenshots of the data stored in "Google Database"
<img width="966" height="423" alt="image" src="https://github.com/user-attachments/assets/303986f7-7ff4-42f4-933d-05d6480c00ea" />
<img width="1405" height="631" alt="image" src="https://github.com/user-attachments/assets/cc4f62a7-823a-4a70-b77c-eb414edffb3e" />
<img width="1417" height="649" alt="image" src="https://github.com/user-attachments/assets/794057d5-e9fb-49cd-8275-e1197633f938" />

### Google Vision API Integration
The application uses the Google Vision API to generate semantic tags for each food image. These tags are used in two places:
Search & filtering inside the app (e.g., “pasta”, “dessert”, “vegan”)
As context for Gemini when generating full recipe descriptions
When the user opens a recipe detail view, the frontend automatically triggers a Vision analysis request for that recipe’s image.

<img width="708" height="518" alt="image" src="https://github.com/user-attachments/assets/05ec300d-4eb2-4977-9291-9642238e0759" />

Using Vision Results as Input to Gemini:
Later in the pipeline, these Vision-generated tags are passed as structured context to the Gemini recipe analysis:
Vision gives: “pasta, tomato sauce, cheese, basil, Italian”
Gemini prompt includes those tags plus the original image description to produce:
* A structured recipe title
* Ingredients list
* Step-by-step instructions
* Cuisine/category labels (e.g., Italian, Vegetarian, Main course)


### Google Gemini API Integration – Calls & Returned Results

The Smart Recipe Tagger application uses the Google Gemini API to transform Vision results + the image metadata into a fully structured recipe. This includes:
* Title
* Ingredients
* Cooking steps
* Tags/categories
* Additional notes
This process is triggered when the user clicks “Generate Recipe” on the Recipe Details page.

<img width="563" height="147" alt="image" src="https://github.com/user-attachments/assets/76215a37-5d89-41ce-9892-753a3d3b3a8d" />

Sends a POST request to
/api/recipes/:recipeId/generate-recipe
Includes the user’s email for logging/tracking
The backend then performs the actual Gemini API call

<img width="700" height="590" alt="image" src="https://github.com/user-attachments/assets/bfcca34b-f34b-496b-98ce-db2c2f08ad5e" />


Your backend takes the recipe’s:
* Vision task
* Image URL
* Existing metadata

<img width="531" height="561" alt="image" src="https://github.com/user-attachments/assets/a8deaac1-2133-4fa5-ba0d-398d829eb5e2" />

