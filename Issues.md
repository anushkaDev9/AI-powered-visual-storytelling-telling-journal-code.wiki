## Issue 1: Multiple Images Not Saving/Displaying

## 1. The Issue: 
Users were not able to upload multiple images in the "Create Entry" page, and the AI narrative was generated based on all of them. However, when the story was saved and later viewed in "My Books", only one image was displayed.


## 2. Root Cause Analysis: 
Upon investigation, we discovered that the data flow for saving stories was incomplete:

* CreateEntry.js: Successfully collected multiple images and sent them to the AI for narrative generation.
* The Breakage: When transitioning from "Create Entry" to the "Compose" (Review) page, the application was only passing a single image file (via the sharedImage state).
* Compose.js: This component, responsible for the final save to the database, only received that single image. Consequently, it only sent one image to the backend's /save-entry endpoint.
* Backend: The backend was capable of saving multiple images, but since it only received one, it only saved one.

## 3. The Resolution:
We implemented a full-stack fix to ensure all images are preserved throughout the creation flow:

### Frontend Updates
1. App.js:

* Renamed the state sharedImage to sharedImages (array).
* Updated routing props to pass this array to both CreateEntry.js and Compose.js

2. CreateEntry.js:

* Updated to pass the full array of selected files to App.js
* **LocalStorage Fix:** We encountered a 'QuotaExceededError' because saving 5 high-quality images to the browser's LocalStorage (for page refresh persistence) exceeded the 5MB limit.
* **Fix:** Wrapped the storage logic in a 'try-catch' block. If images are too large, we skip the local backup but continue the user flow without crashing. The user can still proceed to save the story.

3. Compose.js:

* Updated to accept the sharedImages array.
* Modified the 'handleSave' function to append all images to the FormData sent to the server.
* Modified 'handleRegenerate' to also use all images if the user wants to rewrite the story.

### Backend Updates

* ai.js: Verified that the /save-entry endpoint accepts an array of files (images) and saves them all to Firestore.
* db.js: Writes query to handle storing of users , storing of stories by users and deleting the story by user.
* server.js : Handles the google authentication and stores them in firestore.  
## 4. Outcomes

* "My Books": Now displays a collage of images for stories with multiple uploads.
* "Viewer": Now displays a grid of all images associated with the story.
* Data Integrity: All user-uploaded images are correctly persisted in the database

### Issue 2: 
[Google Photos Integration Issue (PDF)](https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/Google%20Photos%20integration%20Issue.pdf)
