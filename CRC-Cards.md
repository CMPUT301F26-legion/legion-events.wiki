# CRC Cards

CRC cards for the CMPUT 301 project. Each card matches a class in the code, except Reservation, BookedNight, AppNotification, OwnerMessage, and Rating, which are planned for later parts.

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
|  | LotteryRepository |
|  | LotteryWorker |

---

## WaitlistEntrant

| Responsibilities | Collaborators |
|---|---|
| 1. Keep one entrant's user ID and the time they joined a lottery waitlist. | UserProfile |
| 2. Keep joined, left, won, or lost status. | Lottery |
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

## AppNotification

| Responsibilities | Collaborators |
|---|---|
| 1. Store sender, recipient, type, message, and time. | UserProfile |
| 2. Remember whether it should be pushed and if it was sent. | Reservation |
| 3. Keep records for owners and admins when allowed. | NotificationOutbox |
| 4. Send notifications from an owner to entrants who joined that owner's campsite lottery waitlist. |  |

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
| 3. Leave delivery to the notification service by saving it as pending. | AppNotification |
