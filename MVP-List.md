# MVP List
Disclone, a Discord clone, is a VOIP (Voice over Internet Protocol) service that allows users to create free servers and form communities around specific topics of interest.
 
## 1. New account creation, login, and guest/demo login (02/26/19, 2 days)
 * Splash page has link to demo the chat-app, sign-up/sign-in
 * Users can sign-up, sign-in, and sign-out
 * Users can use demo-login to experience the site
 * Users can't access features (joining & creating servers, etc.) without signing in

## 2. Hosting on Heroku (02/28/19, 0.5 days)

## 3. Create Servers and render Server Index (02/28/19, 2 days)
 * Logged-in users can create servers
 * Logged-in users default to their "home server"
 * Smooth, bug-free navigation between front-end routes to navigate to servers
 * Use Create (CRUD function) to persist new servers to back-end
 * Use Read (CRUD function) to query relevant servers for logged-in user
 * Adequate and appropriate seeds to demonstrate feature
 * Adequate styling

## 4. Create channels within servers and render Channel Index for each server (03/02/19, 2 days)
 * Logged-in users can create channels within servers
 * Logged-in users default to a "general channel"
 * Smooth, bug-free navigation between front-end routes to swap between channels
 * Use Create (CRUD function) to persist new channels to back-end
 * Use Read (CRUD function) to query relevant channels for each server of a logged-in user
 * Adequate and appropriate seeds to demonstrate feature
 * Adequate styling

## 5. Live Chat (03/04/19, 2 days)
 * Logged-in users can send messages within channels
 * Smooth, bug-free navigation between front-end routes to swap between channels
 * Use Create (CRUD function) to persist new messages to back-end
 * Use Read (CRUD function) to query relevant messages and display within a selected channel that a logged-in user has navigated to
 * Adequate and appropriate seeds to demonstrate feature
 * Adequate styling

## 6. Direct Messaging (03/06/19 1 day)
 * Logged-in users can send "direct messages" within private channels in their "home server"
 * Smooth, bug-free navigation between front-end routes to swap between private channels
 * Use Create (CRUD function) to persist new messages to back-end
 * Use Read (CRUD function) to query relevant messages and display within a selected private channel within a logged-in user's "home server"
 * Adequate and appropriate seeds to demonstrate feature
 * Adequate styling

## 7. Production README (03/07/19, 0.5 days)