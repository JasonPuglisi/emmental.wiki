## 1. How do you prevent XSS is this step when displaying the username of the user who uploaded the video?

Where convenient, we use a unique UUID to identify a user instead of their username. When usernames are displayed, they are sanitized by Flask before being placed anywhere on the page. To parse HTML, scripts, or other data in a username, we would need to specifically tell Flask that the username is safe to display in its raw form (we don't do this). Additionally, users are only allowed to create alphanumeric usernames. This is enforced on the backend as an initial step against preventing XSS, even though it would not help if someone is able to edit a database entry.

## 2. How do you ensure that users can’t delete videos that aren’t their own?

Before a video is deleted, the backend fetches the UUID of the user who uploaded the video from the database. The backend then checks the UUID of the current logged-in user against this uploader. If the two UUIDs do not match exactly, the backend throws an error back to the user and takes no action.