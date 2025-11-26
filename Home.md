Welcome to the AI-powered-visual-storytelling-telling-journal-code wiki!
1. # Intro
2. # Description
3. # Demonstration of Application working
4. # Google Database
## part 1 
### **Chosen database** 
Service: Firebase → Cloud Firestore <br/>
### Structure of the firestore
the root collection is users - <br/>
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
Under each user document you also have a subcollection called stories 
 Each document in stories belongs to that user only 
 Fields inside each story document:<br/>


| Fields  | Datatype |
| :------ | :----: |
| CreatedAt | timestamp |
| image | string(Base4)| 
| images| array<string>|
| narrative | string|
5. # Code Styling and Comments
6. # Code
7. # Presentaton (pdf) + YouTube Video (must be unlisted not private) 
8. # Analytics+Logging

