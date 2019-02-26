# MVP List
Disclone, a Discord clone, is a VOIP (Voice over Internet Protocol) service that allows users to create free servers and form communities around specific topics of interest.

## 1. Hosting on Heroku (02/26/19)
 
## 2. New account creation, login, and guest/demo login (02/27/19, 3 days)
 * Splash page has link to demo the chat-app, sign-up/sign-in
 * Users can sign-up, sign-in, and sign-out
 * Users can use demo-login to experience the site
 * Users can't access features (joining & creating servers, etc.) without signing in

## 3. Create Servers and render Server Index (03/02/19, 3 days)
 * Logged-in users can create servers
 * Logged-in users default to their "home server"
 * Smooth, bug-free navigation between front-end routes to navigate to servers
 * Use Create (CRUD function) to persist new servers to back-end
 * Use Read (CRUD function) to query relevant servers for logged-in user
 * Adequate and appropriate seeds to demonstrate feature
 * Adequate styling

## 4. Create channels within servers and render Channel Index for each server (03/05/19, 2 days)
 * Logged-in users can create channels within servers
 * Logged-in users default to a "general channel"
 * Smooth, bug-free navigation between front-end routes to swap between channels
 * Use Create (CRUD function) to persist new channels to back-end
 * Use Read (CRUD function) to query relevant channels for each server of a logged-in user
 * Adequate and appropriate seeds to demonstrate feature
 * Adequate styling

## 5. Display profile page and individual server pages (03/08/19, 2 days)
 * Logged-in users can view their main profile page which include direct-message channels and users subscribed to the same servers
 * Logged-in users can view the servers they are subscribed to as well as channels within said servers

## 6. Production README (03/09/19, 0.5 days)