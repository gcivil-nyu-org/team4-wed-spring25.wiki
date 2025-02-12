# High-Level Context Diagram
  
![Team 4 Context Diagram ](https://github.com/user-attachments/assets/51a8eeb6-eb37-4df9-86ac-acb779d5d778)

# User Personas
## Registered Users
Registered users can discover and filter nearby dog parks based on amenities, such as fenced areas, water stations, and parking. They can read reviews and upload their own experiences, share photos, and leave feedback about park conditions. Users can also create profiles for their dogs, connect with other pet owners for meet-ups, and track their dog’s activities. Additionally, they can report issues or safety concerns at parks to keep the community informed.

## General Public
Non-registered users can browse the app’s basic features, including park locations and general information. They can see park details like hours, amenities, and proximity, but they won’t be able to leave reviews, create dog profiles, or access social features like meetups and event notifications without registering.

## Administrator
Admins can temporarily suspend or permanently ban user accounts for violating community guidelines. They can send warnings, reset passwords, and manage reported users based on their violation history. Admins can review and remove inappropriate content or users, and restore them if removed by mistake.

Admins can create, edit, or delete site-wide announcements, pin them, and notify users of any changes. They also manage park data by adding new parks, editing details, and deleting outdated or duplicate entries to ensure accurate information is available.

# Epics

## General Public and Registered Users

### Search and Browse Park Information
- As a user, I want to be able to search for parks based on location (zip code), distance, amenities, and park size to find the suitable place for my dog.
- As a user, I want to see an interactive map with all dog-friendly parks marked, so I can visually explore available options.
- As a user, I want to access detailed park information, including operating hours, size, parking availability, and park rules, to plan my visit effectively.
- As a user, I want to filter parks by specific conditions (e.g., fenced areas, water fountains, ground types etc.) to find parks that match my dog’s needs.
- As a user I want to see real-time updates or alerts about park closures, events, and maintenance issues, so I can avoid unnecessary trips.
- As a user, I want to check if a park has temporary restrictions (e.g., seasonal rules, special weather advisories) to avoid any violations.
- As a user, I want to see real-time park crowd levels and the number of dogs currently present so that I can choose the best time to visit.
- As a user, I want to see a 3D map or street view of the park to get a better sense of the layout before visiting.
  
Registered User Only:
- As a user, I want to save my favorite parks so that I can quickly access them later.

## Registered Users and Administrators
### Account Registration
- As a user/administrator, I want to be able to create an account using email username and password so that I can access personal features on the app
- As a user/administrator, I want to be required to set a strong password to secure my account
- As a user/administrator, I want to be able to create a unique username so that I can uniquely identify my profile and account
- As a user/administrator, I alternatively want to be able to sign up using my Google account so I can register quickly without having to create a username and password
- As a user/administrator, I want to be able to log in to my account using details provided during registration
- As a user/administrator, I want to be able to reset my account via email if I forget my details

Administrators Only:
- As an administrator, when I create my account, I want to be able to indicate that I am creating an admin account for administrative purposes. 
- As an administrator, I want my admin account to have admin privileges so that I can provide admin services to the app.
- As an administrator, I want to be able to approve or deny new administrator account applications


## Registered Users

### Dog Playdate and Meet-up Scheduling
- As a registered user, I want to create a playdate event by selecting a park, date, and time so that I can invite other dog owners.
- As a registered user, I want to RSVP to scheduled playdates so that I can confirm my attendance and coordinate with others.
- As a registered user, I want to browse upcoming playdates in parks near me so that I can join meetups that fit my schedule.
- As a registered user, I want to filter playdates based on dog size, breed, or activity level so that I can find the best match for my dog.
- As a registered user, I want to receive notifications and reminders for upcoming playdates so that I don’t miss out.
- As a registered user, I want to send messages to attendees of a playdate so that we can coordinate logistics.

### Review and Comment Section/Feedback System
- As a registered user, I want to leave reviews on parks, sharing my experiences with other dog owners.
- As a registered user, I want to edit or delete my previous reviews so that I can update my experience if conditions change. 
- As a registered user, I want to report inappropriate reviews or comments so that the platform remains respectful and useful.
- As a registered user, I want to read reviews and comments from other dog owners about park conditions, so I can make informed decisions.
- As a registered user, I want to comment on other users’ reviews to discuss park conditions and share additional experiences.
- As a registered user, I want to like or mark helpful reviews so that others can quickly find valuable information.
- As a registered user, I want to receive notifications when someone replies to my review or comment, so I can stay engaged in discussions.
- As a registered user, I want to rate parks using a star system to help other users quickly assess park quality.

### Chat Feature DM 
- As a user, I want to send direct messages to other users so that I can coordinate dog meetups.
- As a user, I want to receive notifications when someone messages me so that I don’t miss important conversations.
- As a user, I want to create group chats with multiple users so that I can organize group dog meet-ups at the park.
- As a user, I want to block or report another user in the chat so that I can avoid inappropriate or harmful interactions.
- As a user, I want to search for specific messages in my chat history so that I can find important information quickly.

### Safety and Incident Reporting 
- As a registered user, I want to submit a report detailing the location, time, and nature of an incident so that admins and other users are aware.
- As a registered user, I want to upload images or videos as evidence so that my report is more credible.
- As a registered user, I want the option to report incidents anonymously so that I feel safe raising concerns.
- As a registered user, I want to track the status of my report so that I know if action is being taken.

### Pet Profile Creation 
- As a user, I want to be able to create a profile for myself so that I can record my personal information and engage with the community.
- As a user, I want to be able to update my profile information so that I can keep my details accurate and up to date
- As a user, I want to upload a profile picture so that other users can recognize and engage with me more easily
- As a user, I want to be able to delete my profile so that I can remove my presence from the platform if I no longer wish to use it. Deleting my profile will have a cascading effect on my pet’s profile. And my comments should then be changed to anonymous and retained. 
- As a user, I want to be able to create a profile for my pet(s) so that I can show my pet’s details and engage with the community.
- As a user, I want to upload a picture of my pet so that others can see what my pet looks like.
- As a user, I want to be able to add my pet’s breed, age, and characteristics so that I can share relevant details with the community (be able to filter by these traits)
- As a user, I want to be able to edit my pet’s profile….up to date
- As a user, I want to indicate whether my pet is available for playdates, meetups, so that I can connect with other pet owners accordingly
- As a user, I want to be able to delete my pet’s profile so I can remove my pet’s presence if I no longer wish my pet to use it. User profile is retained. 

## Administrator

### User Management 
- As an administrator, I want to be able to temporarily suspend user accounts that violate community guidelines so that I can enforce policies without permanently removing users. 
- As an administrator, I want to be able to permanently ban user accounts who repeatedly violate community guidelines so that I can prevent harmful behavior on the platform. 
- As an administrator, I want to be able to send messages/warnings to users who violate guidelines so that I can give them an opportunity to correct their behaviors. 
- As an administrator, I want to be able to reset user passwords upon request so that I can assist users who are locked out of their accounts. 
- As an administrator, I want to be able to see a list of users who have been reported for misconduct so that I can review their behavior based on how long ago they were reported and how many times they were reported so that the admin can take appropriate actions. 

### Moderate Posts 
- As an administrator, I want to review reported comments/users so that I can determine if the reported content violated community guidelines.
- As an administrator, I want to be able to remove content and/or users in violation of guidelines so that I can keep our App safe for others.
- As an administrator, I want to be able to restore content and unban users in cases where content and/or user was incorrectly removed

### Create Announcements 
- As an administrator, I want to be able to create site wide announcements so that I can deliver information to users
- As an administrator, I want to be able to edit announcements so that changes can be made in the case that there are errors or amendments to announcements
- As an administrator, I want to be able to delete or have an announcement be automatically deleted (at specific time or after time period) so that outdated information won't be displayed to users
- As an administrator, I want to be able to pin announcements so that they remain visible to users
- As an administrator, I want to be able to send notifications to users when an announcement is created/edited/manually removed so that users are immediately informed

### Park Data Management 
- As an admin, I want to create new park entries in the database so that users can access the most up-to-date information about dog-friendly parks.
- As an admin, I want to edit existing park details, such as operating hours and amenities, so that users can rely on accurate park information.
- As an admin, I want to delete outdated or duplicate park entries so that the app only displays valid data.