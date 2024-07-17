# Notes App Design

In this file, will be documented the Notes App workflow (use cases), UI/UX and all structures, entities necessaries.

## UI Structure

In this section, will be presented the UI components that must be implemented.

### Notes List

This component is responsible for listing all notes from the currently logged-in user in a vertical format. The list should implement infinite scrolling, loading 40 items at a time (per page) when the user reaches the last 20 items. The initial load should fetch 50 items. Users who are not logged in should not be able to see or load this component. The endpoint for the list should be a POST method.

![image](https://github.com/user-attachments/assets/6af2e0f3-3440-4ecb-8cc2-d8bbd888deda)

### Note List Item

This component is responsible for displaying each list item in the notes list component. It should only contain the note content. If the content exceeds 3 lines, an ellipsis (…) should be added at the end to indicate the overflow, hiding the rest of the content. A trash icon should be placed at the bottom right to trigger the delete action (see Delete Modal behavior).

![image](https://github.com/user-attachments/assets/3564f945-c484-4153-a372-5bc617d1755d)

### Delete Modal

This component is triggered every time a delete action is performed on a note. It is a simple modal containing the following text: "Are you sure you want to delete this note?" The user will have two options represented by buttons: Yes and No. 
The Yes option will call the confirm delete action (request: DELETE /note/id).
The No option will only close the modal.

![image](https://github.com/user-attachments/assets/438a4c6b-ff96-4d47-806f-3e4dfd18ba8a)

## manage Note

This component is responsible for managing a note, including creating, editing, and deleting. It is a modal that can be opened by clicking a plus icon (for adding a note) or by clicking on a note in the Note List Item component. This component can only be displayed or loaded for a logged-in user.
The component consists of a text area that shows the current text (empty if it is a new note) and three buttons: a Save button (for adding or editing), a Cancel button, and a Delete button (represented by a trash icon). There is a character limit of 5000.
When the modal is opened by clicking on a note in the Note List Item, a GET request is made to /notes/id to load the necessary data for this component. This behavior is called edit mode and will change the interface accordingly. The Save button should call the PUT /note/id endpoint to send the edited text, while the Delete button will trigger the delete action. The Cancel button will only close the modal.
If the character limit of 5000 is exceeded, the Save button must be disabled, and a red text message must appear at the bottom of the modal indicating the problem: "The limit of a note is 5000."
If the save request returns a 413 error code, a tooltip must be shown with the message: "The limit of a note is 5000.".

![image](https://github.com/user-attachments/assets/5c4ad5e9-78f1-47b1-8c0a-b16a08dfa116)

When opened by a click on the new (plus icon) button, this component will be opened in the new state. In this state the text area should be empty **when** opened. 
The save button is only allowed to click if the text area is filled and the action will call POST /note, and send the text content. The cancel action will only close the modal and the delete button should not be showed.

![image](https://github.com/user-attachments/assets/5d159b62-74ee-4bc0-859e-742aacf4b227)

The component should show a load during the process to save both in add and edit mode, then close after a successful response. In case of any error, the error should be showed in the Error popup.

## Data Model

In this section, the model entity will be presented. The following image is a diagram representation of the application domain.

![image](https://github.com/user-attachments/assets/c5e2aa4e-429f-49a8-828b-ee7bb247d170)

All attributes are required, except for ‘createdAt’ and ‘updatedAt’, which are auto-populated by the application. These attributes must be filled when the entity is created and updated, respectively, with ‘updatedAt’ initially set to the same value as ‘createdAt’ upon creation.
There are two related entities in the model: User and Note. The User entity represents the owner of the note and, for the purposes of this document, only has an 'id' attribute (UUID type). There is no limit on the number of notes a user can have.
The Note entity represents the note itself, containing a reference to the owning user through the ‘userId’ attribute (UUID type) and storing the content of the note in the ‘content’ attribute (Text type, limited to 5KB).

## API & Web Server (Micro Service)

In this section, the REST API will be presented, including all required resources to manage the requests. It is important to note that a gateway application will be considered before the requests reach this API. This gateway application will validate the user session and credentials, passing only the user reference (an object with an ID attribute or just the ID referenced in the request header).

### Notes Resource (/notes)
#### Post
This request is responsible for creating a new note. It accepts the note body (note content) and, based on the user reference (from the forwarded header by the gateway), validates if the content is not empty and does not exceed 5000 characters. If either of these conditions is true, the application should return a 413 error code. If the request is valid, the application should create a new note in the database and return a 201 HTTP status. If the process fails, the application should return a 500 HTTP status.

#### Put /id
This request is responsible for updating a note. It accepts the note body (note content) and, based on the user reference (from the forwarded header by the gateway), validates if the content is not empty and does not exceed 5000 characters. If either of these conditions is true, the application should return a 413 error code. If the request is valid, the application should update the note in the database using the note ID and user ID, and return a 204 HTTP status. If the process fails, the application should return a 400 HTTP status.

#### Get
This request is responsible for listing all notes from a user. Using the referenced user in the header from the gateway, the application should retrieve the first 50 notes from the database and return them with a 200 HTTP status. This method accepts a page query parameter to paginate the request, with a maximum of 40 elements per page.
If no notes are found, the application should return an empty list with a 200 HTTP status.

#### Get /id
This request is responsible for retrieving a single note from a user. Using the referenced user in the header from the gateway, the application should fetch the requested note from the database using the note ID and the user ID. If found, it should return the note with a 200 HTTP status. If no note is found, it should return a 404 HTTP status.

#### Delete /id
This request is responsible for deleting/removing a single note. Using the referenced user in the header from the gateway, the application should delete the specified note from the database using the note ID and the user ID. If the delete action is successful, it should return a 200 HTTP status. If not, it should return a 400 HTTP status.



