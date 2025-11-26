Welcome to the AI-powered-visual-storytelling-telling-journal-code wiki!
# 1.Intro
## Name your Application
**AI powered visual storytelling telling journal**
## URL of deployed application
# 2. Description
## Screen shot showing history of commits and 5 screenshots taken over time showing the changes in your Issue board as work was done on the project.
![alt](https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/images/commit1.PNG)
![alt](https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/images/commit3.PNG)
![alt](https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/images/commit2.PNG)
![alt](https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/images/commit4.PNG)
![alt](https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/images/commit5.PNG)
## List each major code file and describe its function.
**CreateEntry.js** <br/>
* is responsible for creating new story entries within the app.<br/>
* It provides users with two import options—Google Photos and Device Storage—allowing them to seamlessly upload images from their preferred source.<br/>
* Once an image is selected, the file includes functionality to choose a tone and perspective for the narrative. <br/>

**Compose.js**
* handles the display of the generated response from the Gemini API.<br/>
* It shows the narrative created from the user’s selected image, tone,  perspective  and no of lines.<br/>
* it provides options to regenerate a new story or save the current story. <br/>

**Books.js**
* displays all the books saved by the user. <br/>
* It acts as a personal library view, showing every story or entry the user has created and stored. <br/>

Viewer.js
* is responsible for displaying an individual book in full detail.<br/>
* It provides users with options to regenerate a new version of the story, delete the book, or share it.<br/>

**SignInButton.js**
* provides the full authentication interface for the app.<br/>
* It includes both Sign Up and Login forms, allowing users to quickly create an account or access an existing one. <br/>
* The file also integrates Google and Pinterest authentication.<br/>

**server.js**
* It manages all primary API routes, handling authentication, user onboarding, and media import operations.<br/>
* The file includes a full Google Authentication flow, allowing users to sign in or sign up using their Google accounts.<br/>
* For users signing up manually, server.js also exposes routes to receive form data, validate it, and store new user information securely in the backend database.<br/>
* In addition, server.js handles integration with Google Photos, providing routes that let users import images directly from their Google Photos library.<br/>

**ai.js**
* It exposes a route that receives data from the user—such as the selected image, tone, and perspective—and processes it using Gemini Vision AI.<br/>
* The file first analyzes the uploaded image through Gemini’s vision model, then constructs a detailed prompt based on the user’s inputs. This prompt is sent to the Gemini API, which generates a full narrative or story.<br/>

**db.js** 
* handles all queries including storing users, checking if a user exists, saving stories, retrieving them, and deleting them. <br/>
# 3.Demonstration of Application working
## Screenshot of user1
## Screenshot of user 2 
## Screenshots of the data stored in "Google Database"
## Screenshots showing how the application uses the Google Vision API
## Screenshots showing how the application uses the Google Gemini API
# 4.Google Database
## part 1 
### **Chosen database** 
Service: Firebase → Cloud Firestore <br/>
### Structure of the firestore
the root collection is users <br/>
  Each document inside users represents one authenticated user <br/>
  Fields inside a users document: <br/>
| Fields  | Datatype |
| :------ | :----: |
| email | string|
| lastLoginAt | timestamp| 
| name| string |
| picture | string|
| provider | string | 
| updatedAt| timestamp |
<br/>
Under each user document you also have a subcollection called stories<br/> 
 Each document in stories belongs to that user only <br/>
 Fields inside each story document:<br/>

| Fields  | Datatype |
| :------ | :----: |
| CreatedAt | timestamp |
| image | string(Base4)| 
| images| array<string>|
| narrative | string|

## Part 2: Specify Querries 
* ### Query to create a firestore 
`export const db = new Firestore({
  projectId: serviceAccount.project_id,
  credentials: {
    client_email: serviceAccount.client_email,
    private_key: serviceAccount.private_key,
  },
});`

* ### Query to store users in firestore
`export async function upsertUser(sub, data) {
  await db.collection("users").doc(sub).set(
    {
      ...data,
      provider: "google",
      lastLoginAt: new Date(),
      updatedAt: new Date(),
    },
    { merge: true }
  );
}`
* ### Query to check if user exists in firestore
`export async function userExistsByEmail(email) {
  const snap = await db
    .collection("users")
    .where("email", "==", email)
    .limit(1)
    .get();
  return !snap.empty;
}`
* ### Query to save the story of user in firestore
`export async function saveStoryEntry(userId, data) {
  await db
    .collection("users")
    .doc(userId)
    .collection("stories")
    .add({
      ...data,
      createdAt: new Date(),
    });
}`
* ### Query to get user stories from firestore 
`export async function getUserStories(userId) {
  const snap = await db
    .collection("users")
    .doc(userId)
    .collection("stories")
    .orderBy("createdAt", "desc")
    .get();
  return snap.docs.map((d) => ({
    id: d.id,
    ...d.data(),
    createdAt: d.data().createdAt?.toDate?.() ?? null,
  }));
}`
* ### Query to delete story from firestore 
`export async function deleteStoryEntry(userId, storyId) {
  await db
    .collection("users")
    .doc(userId)
    .collection("stories")
    .doc(storyId)
    .delete();
}`

# 5.Code Styling and Comments

## Code Comments  in backend
<img width="1224" height="837" alt="image" src="https://github.com/user-attachments/assets/8c3a2dea-6fac-4630-9e6a-2be46a689c3e" />
<img width="1572" height="841" alt="image" src="https://github.com/user-attachments/assets/370f9383-5211-498e-a5c9-b31b441d6fbe" />
<img width="1571" height="785" alt="image" src="https://github.com/user-attachments/assets/603f70ef-4b66-43b9-adcd-39517c6bbd4c" />
 
## Code Styling and Comments in frontend 
<img width="1572" height="913" alt="image" src="https://github.com/user-attachments/assets/acdaad18-6616-4721-b47e-b9120d3c8a57" />
<img width="1586" height="932" alt="image" src="https://github.com/user-attachments/assets/742f90ff-118d-460e-9cdb-13a14a139094" />
<img width="1570" height="914" alt="image" src="https://github.com/user-attachments/assets/3ae59634-f3ef-46b2-94db-c5659be9f49d" />
<img width="1584" height="904" alt="image" src="https://github.com/user-attachments/assets/811d9d22-6463-433f-a8cf-9851870724ef" />
<img width="1570" height="908" alt="image" src="https://github.com/user-attachments/assets/a5b9308c-78b9-403a-bba3-336d690c4494" />
<img width="1580" height="925" alt="image" src="https://github.com/user-attachments/assets/7500f397-50c9-4f8c-a384-b4866fc71c86" />
<img width="1582" height="903" alt="image" src="https://github.com/user-attachments/assets/c5f8cd52-faf1-4ecc-8dea-c4ddf292ea46" />

# 6.Code
### Frontend
* Compose.js - https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/frontend/src/comp/Dashboard/Compose.js<br/>
* CreateEntry.js -https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/frontend/src/comp/Dashboard/CreateEntry.js<br/>
* MediaLibrary.js-https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/frontend/src/comp/Dashboard/MediaLibrary.js<br/>
* Dashboard.js-https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/frontend/src/comp/Dashboard/Dashboard.js<br/>
* Hero.js- https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/frontend/src/comp/Home.js/Hero.js<br/>
* Works.js-https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/frontend/src/comp/Home.js/Works.js<br/>
* Books.js-https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/frontend/src/comp/Books.js<br/>
* Header.js-https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/frontend/src/comp/Header.js<br/>
* Page.js-https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/frontend/src/comp/Page.js<br/>
* PhotosPicker.js-https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/frontend/src/comp/PhotosPicker.js<br/>
* SignInButton.js-https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/frontend/src/comp/SignInButton.js<br/>
* Viewer.js-https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/frontend/src/comp/Viewer.js<br/>
* App.js-https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/frontend/src/App.js<br/>

### Backend
* ai.js-https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/backend/server/ai.js<br/>
* db.js-https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/backend/server/db.js<br/>
* server.js-https://github.com/anushkaDev9/AI-powered-visual-storytelling-telling-journal-code/blob/main/backend/server/server.js<br/>

# 7.Presentation (pdf) + YouTube Video (must be unlisted not private) 
# 8.Analytics+Logging

