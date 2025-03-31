## Table of Contents  
[Overview](#overview)  
[Loading Screen](#loading-screen)  
[Authentication Screen](#authentication-screen)  
[Sign Up Screen](#sign-up-screen)  
[Home Screen](#home-screen)  
[Map Screen](#map-screen)  
[Add Mood Screen](#add-mood-screen)  
[Personal Mood History Screen](#personal-mood-history-screen)  
[Profile Screen](#profile-screen)  
[Search User Screen](#search-user-screen)  
[Settings Screen](#settings-screen)  
[Offline Screen](#offline-screen)  

## Overview
<img width="879" alt="Screenshot 2025-03-31 at 4 52 57 PM" src="https://github.com/user-attachments/assets/1f74fedb-26a8-4866-bfd1-067f56e4297f" />
* Note: Red circles on taskbar will not be included in UI and are added to the diagram to provide clarity as to where user has selected to access this page

## Loading Screen
* ![image](https://github.com/user-attachments/assets/50df31aa-8ec0-4714-9e51-c7e75868068c)
* Accessed from: User opening the app
* Details:
  * Displays app logo and name on screen as user loads into the app upon opening

## Authentication Screen
![Login Screen](https://github.com/user-attachments/assets/92b1f3fb-b97b-4cf0-b934-ca87aa74ac7c)
* Accessed from: User signing into the app (for the first time?)
* Details:
  * Authentication provided by firebase
  * Provides added security so people can sign in with their University of Alberta accounts

## Sign Up Screen
![SignUp Screen](https://github.com/user-attachments/assets/28fcfd0a-3ed6-4e27-9c9a-3715a5284ea0)
* Accessed from: User joining the app for the first time
* Details:
  * Screen for user to add necessary app details when they are a new user
  * User enters name (first and last), username (unique, will require it to be unique and not proceed until user enters a unique one, will show error message), and role in the app (either a student or staff since description mentions both)
* User Stories:
  * US 03.01.01 : As a user, I want a profile with a unique username.
  * US 03.02.01 : As a user, I want to be able to search for other users.
  * US 03.03.01 : As a user, I want to view other users profile.

## Home Screen
![Home Screen](https://github.com/user-attachments/assets/9fd2cb0b-8860-43c7-8a43-e939995cae26)
![Mood Event Detail extended](https://github.com/user-attachments/assets/a55abb52-175d-4de9-8116-c724b8048dbb)
![Home Filter](https://github.com/user-attachments/assets/c68e95e4-aee9-4efe-898d-4fafdfd959ae)
![Comment Box](https://github.com/user-attachments/assets/86f7d109-eb37-46dc-90ef-7bc80eec824d)

* Accessed from: User joining app (first screen they see)
* Details:
  * Shows a list of mood events in reverse chronological order
  * Has filter button in top corner to allow user to filter by:
    * Most recent week, emotional state, and/or reason why (user filters by a specific word)
* User Stories:
  * US 05.03.01 : As a participant, I want to view as a list the 3 most recent
mood events of the participants I am granted to follow, sorted by date and time, in reverse
chronological order (most recent coming first).
  * US 05.04.01 : As a participant, I want to filter my mood following list to show only mood events that occurred in the most recent week. 
  * US 05.05.01 : As a participant, I want to filter my mood following the list to show only mood events with a particular emotional state.
  * US 05.06.01 : As a participant, I want to filter my mood following list to show only mood events whose reason why text contains a given word.


## Map Screen
![Map Screen](https://github.com/user-attachments/assets/4baefac4-7eb0-426c-86cb-9cb710c47f36)
![Filter Map Mood Events](https://github.com/user-attachments/assets/a57adc8e-312c-4051-a611-a63c0b19fff3)

* Accessed from: User selecting map icon on taskbar
* Details:
  * Automatically shows all events within the last ???
  * Filter button in top corner that allows user to filter based on:
  * Mood type, location, and/or date and time
  * Moods appear on the map as a colored dot (colors listed below in Add Mood Screen section)
* User Stories:
  * US 06.02.01 : As a participant, I want to see a map of the mood events (showing their emotional states) from my filtered mood history list    (that have locations).
  * US 06.03.01 : As a participant, I want to see a map of the mood events (showing their emotional states and the username) from my filtered mood following list (that have locations). 
  * US 06.04.01 : As a participant, I want to see a map of the most recent mood event of every participant (showing their emotional states) if the event has a location and is within 5 km of my current location.


## Add Mood Screen
![Add Mood Screen](https://github.com/user-attachments/assets/9f9a3f0e-7843-4da8-8bf7-4aef1b9115cb)
* Accessed from: User selecting plus icon from taskbar
* Details:
  * Emotional state details:
    * Anger (red, 😡)
    * Confusion (orange, 🤨)
    * Fear (purple, 😨)
    * Disgust (green, 🤮)
    * Happiness (yellow, 😀)
    * Sadness (blue, 😢)
    * Shame (grey, 😔)
    * Surprise (pink, 😲)
  * User is able to add a mood with the following details:
    * Current date and time (required)
    * Emotional state (one of the listed above, required)
    * Trigger (optional)
    * Social situation (alone, with one person, with two to several people, with a crowd, optional)
    * Reason (required)
    * Photograph (maximum 65536 bytes, required)
    * Current location (optional)
* User Stories:
  * US 01.01.01 : As a participant, I want to add a mood event to my mood history, each event with the current date and time, a required emotional state, optional trigger, and optional social situation. 
  * US 01.02.01 : As a participant, I want the emotional states to include at least: anger, confusion, disgust, fear, happiness, sadness, shame, and surprise. 
  * US 01.03.01 : As a participant, I want consistent emoticons and colors to depict and distinguish the emotional states in any view. 
  * US 02.01.01 : As a participant, I want to express the reason why for a mood event using a brief textual explanation (no more than 20 characters or 3 words). 
  * US 02.02.01 : As a participant, I want to express the reason why for a mood event using a photograph. 
  * US 02.03.01 : As a system administrator, I want the storage for each photographic image to be under 65536 bytes. 
  * US 02.04.01 : As a participant, I want to specify the social situation for a mood event to be one of: alone, with one other person, with two to several people, or with a crowd.
  * US 06.01.01 : As a participant, I want to optionally attach my current location to a mood event.


## Personal Mood History Screen
![Personal Mood History](https://github.com/user-attachments/assets/3c06dec0-b038-433f-b34d-46896ed7db39)
![History Extended View](https://github.com/user-attachments/assets/6674dcdb-eb94-49c4-99e9-033357c5a057)
![Analytics WOW factor](https://github.com/user-attachments/assets/19ac698c-5721-4d10-aa51-0aa18172b7ad)
![Edit Mood Screen](https://github.com/user-attachments/assets/55578e3e-5e02-4617-9897-42301ab3e28e)
![Comment Box](https://github.com/user-attachments/assets/fd968bc7-3ce7-4e31-b64a-f801eb2bcf2c)
![Filter History Menu](https://github.com/user-attachments/assets/070345d8-cdc9-42a5-b3cd-5049702fd5a8)

* Accessed from: User selecting storage icon from taskbar
* Details:
    * Shows all mood histories of the user sorted in reverse chronological order (most recent coming first)
    * User can filter by:
      * Most recent week, emotional state, and/or reason why with a certain word
    * User can click on a mood and:
      * See all mood event details (as listed above in Add Mood Screen)
      * Edit mood (with edit icon or swiping)
      * Delete a mood (shows message "Are you sure you want to delete")
* User Stories:
  * US 04.01.01 : As a participant, I want to view as a list my mood history, sorted by date and time, in reverse chronological order (most recent coming first). 
  * US 04.02.01 : As a participant, I want to filter my mood history list to show only mood events that occurred in the most recent week. 
  * US 04.03.01 : As a participant, I want to filter my mood history list to show only mood events with a particular emotional state. 
  * US 04.04.01 : As a participant, I want to filter my mood history list to show only mood events whose reason why text contains a given word.
  * US 01.04.01 : As a participant, I want to view a given mood event and all its available details. 
  * US 01.05.01 : As a participant, I want to edit the details of a given mood event of mine. 
  * US 01.06.01 : As a participant, I want to delete a given mood event of mine.
  * US 01.07.01 : As a participant, I want to be able to post private or public mood
events. (Public events can seen by all participants, private mood events are for personal
journaling)
* US 05.07.01: As a participant, I want to be able to comment on a specific mood
event.
* US 05.07.02: As a participant, I want to view all comments on a given mood event


## Profile Screen
![Profile Screen](https://github.com/user-attachments/assets/eac37c31-e738-4d03-8562-c38cf54baf40)
* Accessed from: User selecting profile icon from taskbar
* Details:
  * User can view how their profile would look to others when they are searched and selected by another user
  * This user perspective view allows them to select settings and access personal account settings
  * User can view their followers, following, follow requests, and moods for today
  * Also represents general profile format for all users
* User Stories:
  * US 05.02.02: As a participant, I want to view all users who have requested to
follow me.

## Search User Screen
![Search Users Screen](https://github.com/user-attachments/assets/ec02c04e-7479-4edc-9f42-6fe263bc3638)
* Accessed from: User selecting search icon on home page
* Details:
  * Allows user to search up other users through their unique username
* User Stories:
  * US 05.01.01 : As a participant, I want to ask another participant to follow their most recent mood event. 
  * US 05.02.01 : As a participant, I want to grant another participant permission to follow my most recent mood event. 


## Settings Screen
![Settings Screen](https://github.com/user-attachments/assets/2f027b72-0398-431a-92f8-4783103fa9ee)
* Accessed from: User selecting settings icon from profile
* Details:
    * Allows user to edit profile picture, edit name, edit status, and delete account

## Offline Screen
![Offline Screen](https://github.com/user-attachments/assets/7cfdb22f-2b1f-4170-ab36-b116a413632c)
* Accessed from: User joining with no internet connection
* Details:
  * Appears when user joins the app without internet connection or loses connection while using the app
  * User is still able to add, edit, or delete a mood and changes are synced when connected to internet again
* User Stories:
  * US 07.01.01 : As a participant, I want to add, edit, or delete a mood event while offline, and have any of these changes synchronized once I get connectivity.