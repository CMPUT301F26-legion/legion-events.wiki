# User Interface Mockups

CampLot UI mockups and storyboards, made in Figma (Material Design 3, Android).
Screens are labelled S01 to S21 and storyboards F1 to F9. Each screen and flow lists the user stories it covers.
Click any image to open it at full size.

---

## Screen Descriptions

### Entrant Screens (S01 to S11)
S01 Welcome, S02/S03 Explore (search and results), S04 Campsite details, S06 My lotteries, S07 Notifications, S08 Choose campsite and dates, S09 Reservation confirmation, S10 My reservations, S10b Reservation details, S10c Rate your stay, S11 Profile and settings.
S11 is also how users reach the owner and admin screens: "Manage my campsites" opens the owner dashboard (S12) for every user, since owning a campsite is not a separate role, and "Admin dashboard" opens S19 for admins only.
S04 has a lottery box with the registration dates, number of winners, and waitlist spaces left; "Join lottery" joins the waiting list once. S06 lists every lottery entry (on the waiting list, left, selected, or not selected) and offers "Leave waiting list" only while registration is open. S07 also shows notices that owners send to a waiting list you joined.

![Entrant screens S01 to S11](images/mockups/mockups-entrant-S01-S11.png)

### Extra Entrant Screens and Accessibility (WOW feature)
S02b Search filters, S04b Campsite location map, S05 QR code scanner, S06b Joined waiting list, S08b Review and accept rules, S11b Accessibility settings, S11c Accessibility applied.
S06b shows "You joined the waiting list. Good luck in the draw!" and a "View my lotteries" link; leaving is done on S06.

![Extra entrant screens and accessibility](images/mockups/mockups-extra-entrant.png)

### Campsite Owner Screens (S12 to S18)
S12 Owner dashboard, S13 Add or edit campsite, S14 Campsite details and QR code, S15 Create or edit lottery, S16 Lottery management, S17 Owner reservations, S18 Owner notifications.
S18 sends a notice (up to 1000 characters) to everyone on one of the owner's lottery waiting lists, and its Sent history lists every notice with its lottery, date, and recipient count. S17's Active bookings have a **Message** button that opens a private chat with that booking's entrant (US 02.12.01); owners can only start a chat with an entrant who has a requested or confirmed booking at their campsite. Shared lotteries (US 02.04.08): on S15 an owner can invite other owners' campsites, and the invited owner accepts or declines on the Lotteries tab under Invitations.

[![Owner screens S12 to S18](images/mockups/mockups-owner-S12-S18.png)](images/mockups/mockups-owner-S12-S18.png)

### Admin Screens (S19 to S20)
S19 Browse and remove campsites, profiles and images. S20 Notification and message logs.
Admins open S19 from "Admin dashboard" on S11 and can still use the entrant and owner screens. The admin bottom bar has Campsites, Profiles, Images, Ratings, and Logs tabs.
- **Campsites (US 03.04.01):** every listing, including removed ones, with search by name, location, or owner.
- **Campsite details (US 03.01.01):** "Remove listing" asks for confirmation, then hides the campsite from search. The owner cannot list it again.
- **Profiles (US 03.05.01, 03.02.01, 03.07.01):** every user labelled Admin, Owner, or Entrant, with search. Each card has one button. A user with active campsites gets "Remove owner", which disables the account and removes all of their campsites, so no listing outlives its owner. Everyone else gets "Remove profile", which disables the account. A removed user's open app switches to "Account disabled" right away. Admin accounts cannot be removed.
- **Images (US 03.06.01, 03.03.01):** every uploaded campsite photo and profile picture, with who uploaded it. "Remove image" asks for confirmation, then deletes it everywhere it is shown.
- **Ratings (US 03.09.01, 03.10.01):** every campsite rating with its star score and review. "Remove rating" deletes the score and the review and updates the campsite's average. "Remove review" deletes only the written review; the score stays.
- **S20 Logs (US 03.08.01, 03.12.01):** a Notifications tab with every lottery result, cancellation, and owner notice sent to entrants, and a Messages tab with every message an owner sent to an entrant, newest first, with sender, recipient, and time.

[![Admin screens S19 to S20](images/mockups/mockups-admin-S19-S20.png)](images/mockups/mockups-admin-S19-S20.png)

### Dialogs and States (S21)
All confirmation dialogs, error states and alternate outcomes (19 states).
#13 Profile deletion says only "Your profile will be removed. This cannot be undone." Deleting also releases the user's waiting list entries, lottery wins, and upcoming stays (#145).
#2 Leaving asks "Leave waiting list?" with Stay and Leave buttons.

![S21 dialogs and states](images/mockups/mockups-S21-dialogs.png)

---

## Final App Screens (November 30)

The Figma mockups above were drawn before Part 4 was finished. These screenshots of the final app show the screens that changed in Part 4: shared lotteries on S15, "End registration now" on S16, the Message button on S17, the S19 Images tab, the S20 logs with Notifications and Messages tabs, Message owner and Open in Maps on S04, the profile picture and Accessibility settings link on S11, and the Messages and Chat screens. The screenshots use test data. S10c also has an optional written review box (US 01.13.02), and S19 has a Ratings tab with "Remove rating" and "Remove review" (US 03.09.01, 03.10.01), described in Admin Screens above.

[![Final owner screens](images/mockups/final-owner.png)](images/mockups/final-owner.png)

[![Final admin screens](images/mockups/final-admin.png)](images/mockups/final-admin.png)

[![Final entrant screens](images/mockups/final-entrant.png)](images/mockups/final-entrant.png)

## Storyboard Use Case Flows

### F1 Campsite Discovery
Search → Filters → Results → Campsite Details → Map. Also QR Scanner → Campsite Details.
Alternatives: no results, invalid QR code.
User stories: US 01.01.01, 01.01.02, 01.01.03, 01.01.04, 01.01.05, 01.12.01

<a href="https://github.com/user-attachments/assets/435f2f67-5652-4df5-99f4-77bf075105a6"><img alt="F1 Campsite Discovery" src="https://github.com/user-attachments/assets/435f2f67-5652-4df5-99f4-77bf075105a6" /></a>

### F2 Join Waiting List
Campsite Details → Join → Joined → My Lotteries → Leave.
Alternatives: waiting list full, registration closed.
User stories: US 01.01.06, 01.02.01, 01.02.02, 02.04.07, 02.05.01

<a href="https://github.com/user-attachments/assets/6f583873-14ab-4bed-91af-816bb7e846e8"><img alt="F2 Join Waiting List" src="https://github.com/user-attachments/assets/6f583873-14ab-4bed-91af-816bb7e846e8" /></a>

### F3 Lottery and Booking
Registration ends → Automatic draw → Winner notification → Choose dates → Accept rules → Confirm reservation.
Alternatives: not selected, offer expired, offer declined, dates already booked.
User stories: US 02.05.01, 01.03.01, 01.03.02, 01.04.01, 01.04.02, 01.04.03, 02.11.01, 01.05.01, 01.05.02

<a href="https://github.com/user-attachments/assets/0be47daf-17a8-453d-9bce-c4b2b3caacc7"><img alt="F3 Lottery and Booking" src="https://github.com/user-attachments/assets/0be47daf-17a8-453d-9bce-c4b2b3caacc7" /></a>

### F4 Reservation Management
My Reservations → Reservation Details → Cancel → Confirmation.
Alternatives: keep reservation, download CSV.
User stories: US 01.06.01, 01.06.02, 01.07.01, 01.07.02, 01.13.01, 01.13.02, 01.14.01 (rate and review a past stay on S10c; message the owner from S04)

<a href="https://github.com/user-attachments/assets/7328fc19-2860-4f8e-a809-cbc025b87282"><img alt="F4 Reservation Management" src="https://github.com/user-attachments/assets/7328fc19-2860-4f8e-a809-cbc025b87282" /></a>

### F5 Profile and Accessibility
Profile → Edit details → Save. Profile → Accessibility settings → Preview → Save.
Also: turn off notifications, delete profile.
User stories: US 01.07.03, 01.08.01, 01.08.02, 01.09.01, 01.10.01, 01.11.01, WOW Accessibility Mode

<a href="https://github.com/user-attachments/assets/dbc8b70e-7c46-4c09-8e9a-c9b2b75f5bbc"><img alt="F5 Profile and Accessibility" src="https://github.com/user-attachments/assets/dbc8b70e-7c46-4c09-8e9a-c9b2b75f5bbc" /></a>

### F6 Owner Creates Campsite
Owner Dashboard → Add Campsite → Enter Details → Save → View Campsite → Generate QR.
Alternative: required field missing.
User stories: US 02.01.01, 02.01.02, 02.01.04, 02.02.01, 02.03.01

<a href="https://github.com/user-attachments/assets/1f1bec9e-b1cb-4834-bfb0-4632ad7e162a"><img alt="F6 Owner Creates Campsite" src="https://github.com/user-attachments/assets/1f1bec9e-b1cb-4834-bfb0-4632ad7e162a" /></a>

### F7 Owner Creates Lottery
Owner Dashboard → Create Lottery → Select Campsites → Set Periods → Set Winner Count → Publish → Waiting List → Automatic Draw → Winners List.
Alternative: fewer entrants than winners.
User stories: US 02.04.01 to 02.04.08, 02.05.01, 02.09.01 (S15 can invite other owners' campsites into a shared lottery)

[![F7 Owner Creates Lottery](images/mockups/storyboard-F7.png)](images/mockups/storyboard-F7.png)

### F8 Owner Manages Reservations
Owner Reservations → View Booking → Reject → Confirm. Also Send Notice (S18), and Message on an active booking in S17 to chat with its entrant.
User stories: US 02.06.01, 02.07.01, 02.08.01, 02.10.01, 02.10.02, 02.12.01

<a href="https://github.com/user-attachments/assets/37dd54f2-ed95-4a69-8279-7ff83ed6e549"><img alt="F8 Owner Manages Reservations" src="https://github.com/user-attachments/assets/37dd54f2-ed95-4a69-8279-7ff83ed6e549" /></a>

### F9 Admin Moderation
Browse Campsites → Select → Remove → Confirm. Also browse and remove profiles, view logs, switch roles.
User stories: US 03.01.01, 03.02.01, 03.03.01, 03.04.01, 03.05.01, 03.06.01, 03.07.01, 03.08.01, 03.09.01, 03.10.01, 03.11.01, 03.12.01

<a href="https://github.com/user-attachments/assets/5a0c6adc-0946-4096-979d-4b26a902b827"><img alt="F9 Admin Moderation" src="https://github.com/user-attachments/assets/5a0c6adc-0946-4096-979d-4b26a902b827" /></a>

---

## Requirements Coverage

### Entrant (US 01)
| User story | Requirement | Screens | Storyboard |
|---|---|---|---|
| US 01.01.01 | Search for campsites | S02, S02b | F1 |
| US 01.01.02 | Filter by location, date and number of guests | S02b | F1 |
| US 01.01.03 | See a list of campsites based on filters | S02, S21 #17 | F1 |
| US 01.01.04 | See summary: name, location, max occupancy, rating | S02 | F1 |
| US 01.01.05 | See details of a campsite | S04, S04b | F1 |
| US 01.01.06 | Join an active lottery from campsite details | S04, S06b | F2 |
| US 01.02.01 | Join the waiting list for a campsite lottery | S04, S06b, S06, S21 #1 | F2 |
| US 01.02.02 | Leave the waiting list | S06, S21 #2 | F2 |
| US 01.03.01 | Notification when I win the lottery | S07, S21 #5 | F3 |
| US 01.03.02 | Notification when I lose the lottery | S07, S21 #6 | F3 |
| US 01.04.01 | See available dates I can reserve after winning | S08, S21 #9 | F3 |
| US 01.04.02 | Choose campsite and dates in a multiple campsite lottery | S08 | F3 |
| US 01.04.03 | Decline a reservation offer | S07, S08, S21 #7, S21 #8 | F3 |
| US 01.05.01 | Receive confirmation of my reservation | S09 | F3 |
| US 01.05.02 | Receive reservation by notification or CSV | S09, S07 | F3 |
| US 01.06.01 | View my active reservations | S10 | F4 |
| US 01.06.02 | View my past reservations | S10 | F4 |
| US 01.07.01 | Cancel my reservation | S10b, S21 #11 | F4 |
| US 01.07.02 | Cancellation confirmation by notification or CSV | S10b, S21 #11 | F4 |
| US 01.07.03 | Update name, email and phone on my profile | S11 | F5 |
| US 01.08.01 | Delete my profile | S11, S21 #13 | F5 |
| US 01.09.01 | Identified by device, no username or password | S01, S11 | F5 |
| US 01.10.01 | Opt out of notifications | S11 | F5 |
| US 01.11.01 | See app policy and guidelines | S01, S11 | F5 |
| US 01.12.01 | View campsite details by scanning QR code | S05, S21 #15, S21 #16 | F1 |
| US 01.13.01 | Give a rating for a campsite | S10, S10c | F4 |
| US 01.13.02 | Post a review for a campsite | S10c, S04 | F4 |
| US 01.08.02 | Add, update, or remove my profile image | S11 | F5 |
| US 01.14.01 | Message the campsite owner for a reservation I have | S04, Messages, Chat | F4 |
| WOW | Accessibility Mode: colour blind, text size, control size | S11b, S11c, S21 #19 | F5 |

### Campsite Owner (US 02)
| User story | Requirement | Screens | Storyboard |
|---|---|---|---|
| US 02.01.01 | Register my campsite with the app | S12, S13 | F6 |
| US 02.01.02 | Provide name, location, description, occupancy, map location, optional image, tags | S13 | F6 |
| US 02.01.03 | Update details about my campsite | S14, S13 | F6 |
| US 02.01.04 | View details of my campsite | S14 | F6 |
| US 02.02.01 | System generates a unique QR code linking to the campsite | S14 | F6 |
| US 02.03.01 | View a list of my campsites | S11, S12 | F6, F7 |
| US 02.04.01 | List my campsite in a lottery for a certain period | S15 | F7 |
| US 02.04.02 | List multiple campsites in one lottery | S15 | F7 |
| US 02.04.03 | Set a registration period | S15 | F7 |
| US 02.04.04 | Set a booking period | S15 | F7 |
| US 02.04.05 | Set the number of lottery winners | S15 | F7 |
| US 02.04.06 | Update my campsite lottery listing | S16, S15 | F7 |
| US 02.04.07 | Optionally set a waitlist capacity | S15, S21 #3 | F7, F2 |
| US 02.04.08 | List my campsites with other owners' campsites in one lottery | S15, Lotteries tab (Invitations) | F7 |
| US 02.05.01 | System automatically draws winners after registration ends | S15, S16 | F7, F3 |
| US 02.06.01 | View currently booked dates for my campsite | S17 | F8 |
| US 02.07.01 | View active reservations | S17 | F8 |
| US 02.07.02 | View past reservations | S17 | F8 |
| US 02.07.03 | View cancelled reservations | S17 | F8 |
| US 02.08.01 | Reject a reservation | S17, S21 #12 | F8 |
| US 02.09.01 | View entrants on the lottery waitlist | S16 | F7 |
| US 02.10.01 | Send notifications to waitlist entrants | S18, S07 | F8 |
| US 02.10.02 | View all notifications I have sent | S18 | F8 |
| US 02.11.01 | Entrants confirm they read rules before reserving | S13, S08b, S21 #10 | F6, F3 |
| US 02.12.01 | Message a user who is reserving my campsite | S17, Chat | F8 |

### Admin (US 03)
| User story | Requirement | Screens | Storyboard |
|---|---|---|---|
| US 03.01.01 | Remove registered campsites | S19 Campsite Details, S21 | F9 |
| US 03.02.01 | Remove profiles | S19 Profiles, S21 #14 | F9 |
| US 03.03.01 | Remove images | S19 Images, S21 | F9 |
| US 03.04.01 | Browse campsites | S19 Campsites | F9 |
| US 03.05.01 | Browse profiles | S19 Profiles | F9 |
| US 03.06.01 | Browse uploaded images | S19 Images | F9 |
| US 03.07.01 | Remove campsite owners that violate policy | S19 Profiles, S21 #14 | F9 |
| US 03.08.01 | Review logs of all notifications | S20 | F9 |
| US 03.11.01 | Act as owner or entrant with admin profile | S11, S19 profile menu | F9 |
| US 03.12.01 | Review logs of owner to entrant messages | S20 | F9 |
| US 03.09.01 | Remove campsite ratings that violate app policy | S19 Ratings, S21 | F9 |
| US 03.10.01 | Remove campsite reviews that violate app policy | S19 Ratings, S21 | F9 |
