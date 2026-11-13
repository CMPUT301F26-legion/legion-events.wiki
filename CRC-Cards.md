# CRC Cards

CRC cards for the CMPUT 301 project. Each card matches a class in the code, except Reservation, BookedNight, OwnerMessage, and Rating, which are planned for later parts.

---

## UserProfile

| Responsibilities | Collaborators |
|---|---|
| 1. Keep the user ID, name, email, phone, notification setting, and photo ID. | ProfileRepository |
| 2. Remember if the account is disabled. | UserRepository |
| 3. Hold the account role (user or admin). Any account can own campsites and enter lotteries. | Campsite |
|  | Reservation |
|  | Photo |

---

## Campsite

| Responsibilities | Collaborators |
|---|---|
| 1. Keep name, location, GPS point, guest limit, price, rules, tags, rating, and photo ID. | UserProfile |
| 2. Keep which nights the owner made available. | CampsiteQr |
| 3. Show info to entrants, and allow its owner to edit it. | Lottery |
|  | Photo |
|  | CampsiteRepository |
|  | CampsiteDetailsRepository |
|  | OwnerCampsiteRepository |
|  | Reservation |
|  | BookedNight |
|  | Rating |

---

## CampsiteQr

| Responsibilities | Collaborators |
|---|---|
| 1. Turn a campsite ID into the text of its unique QR code. | Campsite |
| 2. Read a campsite ID from scanned text and reject codes that are not campsite links. | OwnerCampsiteController |
|  | QrScanController |

---

## Lottery

| Responsibilities | Collaborators |
|---|---|
| 1. Keep the owner, up to 8 campsite IDs, registration start/end, booking start/end, winner count, and waitlist limit. | Campsite |
| 2. Keep the entrant count and whether joining is open. | WaitlistEntrant |
| 3. Remember whether winners were drawn so the draw happens only once. | BookingOffer |
|  | OwnerNotice |
|  | LotteryRepository |
|  | WaitlistRepository |
|  | LotteryWorker |

---

## WaitlistEntrant

| Responsibilities | Collaborators |
|---|---|
| 1. Keep one entrant's user ID, lottery ID, and the time they joined. | UserProfile |
| 2. Keep joined, withdrawn, won, or lost status. | Lottery |
| 3. Allow joining again after withdrawing, but never two active entries in one lottery. | WaitlistRepository |
|  | LotteryRepository |
|  | LotteryWorker |

---

## BookingOffer

| Responsibilities | Collaborators |
|---|---|
| 1. Store which winning user may book and which lottery they won. | Lottery |
| 2. Remember offer status: open, used, declined, or expired. | UserProfile |
| 3. Keep the response deadline. | OfferRepository |
| 4. Allow choosing only an offered campsite and free dates. | LotteryWorker |
|  | Reservation |

---

## LotteryNotification

| Responsibilities | Collaborators |
|---|---|
| 1. Keep one entrant's lottery result, won or lost, and when it was saved. | NotificationRepository |
| 2. Link a win to its booking offer. | BookingOffer |
|  | InboxController |
|  | NotificationDelivery |

---

## OwnerNotice

| Responsibilities | Collaborators |
|---|---|
| 1. Store the owner, lottery, and text of a one-way notice. | UserProfile |
| 2. Keep which entrants were on the waitlist when it was sent. | Lottery |
| 3. Record when it was sent. | OwnerNoticeRepository |

---

## Reservation

| Responsibilities | Collaborators |
|---|---|
| 1. Keep the entrant, campsite, guest count, nights, and status. | BookingOffer |
| 2. Save that the entrant accepted the rules. | Campsite |
| 3. Show a confirmation number and active, past, cancelled, or rejected state. | BookedNight |
| 4. Export a confirmation or cancellation as CSV. | UserProfile |

---

## BookedNight

| Responsibilities | Collaborators |
|---|---|
| 1. Represent one campsite night with a unique ID, like `campsite123_2027-05-15`. | Campsite |
| 2. Make sure two confirmed bookings cannot take the same night. | Reservation |
| 3. Free the night when the booking is cancelled or rejected. |  |

---

## OwnerMessage

| Responsibilities | Collaborators |
|---|---|
| 1. Store a text message sent by an owner to a booked entrant. | UserProfile |
| 2. Tie the message to a reservation. | Reservation |
| 3. Allow the recipient and admin to view it; no entrant reply button. |  |

---

## Photo

| Responsibilities | Collaborators |
|---|---|
| 1. Keep a compressed JPEG image as Base64 text in a Firestore document. | UserProfile |
| 2. Remember whether it belongs to a profile or campsite, and which one. | Campsite |
| 3. Allow its owner or an admin to remove it. | CampsiteDetailsRepository |
|  | OwnerCampsiteRepository |

---

## Rating

| Responsibilities | Collaborators |
|---|---|
| 1. Keep one 1–5 score per user per campsite. | UserProfile |
| 2. Help display an average rating on campsite cards. | Campsite |

---

## UserRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Open the user's anonymous account when the app starts. | OnboardingController |
| 2. Return the stored profile, creating it on first launch. | UserProfile |
| 3. Report disabled accounts and sign-in failures. | FirebaseRepository |

---

## ProfileRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Read the signed-in user's profile. | UserProfile |
| 2. Save name, email, and phone without overwriting other fields. | ProfileController |
| 3. Save the notification opt-out. | FirebaseProfileRepository |
| 4. Delete the profile and its device identity. |  |
| 5. Implemented by FirebaseProfileRepository (users/{uid} and Firebase Auth). |  |

---

## CampsiteRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Provide a live list of active campsites for the search screen. | CampsiteListController |
|  | Campsite |
|  | FirebaseRepository |

---

## CampsiteDetailsRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Load one active campsite by ID. | CampsiteDetailsController |
| 2. Load the campsite's photos with the cover photo first. | Campsite |
|  | Photo |
|  | FirebaseRepository |

---

## FirebaseRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Sign in anonymously and create the user's profile on first launch. | UserRepository |
| 2. Stream active campsites for the search list. | CampsiteRepository |
| 3. Load one campsite and its photos for the details page. | CampsiteDetailsRepository |
|  | UserProfile |
|  | Campsite |
|  | Photo |

---

## OwnerCampsiteRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Load the signed-in owner's campsites and lotteries. | OwnerDashboardController |
| 2. Load campsite photos by ID. | OwnerCampsiteController |
| 3. Create or update a campsite and its cover photo, only for its owner. | CampsiteEditController |
| 4. Report a campsite that was saved without its photo. | Campsite |
| 5. Implemented by FirebaseOwnerCampsiteRepository. | Lottery |
|  | Photo |

---

## LotteryRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Create and update the signed-in owner's lotteries. | OwnerLotteriesController |
| 2. Load one lottery or all of the owner's lotteries. | LotteryEditController |
| 3. Load a lottery's waitlist. | LotteryManagementController |
| 4. Implemented by FirebaseLotteryRepository. | Lottery |
|  | WaitlistEntrant |

---

## OfferRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Load the signed-in entrant's booking offers, or one of them. | BookingOffersController |
| 2. Decline an open offer once, before its deadline. | BookingOfferController |
| 3. Refuse offers that belong to another user. | BookingOffer |
| 4. Implemented by FirebaseOfferRepository. |  |

---

## WaitlistRepository

| Responsibilities | Collaborators |
|---|---|
| 1. List a campsite's lotteries with the entrant's status in each. | CampsiteLotteryController |
| 2. List every lottery the entrant joined, left, won, or lost. | MyLotteriesController |
| 3. Join a waitlist once, together with the lottery's entrant count. | Lottery |
| 4. Leave a waitlist while registration is open. | WaitlistEntrant |
| 5. Implemented by FirebaseWaitlistRepository. |  |

---

## OwnerNoticeRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Send a notice to everyone currently on a lottery's waitlist. | OwnerNoticesController |
| 2. List the notices an owner has sent. | InboxController |
| 3. Deliver received notices to an entrant unless they turned notifications off. | OwnerNotice |
| 4. Implemented by FirebaseOwnerNoticeRepository. | LotteryRepository |

---

## NotificationRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Watch the signed-in entrant's lottery results, newest first. | InboxController |
| 2. Implemented by FirebaseNotificationRepository. | LotteryNotification |

---

## AdminRepository

| Responsibilities | Collaborators |
|---|---|
| 1. List every campsite, active or removed, and every profile for an admin. | Campsite |
| 2. Remove a campsite by setting it inactive so search hides it. | UserProfile |
| 3. Remove a profile by disabling the account. | FirebaseAdminRepository |
| 4. Remove an owner and all of their campsites in one write. | AdminCampsitesController |
|  | AdminCampsiteController |
|  | AdminProfilesController |

---

## ProfileController

| Responsibilities | Collaborators |
|---|---|
| 1. Load the profile into the S11 fields. | ProfileRepository |
| 2. Check name, email, and phone before saving. | UserProfile |
| 3. Save contact details and the notification choice, and report failures. | ProfileScreen |
| 4. Confirm, then delete the profile so onboarding opens a new identity. | OnboardingController |

---

## QrScanController

| Responsibilities | Collaborators |
|---|---|
| 1. Track whether the scanner is ready, scanning, or finished. | CampsiteQr |
| 2. Accept only valid campsite QR codes and report invalid ones. | QrScanScreen |
| 3. Report camera failures and denied permission, and allow a retry. |  |
| 4. Keep the scan state when the screen is recreated. |  |

---

## BookingOffersController

| Responsibilities | Collaborators |
|---|---|
| 1. Load the entrant's booking offers for the offers list. | OfferRepository |
| 2. Reload after returning from a decline, and allow a retry after a failure. | BookingOffer |
|  | BookingOffersScreen |

---

## BookingOfferController

| Responsibilities | Collaborators |
|---|---|
| 1. Load one offer and show whether it has expired. | OfferRepository |
| 2. Ask for confirmation before declining. | BookingOffer |
| 3. Decline the offer once and report failures. | BookingOfferScreen |

---

## CampsiteLotteryController

| Responsibilities | Collaborators |
|---|---|
| 1. Load the campsite's lotteries whose registration is open. | WaitlistRepository |
| 2. Join one waitlist at a time and confirm the join. | Lottery |
| 3. Report a full waitlist, closed registration, or a second join. | CampsiteLotterySection |

---

## MyLotteriesController

| Responsibilities | Collaborators |
|---|---|
| 1. Load the entrant's lottery entries for S06. | WaitlistRepository |
| 2. Offer Leave only while on the waitlist and registration is open. | LotteriesScreen |
| 3. Confirm before leaving, then reload the list. |  |

---

## OwnerNoticesController

| Responsibilities | Collaborators |
|---|---|
| 1. Load the owner's lotteries and sent notices for S18. | OwnerNoticeRepository |
| 2. Check the chosen lottery and notice text before sending. | LotteryRepository |
| 3. Send the notice and show how many entrants received it. | OwnerCampsiteRepository |
|  | OwnerNoticesScreen |

---

## InboxController

| Responsibilities | Collaborators |
|---|---|
| 1. Watch the entrant's lottery results and owner notices together. | NotificationRepository |
| 2. Keep showing results if notices fail to load. | OwnerNoticeRepository |
| 3. Reconnect when the entrant taps Retry. | InboxScreen |

---

## AdminCampsitesController

| Responsibilities | Collaborators |
|---|---|
| 1. Load every campsite with its owner's name for the S19 Campsites tab. | AdminRepository |
| 2. Filter the list by name, location, or owner as the admin types. | Campsite |
| 3. Show removed listings after active ones. | AdminCampsitesScreen |

---

## AdminCampsiteController

| Responsibilities | Collaborators |
|---|---|
| 1. Load one campsite, its owner's name, and its cover photo for an admin. | AdminRepository |
| 2. Confirm, then remove the listing and show it as removed. | CampsiteDetailsRepository |
| 3. Report a failed load or removal with Retry. | AdminCampsiteScreen |

---

## AdminProfilesController

| Responsibilities | Collaborators |
|---|---|
| 1. Load every profile and label it Admin, Owner, or Entrant. | AdminRepository |
| 2. Filter profiles by name, email, or phone. | UserProfile |
| 3. Confirm, then remove a profile, or an owner with all their campsites. | Campsite |
| 4. Never remove an admin or an already removed profile. | AdminProfilesScreen |

---

## LotteryWorker

| Responsibilities | Collaborators |
|---|---|
| 1. Run from GitHub Actions about once per hour with trusted Firebase credentials. | Lottery |
| 2. Find open lotteries whose registration has closed and that have not been drawn. | WaitlistEntrant |
| 3. Choose unique winners at random and mark each waitlist entry won or lost. | BookingOffer |
| 4. Create a booking offer for each winner and mark the lottery drawn, all in one transaction. | NotificationOutbox |

---

## NotificationOutbox

| Responsibilities | Collaborators |
|---|---|
| 1. Queue one win or loss notification for each entrant when a draw is saved. | LotteryWorker |
| 2. Link a winner's notification to their booking offer. | UserProfile |
| 3. Leave delivery to NotificationDelivery by saving it as pending. | NotificationDelivery |

---

## NotificationDelivery

| Responsibilities | Collaborators |
|---|---|
| 1. Publish each pending lottery result to the entrant's inbox once. | NotificationOutbox |
| 2. Send a push only when the entrant allows notifications and has a device token. | LotteryNotification |
| 3. Retry failed pushes without repeating inbox items. | UserProfile |
|  | LotteryMessagingService |

---

## LotteryMessagingService

| Responsibilities | Collaborators |
|---|---|
| 1. Save the device's push token for the signed-in user. | NotificationDelivery |
| 2. Show a lottery result push and open the inbox when it is tapped. | UserProfile |
|  | InboxScreen |
