# CRC Cards

CRC cards for the CMPUT 301 project, checked against `main` on November 30, 2026. Each card is a class in the code. The cards are grouped by MVC layer: [model classes](#model-classes), [data layer](#data-layer), [controllers](#controllers), and the [backend worker](#backend-worker) in `lottery-worker/`. Screens (views) appear only as collaborators. Each repository card covers its interface and the Firebase class that implements it.

---

## Model classes

### UserProfile

| Responsibilities | Collaborators |
|---|---|
| 1. Keep the user ID, name, email, phone, photo ID, and notification setting. | ProfileRepository |
| 2. Remember if the account is disabled. | UserRepository |
| 3. Hold the account role (user or admin). Any account can own campsites and enter lotteries. | AdminRepository |
| 4. Keep the device's push token. | Campsite |
|  | Reservation |
|  | Photo |

---

### Campsite

| Responsibilities | Collaborators |
|---|---|
| 1. Keep the owner, name, location name, GPS point, guest limit, and nightly price in cents. | UserProfile |
| 2. Keep the description, amenities, and tags used by search. | CampsiteQr |
| 3. Keep the owner's rules and cancellation policy. | Lottery |
| 4. Keep the nights the owner made available and the cover photo ID. | Photo |
| 5. Keep the average rating and how many ratings it is based on. | Rating |
|  | Reservation |
|  | BookedNight |
|  | CampsiteRepository |
|  | CampsiteDetailsRepository |
|  | OwnerCampsiteRepository |

---

### CampsiteQr

| Responsibilities | Collaborators |
|---|---|
| 1. Turn a campsite ID into the text of its unique QR code. | Campsite |
| 2. Read a campsite ID from scanned text and reject codes that are not campsite links. | OwnerCampsiteController |
|  | QrScanController |

---

### Lottery

| Responsibilities | Collaborators |
|---|---|
| 1. Keep the host owner, up to 8 campsite IDs, registration start/end, booking start/end, winner count, and waitlist limit (up to 100). | Campsite |
| 2. Keep the entrant count and the status. | WaitlistEntrant |
| 3. Remember whether winners were drawn so the draw happens only once. | BookingOffer |
| 4. Keep every owner taking part (the host and the owners of shared campsites) and the campsites invited but not yet accepted. | LotteryInvitation |
| 5. Tell whether a user is the host or one of the owners. | OwnerNotice |
|  | LotteryRepository |
|  | WaitlistRepository |
|  | LotteryWorker |

---

### LotteryInvitation

| Responsibilities | Collaborators |
|---|---|
| 1. Pair a shared lottery with one of the invited owner's campsites and its name. | Lottery |
| 2. Allow accepting only while the lottery is open and winners are not drawn. | Campsite |
|  | LotteryRepository |
|  | OwnerLotteriesController |

---

### WaitlistEntrant

| Responsibilities | Collaborators |
|---|---|
| 1. Keep one entrant's user ID, lottery ID, and the time they joined. | UserProfile |
| 2. Keep joined, withdrawn, won, or lost status. | Lottery |
| 3. Allow joining again after withdrawing, but never two active entries in one lottery. | WaitlistRepository |
|  | LotteryRepository |
|  | LotteryWorker |

---

### BookingOffer

| Responsibilities | Collaborators |
|---|---|
| 1. Store which winner may book, the lottery they won, and the campsites the draw offered. | Lottery |
| 2. Keep the status: open, accepted, used, declined, or expired. | UserProfile |
| 3. Keep the response deadline. | Campsite |
| 4. Link the reservation request made when the winner accepts. | Reservation |
| 5. Never hold a campsite or nights by itself. | OfferRepository |
|  | BookingRepository |
|  | LotteryWorker |
|  | OfferReplacementWorker |

---

### BookingSelection

| Responsibilities | Collaborators |
|---|---|
| 1. Hold the winner's draft choice: campsite, check-in, check-out, and guest count. | BookingRequest |
| 2. Report what is missing or invalid in the draft. | Campsite |
| 3. Work out the exact total price. | BookingFlowController |
| 4. List the check-in and check-out days that can be chosen. |  |

---

### BookingRequest

| Responsibilities | Collaborators |
|---|---|
| 1. Hold one submitted request: offer, campsite, stay dates, guests, total price, and the rules and cancellation policy shown. | BookingOffer |
| 2. Require that the entrant accepted the campsite rules. | Campsite |
| 3. Check the request against the campsite before it is sent. | Lottery |
| 4. List the offered campsites with their free nights, and say whether the offer can still be accepted. | BookedNight |
|  | BookingSelection |
|  | BookingRepository |

---

### BookedNight

| Responsibilities | Collaborators |
|---|---|
| 1. Represent one campsite night held by a reservation, with an ID like `campsite123_2027-05-15`. | Campsite |
| 2. Make sure two confirmed bookings cannot take the same night. | Reservation |
| 3. Free the night when the booking is cancelled or rejected. | ReservationConfirmationWorker |
|  | ReservationCancellationWorker |
|  | ReservationRejectionWorker |

---

### Reservation

| Responsibilities | Collaborators |
|---|---|
| 1. Keep the entrant, owner, lottery, offer, campsite, stay dates, guest count, total price, and that the rules were accepted. | BookingOffer |
| 2. Keep requested, confirmed, cancelled, or rejected status, and whether a cancellation was requested. | Campsite |
| 3. Decide whether a stay is active, past, or cancelled, and whether it can be rated or cancelled. | UserProfile |
| 4. List the nights it occupies. | BookedNight |
|  | ReservationCsv |
|  | ReservationRepository |
|  | OwnerReservationRepository |

---

### ReservationCsv

| Responsibilities | Collaborators |
|---|---|
| 1. Format a booking confirmation as CSV. | Reservation |
| 2. Format a completed cancellation as CSV. | ReservationDetailsController |
| 3. Include the campsite name and location when they are known. |  |

---

### Rating

| Responsibilities | Collaborators |
|---|---|
| 1. Keep one 1–5 score per entrant per campsite; repeat stays share it. | UserProfile |
| 2. Keep an optional written review of up to 2000 characters, which its author cannot change or remove once posted. | Campsite |
| 3. Help work out the average rating and count shown on campsites. | RatingRepository |
|  | AdminRatingRepository |

---

### Photo

| Responsibilities | Collaborators |
|---|---|
| 1. Keep a compressed image as Base64 text in a Firestore document, with its image format. | UserProfile |
| 2. Remember who owns it, whether it pictures a campsite or a profile, and which one. | Campsite |
| 3. Allow its owner or an admin to remove it. | ProfileRepository |
|  | OwnerCampsiteRepository |
|  | CampsiteDetailsRepository |
|  | AdminImageRepository |

---

### InboxNotification

| Responsibilities | Collaborators |
|---|---|
| 1. Give every saved inbox item an ID and creation time so the inbox can sort them. | LotteryNotification |
| 2. Cover lottery results, reservation confirmations, and completed cancellations. | Reservation |
|  | NotificationRepository |
|  | InboxController |
|  | InboxAlert |

---

### LotteryNotification

| Responsibilities | Collaborators |
|---|---|
| 1. Keep one entrant's lottery result, won or lost, and when it was saved. | InboxNotification |
| 2. Link a win to its booking offer. | BookingOffer |
| 3. Supply the title and message shown in the inbox. | NotificationRepository |
|  | InboxController |
|  | NotificationOutbox |

---

### OwnerNotice

| Responsibilities | Collaborators |
|---|---|
| 1. Store the owner, lottery, and text of a one-way notice. | UserProfile |
| 2. Keep which entrants were on the waitlist when it was sent. | Lottery |
| 3. Record when it was sent. | OwnerNoticeRepository |
|  | InboxController |
|  | InboxAlert |

---

### InboxAlert

| Responsibilities | Collaborators |
|---|---|
| 1. Decide which new inbox items also become phone notifications: wins, losses, confirmed and cancelled reservations, and owner notices. | InboxNotification |
| 2. Skip items older than the last alert so history is not announced again. | OwnerNotice |
|  | InboxAlertWatcher |

---

### Conversation

| Responsibilities | Collaborators |
|---|---|
| 1. Keep one private thread between an entrant and a campsite owner about a campsite. | Campsite |
| 2. Optionally link the thread to a lottery or a reservation. | UserProfile |
| 3. Keep a preview of the last message and when the thread changed. | Lottery |
| 4. Tell which participant receives a message from the other. | Reservation |
|  | ChatMessage |
|  | MessageRepository |

---

### ChatMessage

| Responsibilities | Collaborators |
|---|---|
| 1. Keep one message's text, sender, receiver, and conversation. | Conversation |
| 2. Keep whether it was read and when it was sent. | UserProfile |
| 3. Let only the two participants and admins read it. | MessageRepository |
|  | AdminLogRepository |

---

### AdminLogEntry

| Responsibilities | Collaborators |
|---|---|
| 1. Represent one S20 log row: a notification the app sent, or a message an owner sent. | AdminLogRepository |
| 2. Keep its category, type, sender, recipients, text, lottery, and time. | AdminLogsController |
|  | OwnerNotice |
|  | LotteryNotification |
|  | ChatMessage |

---

### AccessibilitySettings

| Responsibilities | Collaborators |
|---|---|
| 1. Keep the WOW accessibility choices: colour-blind colours, text size (normal, large, extra large), and control size (normal, large). | ThemePreferences |
| 2. Give the scale for each text and control size, and the minimum touch target. | ThemeController |
|  | AccessibilityController |
|  | LegioneventsTheme |

---

### BookingCalendar

| Responsibilities | Collaborators |
|---|---|
| 1. Lay out one month of night keys for the S17 availability calendar. | Reservation |
| 2. Move between months and name each month, using UTC dates. | OwnerReservationsController |

---

## Data layer

### UserRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Open the device's anonymous account when the app starts. | OnboardingController |
| 2. Return the stored profile, creating it on first launch. | UserProfile |
| 3. Report disabled accounts and sign-in failures, and watch for the account being disabled. | FirebaseRepository |
| 4. Implemented by FirebaseRepository. |  |

---

### ProfileRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Read the signed-in user's profile. | UserProfile |
| 2. Save name, email, and phone without overwriting other fields. | Photo |
| 3. Save the notification opt-out. | ProfileController |
| 4. Read, replace, or remove the profile image; retrying a save is safe. | ProfilePhotoController |
| 5. Delete the profile and its current owned profile photo together, then delete the device identity. |  |
| 6. Implemented by FirebaseProfileRepository (users/{uid} and Firebase Auth). |  |

---

### CampsiteRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Provide a live list of active campsites for the search screen. | CampsiteListController |
| 2. Tell which campsites are already booked on a night, for the date filter. | Campsite |
| 3. Implemented by FirebaseRepository. | BookedNight |
|  | FirebaseRepository |

---

### CampsiteDetailsRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Load one active campsite by ID. | CampsiteDetailsController |
| 2. Load the campsite's photos with the cover photo first. | AdminCampsiteController |
| 3. Load the campsite's ratings and reviews. | Campsite |
| 4. Implemented by FirebaseRepository. | Photo |
|  | Rating |
|  | FirebaseRepository |

---

### FirebaseRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Sign in anonymously and create the user's profile on first launch. | UserRepository |
| 2. Stream active campsites, and find campsites booked on a night, for search. | CampsiteRepository |
| 3. Load one campsite with its photos and ratings for the details page. | CampsiteDetailsRepository |
|  | FirestoreProfileCreator |
|  | UserProfile |
|  | Campsite |
|  | Photo |
|  | Rating |

---

### OwnerCampsiteRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Load the signed-in owner's campsites and lotteries. | OwnerDashboardController |
| 2. List other owners' campsites that can be invited into a shared lottery. | OwnerCampsiteController |
| 3. Load campsite photos by ID. | CampsiteEditController |
| 4. Create or update a campsite and its cover photo, only for its owner. | LotteryEditController |
| 5. Report a campsite that was saved without its photo. | OwnerNoticesController |
| 6. Implemented by FirebaseOwnerCampsiteRepository. | Campsite |
|  | Lottery |
|  | Photo |

---

### LotteryRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Create and update lotteries hosted by the signed-in owner. | OwnerLotteriesController |
| 2. Load one lottery, or every lottery the owner hosts or shares. | LotteryEditController |
| 3. Load a lottery's waitlist. | LotteryManagementController |
| 4. End registration early. | OwnerNoticesController |
| 5. List invitations to share a campsite, and accept or decline them. | Lottery |
| 6. Implemented by FirebaseLotteryRepository. | LotteryInvitation |
|  | WaitlistEntrant |

---

### WaitlistRepository

| Responsibilities | Collaborators |
|---|---|
| 1. List a campsite's lotteries with the entrant's status in each. | CampsiteLotteryController |
| 2. List every lottery the entrant joined, left, won, or lost, with its campsite names. | MyLotteriesController |
| 3. Join a waitlist once, together with the lottery's entrant count. | AccountCleanup |
| 4. Leave a waitlist while registration is open. | Lottery |
| 5. Implemented by FirebaseWaitlistRepository. | WaitlistEntrant |

---

### OfferRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Load the signed-in entrant's booking offers, or one of them. | BookingOffersController |
| 2. Decline an open offer once, before its deadline; retrying a decline is safe. | BookingOfferController |
| 3. Refuse offers that belong to another user. | AccountCleanup |
| 4. Implemented by FirebaseOfferRepository. | BookingOffer |

---

### BookingRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Load an offer's campsites, rules, policies, and free nights from the server. | BookingFlowController |
| 2. Record the entrant's explicit acceptance as a requested reservation. | BookingOffer |
| 3. Recover and watch the entrant's requests for an offer, including rejected and confirmed ones. | BookingRequest |
| 4. Implemented by FirebaseBookingRepository. | Reservation |

---

### LocalBookingRepository

| Responsibilities | Collaborators |
|---|---|
| 1. On the owner's device, confirm requests that entrants accepted for the owner's campsites, and lock their nights. | LocalBookingController |
| 2. Release the nights of rejected stays and of stays with a cancellation request, and replace declined winners in lotteries the owner hosts. | Reservation |
| 3. Watch the owner's reservations for changes. | BookedNight |
| 4. Keep processing other requests when one fails, and report the failures. | BookingOffer |
| 5. Implemented by FirebaseLocalBookingRepository, using only the owner's own permissions. | Lottery |

---

### LocalLotteryDrawRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Watch the signed-in owner's lotteries and their deadlines. | LocalLotteryDrawController |
| 2. Draw a closed lottery, saving the draw, waitlist results, offers, inbox notices, and push events together. | Lottery |
| 3. Classify a failure as worth retrying, rejected by the rules, or bad data. | WaitlistEntrant |
| 4. Name a lottery for error messages. | BookingOffer |
| 5. Implemented by FirebaseLocalLotteryDrawRepository. | LotteryNotification |

---

### ReservationRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Load the entrant's reservations with campsite names and locations. | ReservationsController |
| 2. Load one reservation the entrant owns, never another entrant's. | ReservationDetailsController |
| 3. Request a cancellation once; the worker completes it. | AccountCleanup |
| 4. Implemented by FirebaseReservationRepository. | Reservation |
|  | Campsite |

---

### OwnerReservationRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Load the bookings at one of the signed-in owner's campsites. | OwnerReservationsController |
| 2. Reject a booking with an optional reason. | Reservation |
| 3. Implemented by FirebaseOwnerReservationRepository. | Campsite |

---

### RatingRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Load a completed stay the entrant owns and their existing rating. | RateStayController |
| 2. Save the score and an optional one-time review, only after a completed stay. | Rating |
| 3. Preserve a posted review when the score changes; reject a different review from another session. | Reservation |
| 4. Retry the same score and review without rewriting their timestamps. |  |
| 5. Implemented by FirebaseRatingRepository. |  |

---

### MessageRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Watch the conversations where the signed-in user is the entrant or the owner. | MessagesController |
| 2. Open the entrant's thread with a campsite's owner, reusing it on retry. | ChatController |
| 3. Let an owner open a thread with an entrant who is reserving their campsite. | OwnerReservationsController |
| 4. Load one thread and watch its messages in order. | Conversation |
| 5. Send a message and update the preview together; reusing the message ID makes a retry safe. | ChatMessage |
| 6. Use only the signed-in identity, never a sender chosen by the screen. | Reservation |
| 7. Implemented by FirebaseMessageRepository. |  |

---

### OwnerNoticeRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Send a notice to everyone currently on a lottery's waitlist. | OwnerNoticesController |
| 2. List the notices an owner has sent. | InboxController |
| 3. Deliver received notices to an entrant unless they turned notifications off. | InboxAlertWatcher |
| 4. Implemented by FirebaseOwnerNoticeRepository. | OwnerNotice |
|  | Lottery |

---

### NotificationRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Watch the signed-in user's inbox items, newest first: lottery results, reservation confirmations, and completed cancellations. | InboxController |
| 2. Ignore unsupported or malformed items. | InboxAlertWatcher |
| 3. Implemented by FirebaseNotificationRepository. | InboxNotification |
|  | LotteryNotification |

---

### AdminRepository

| Responsibilities | Collaborators |
|---|---|
| 1. List every campsite, active or removed, and every profile for an admin, or load one of them. | Campsite |
| 2. Remove a campsite by setting it inactive so search hides it. | UserProfile |
| 3. Remove a profile by disabling the account. | AdminCampsitesController |
| 4. Remove an owner and all of their campsites in one write. | AdminCampsiteController |
| 5. Supply campsite and profile names for the other admin tabs. | AdminProfilesController |
| 6. Implemented by FirebaseAdminRepository. | AdminImagesController |
|  | AdminRatingsController |
|  | AdminLogsController |

---

### AdminImageRepository

| Responsibilities | Collaborators |
|---|---|
| 1. List every uploaded image for an admin. | AdminImagesController |
| 2. Remove an image that breaks the app policy. | Photo |
| 3. Implemented by FirebaseAdminImageRepository. |  |

---

### AdminRatingRepository

| Responsibilities | Collaborators |
|---|---|
| 1. List every campsite rating and review for an admin. | AdminRatingsController |
| 2. Remove a rating, or only its written review. | Rating |
| 3. Implemented by FirebaseAdminRatingRepository. |  |

---

### AdminLogRepository

| Responsibilities | Collaborators |
|---|---|
| 1. List every notification the app sent. | AdminLogsController |
| 2. List every message an owner sent to an entrant. | AdminLogEntry |
| 3. Implemented by FirebaseAdminLogRepository. | LotteryNotification |
|  | OwnerNotice |
|  | ChatMessage |

---

### AccountCleanup

| Responsibilities | Collaborators |
|---|---|
| 1. Before a profile is deleted, leave the user's open waitlists. | WaitlistRepository |
| 2. Decline unanswered lottery wins so the next entrant can be offered the place. | OfferRepository |
| 3. Request cancellation of upcoming stays so their nights are released. | ReservationRepository |
| 4. Stop on a failure so the profile is not deleted half-cleaned; running again is safe. | ProfileController |

---

### ThemePreferences

| Responsibilities | Collaborators |
|---|---|
| 1. Save the light or dark choice on this device. | ThemeController |
| 2. Save the accessibility settings together. | AccessibilitySettings |
| 3. Use the default for a missing or unknown value. |  |

---

### WelcomePreferences

| Responsibilities | Collaborators |
|---|---|
| 1. Remember on this device whether the S01 welcome screen was shown. | WelcomeScreen |
| 2. Show it again after the profile is deleted and a new identity starts. | AppNavigation |

---

### PreferencesAlertCursor

| Responsibilities | Collaborators |
|---|---|
| 1. Remember on this device, per account and inbox source, the newest item already shown as a phone notification. | InboxAlertWatcher |
|  | InboxAlert |

---

### LotteryMessagingService

| Responsibilities | Collaborators |
|---|---|
| 1. Save the device's push token for the signed-in user, and update it when Firebase changes it. | NotificationDelivery |
| 2. Show a lottery result push only for the matching account, and open the inbox when it is tapped. | UserProfile |
|  | InboxScreen |

---

## Controllers

### OnboardingController

| Responsibilities | Collaborators |
|---|---|
| 1. Open or create the device account when the app starts. | UserRepository |
| 2. Show loading, then home, or an error with Retry. | UserProfile |
| 3. Never show home for a disabled account. | OnboardingScreen |
| 4. Start a new identity after the profile is deleted. |  |

---

### ProfileController

| Responsibilities | Collaborators |
|---|---|
| 1. Load the profile into the S11 fields. | ProfileRepository |
| 2. Check name, email, and phone before saving. | AccountCleanup |
| 3. Save contact details and the notification choice, and report failures. | UserProfile |
| 4. Confirm, then release the user's waitlists, wins, and stays and delete the profile so onboarding opens a new identity. | ProfileScreen |
|  | OnboardingController |

---

### ProfilePhotoController

| Responsibilities | Collaborators |
|---|---|
| 1. Load the user's profile image for S11. | ProfileRepository |
| 2. Add or replace it with a compressed JPEG; a retry reuses the same photo ID. | Photo |
| 3. Remove it, and report failures with Retry. | ProfilePhotoSection |
| 4. Keep image loading separate from image changes so loading does not block contact Save or Delete. | ProfileScreen |

---

### ThemeController

| Responsibilities | Collaborators |
|---|---|
| 1. Hold the app-wide light or dark choice and the saved accessibility settings. | ThemePreferences |
| 2. Save each change. | AccessibilitySettings |
| 3. Supply both to the theme so every screen uses them. | ThemeToggle |
|  | AccessibilityController |
|  | LegioneventsTheme |

---

### AccessibilityController

| Responsibilities | Collaborators |
|---|---|
| 1. Edit a draft of the accessibility settings on S11b, with a live preview. | AccessibilitySettings |
| 2. Change colour-blind colours, text size, and control size, or reset them. | ThemeController |
| 3. Save the draft so it applies across the app. | AccessibilityScreen |

---

### CampsiteListController

| Responsibilities | Collaborators |
|---|---|
| 1. Load active campsites and keep the list live. | CampsiteRepository |
| 2. Search by words, ignoring case and accents. | Campsite |
| 3. Filter by location, an available night, and the number of guests, plus the group and budget filters. | HomeScreen |
| 4. Hide campsites already booked on the chosen night. |  |
| 5. Keep the search and filters when the screen is recreated, and retry after a failure. |  |

---

### CampsiteDetailsController

| Responsibilities | Collaborators |
|---|---|
| 1. Load one campsite for S04. | CampsiteDetailsRepository |
| 2. Load its photos, and its ratings and reviews, each with its own Retry. | Campsite |
|  | Photo |
|  | Rating |
|  | CampsiteDetailsScreen |

---

### QrScanController

| Responsibilities | Collaborators |
|---|---|
| 1. Track whether the scanner is ready, scanning, or finished. | CampsiteQr |
| 2. Accept only valid campsite QR codes and report invalid ones. | QrScanScreen |
| 3. Report camera failures and denied permission, and allow a retry. |  |
| 4. Keep the scan state when the screen is recreated. |  |

---

### CampsiteLotteryController

| Responsibilities | Collaborators |
|---|---|
| 1. Load the campsite's lotteries whose registration is open. | WaitlistRepository |
| 2. Join one waitlist at a time and confirm the join. | Lottery |
| 3. Report a full waitlist, closed registration, or a second join. | CampsiteLotterySection |

---

### MyLotteriesController

| Responsibilities | Collaborators |
|---|---|
| 1. Load the entrant's lottery entries for S06. | WaitlistRepository |
| 2. Offer Leave only while on the waitlist and registration is open. | Lottery |
| 3. Confirm before leaving, then reload the list. | LotteriesScreen |

---

### InboxController

| Responsibilities | Collaborators |
|---|---|
| 1. Watch the entrant's lottery results, reservation updates, and owner notices together. | NotificationRepository |
| 2. Keep showing results if notices fail to load. | OwnerNoticeRepository |
| 3. Reconnect when the entrant taps Retry. | InboxNotification |
|  | OwnerNotice |
|  | InboxScreen |

---

### InboxAlertWatcher

| Responsibilities | Collaborators |
|---|---|
| 1. While the app is running, show a phone notification for each new inbox item. | InboxAlert |
| 2. Follow the S11 notification switch. | NotificationRepository |
| 3. Never announce old items again, even after the app restarts. | OwnerNoticeRepository |
|  | PreferencesAlertCursor |
|  | MainActivity |

---

### BookingOffersController

| Responsibilities | Collaborators |
|---|---|
| 1. Load the entrant's booking offers for the offers list. | OfferRepository |
| 2. Reload after returning from a decline, and allow a retry after a failure. | BookingOffer |
|  | BookingOffersScreen |

---

### BookingOfferController

| Responsibilities | Collaborators |
|---|---|
| 1. Load one offer and show whether it has expired. | OfferRepository |
| 2. Ask for confirmation before declining. | BookingOffer |
| 3. Decline the offer once and report failures. | BookingOfferScreen |

---

### BookingFlowController

| Responsibilities | Collaborators |
|---|---|
| 1. Load an offer's campsites, rules, and free nights. | BookingRepository |
| 2. Hold the draft campsite, dates, and guests, and keep it when the screen is recreated. | BookingSelection |
| 3. Require the rules and cancellation policy to be accepted, then show a review before submitting. | BookingRequest |
| 4. Submit the request once; a retry reuses the same request. | BookingOffer |
| 5. Watch for the request being confirmed or rejected, and let the winner choose again after a rejection. | BookingFlowScreen |

---

### ReservationsController

| Responsibilities | Collaborators |
|---|---|
| 1. Load the entrant's reservations for S10. | ReservationRepository |
| 2. Split them into Active, Past, and Cancelled tabs. | Reservation |
| 3. Keep the selected tab, and retry after a failure. | ReservationsScreen |

---

### ReservationDetailsController

| Responsibilities | Collaborators |
|---|---|
| 1. Load one owned reservation for S09 and S10b. | ReservationRepository |
| 2. Save a confirmation or cancellation CSV. | Reservation |
| 3. Confirm, then request a cancellation, and follow it until the worker completes it. | ReservationCsv |
| 4. Report failures with Retry. | ReservationDetailsScreen |
|  | ReservationConfirmationScreen |

---

### RateStayController

| Responsibilities | Collaborators |
|---|---|
| 1. Load a completed stay and its existing rating for S10c. | RatingRepository |
| 2. Hold the chosen 1–5 score and optional review, and keep them when the screen is recreated. | Rating |
| 3. Save the score and review only when the user submits, and keep the draft if saving fails. | Reservation |
| 4. Keep a posted review read-only while still allowing score changes; reload after a conflict. | RateStayScreen |

---

### MessagesController

| Responsibilities | Collaborators |
|---|---|
| 1. Watch the user's private conversations for the Messages list. | MessageRepository |
| 2. Listen only while the screen is visible. | Conversation |
|  | MessagesScreen |

---

### ChatController

| Responsibilities | Collaborators |
|---|---|
| 1. Open an existing thread, or the thread with a campsite's owner, without sending anything. | MessageRepository |
| 2. Watch the thread's messages while the screen is visible. | Conversation |
| 3. Keep the draft when the screen is recreated. | ChatMessage |
| 4. Send a message; an uncertain send keeps its ID so Retry cannot duplicate it. | ChatScreen |
| 5. Let the user discard a failed draft and write again without deleting any delivered message. |  |

---

### OwnerDashboardController

| Responsibilities | Collaborators |
|---|---|
| 1. Load the owner's campsites for S12 with their cover photos. | OwnerCampsiteRepository |
| 2. Mark campsites that are in a lottery. | Campsite |
| 3. Report failures with Retry. | Lottery |
|  | Photo |
|  | OwnerDashboardScreen |

---

### OwnerCampsiteController

| Responsibilities | Collaborators |
|---|---|
| 1. Load one of the owner's campsites and its photo for S14. | OwnerCampsiteRepository |
| 2. Generate the campsite's QR code to show, share, or download. | Campsite |
|  | Photo |
|  | CampsiteQr |
|  | OwnerCampsiteScreen |

---

### CampsiteEditController

| Responsibilities | Collaborators |
|---|---|
| 1. Hold the S13 form: name, location, description, amenities, tags, guests, price, coordinates, rules, cancellation policy, open dates, and cover photo. | OwnerCampsiteRepository |
| 2. Fill in the coordinates from the device's location. | Campsite |
| 3. Check each field and show inline errors. | Photo |
| 4. Save the campsite and cover photo, and report a photo that did not save. | CampsiteEditScreen |

---

### OwnerLotteriesController

| Responsibilities | Collaborators |
|---|---|
| 1. List the lotteries the owner hosts and the ones they share in. | LotteryRepository |
| 2. List invitations to add a campsite to another owner's lottery. | Lottery |
| 3. Accept or decline an invitation. | LotteryInvitation |
|  | OwnerLotteriesScreen |

---

### LotteryEditController

| Responsibilities | Collaborators |
|---|---|
| 1. Hold the S15 form: the owner's campsites, other owners' campsites to invite, registration and booking dates, winner count, and waitlist limit. | LotteryRepository |
| 2. Check the dates and numbers before saving. | OwnerCampsiteRepository |
| 3. Create or update the lottery, and allow editing only until registration closes. | Lottery |
|  | Campsite |
|  | LotteryEditScreen |

---

### LotteryManagementController

| Responsibilities | Collaborators |
|---|---|
| 1. Load one lottery, its waitlist, and its winners for S16. | LotteryRepository |
| 2. Switch between the waitlist and winners tabs. | Lottery |
| 3. Confirm, then end registration early. | WaitlistEntrant |
|  | LotteryManagementScreen |

---

### OwnerNoticesController

| Responsibilities | Collaborators |
|---|---|
| 1. Load the owner's lotteries that are not drawn yet, and the notices already sent, for S18. | LotteryRepository |
| 2. Check the chosen lottery and notice text before sending. | OwnerCampsiteRepository |
| 3. Send the notice and show how many entrants received it. | OwnerNoticeRepository |
|  | OwnerNotice |
|  | OwnerNoticesScreen |

---

### OwnerReservationsController

| Responsibilities | Collaborators |
|---|---|
| 1. Pick one of the owner's campsites and show its booked nights on a monthly calendar. | OwnerReservationRepository |
| 2. List its bookings in Active, Past, and Cancelled tabs. | MessageRepository |
| 3. Open a booking's details. | OwnerCampsiteRepository |
| 4. Confirm, then reject a booking with an optional reason. | Reservation |
| 5. Open a private chat with a booking's entrant. | BookingCalendar |
|  | OwnerReservationsScreen |

---

### LocalBookingController

| Responsibilities | Collaborators |
|---|---|
| 1. While the owner's app is open, process booking requests for the owner's campsites. | LocalBookingRepository |
| 2. Recheck when an owned reservation changes; otherwise poll, slowing to once a minute while nothing changes. | MainActivity |
| 3. Show failures, with Retry and Dismiss. |  |

---

### LocalLotteryDrawController

| Responsibilities | Collaborators |
|---|---|
| 1. While the owner's app is in the foreground, check their lotteries' deadlines every five seconds and whenever they change. | LocalLotteryDrawRepository |
| 2. Draw a lottery once its registration closes. | Lottery |
| 3. Retry passing failures on the next check; stop retrying others until the data changes or the owner taps Retry. | MainActivity |

---

### AdminCampsitesController

| Responsibilities | Collaborators |
|---|---|
| 1. Load every campsite with its owner's name for the S19 Campsites tab. | AdminRepository |
| 2. Filter the list by name, location, or owner as the admin types. | Campsite |
| 3. Show removed listings after active ones. | AdminCampsitesScreen |

---

### AdminCampsiteController

| Responsibilities | Collaborators |
|---|---|
| 1. Load one campsite, its owner's name, and its cover photo for an admin. | AdminRepository |
| 2. Confirm, then remove the listing and show it as removed. | CampsiteDetailsRepository |
| 3. Report a failed load or removal with Retry. | AdminCampsiteScreen |

---

### AdminProfilesController

| Responsibilities | Collaborators |
|---|---|
| 1. Load every profile and label it Admin, Owner, or Entrant. | AdminRepository |
| 2. Filter profiles by name, email, or phone. | UserProfile |
| 3. Confirm, then remove a profile, or an owner with all their campsites. | Campsite |
| 4. Never remove an admin or an already removed profile. | AdminProfilesScreen |

---

### AdminImagesController

| Responsibilities | Collaborators |
|---|---|
| 1. List every uploaded image with the campsite or profile it belongs to and its owner, for the S19 Images tab. | AdminImageRepository |
| 2. Confirm, then remove an image. | AdminRepository |
| 3. Report failures with Retry. | Photo |
|  | AdminImagesScreen |

---

### AdminRatingsController

| Responsibilities | Collaborators |
|---|---|
| 1. List every rating and review with its campsite and rater, for the S19 Ratings tab. | AdminRatingRepository |
| 2. Confirm, then remove a rating, or only its written review. | AdminRepository |
| 3. Report failures with Retry. | Rating |
|  | AdminRatingsScreen |

---

### AdminLogsController

| Responsibilities | Collaborators |
|---|---|
| 1. Load the S20 logs of every notification the app sent and every message an owner sent. | AdminLogRepository |
| 2. Show sender and recipient names, and switch between the two logs. | AdminRepository |
|  | AdminLogEntry |
|  | AdminLogsScreen |

---

## Backend worker

### LotteryWorker

| Responsibilities | Collaborators |
|---|---|
| 1. Run with trusted Firebase credentials, from GitHub Actions or the lottery automation server. | Lottery |
| 2. Find open lotteries whose registration has closed and that have not been drawn. | WaitlistEntrant |
| 3. Choose unique winners at random and mark each waitlist entry won or lost. | BookingOffer |
| 4. Create a booking offer for each winner and mark the lottery drawn, all in one transaction. | NotificationOutbox |
|  | LotteryAutomationServer |

---

### NotificationOutbox

| Responsibilities | Collaborators |
|---|---|
| 1. Save each entrant's win or loss to their inbox in the same transaction as the draw. | LotteryWorker |
| 2. Link a winner's notification to their booking offer. | UserProfile |
| 3. Queue an optional push for NotificationDelivery. | NotificationDelivery |

---

### NotificationDelivery

| Responsibilities | Collaborators |
|---|---|
| 1. Publish each pending lottery result to the entrant's inbox once. | NotificationOutbox |
| 2. Send a push only when the entrant allows notifications and has a device token. | LotteryNotification |
| 3. Claim each push before sending so two runs never send it twice. | UserProfile |
| 4. Retry failed pushes without repeating inbox items. | LotteryMessagingService |

---

### ReservationConfirmationWorker

| Responsibilities | Collaborators |
|---|---|
| 1. Confirm only booking requests the entrant explicitly accepted. | Reservation |
| 2. Lock every night, use up the offer, and save the confirmation notice in one transaction. | BookingOffer |
| 3. Keep processing other requests when one is malformed. | BookedNight |
|  | Campsite |
|  | BookingProcessor |

---

### ReservationRejectionWorker

| Responsibilities | Collaborators |
|---|---|
| 1. Release the nights of stays the owner rejected. | Reservation |
| 2. Reopen the offer after a pending request is rejected so the winner can try again. | BookingOffer |
| 3. Record each rejection as processed once, without sending a second notice. | BookedNight |
|  | BookingProcessor |

---

### ReservationCancellationWorker

| Responsibilities | Collaborators |
|---|---|
| 1. Complete requested cancellations. | Reservation |
| 2. Release only the nights still held by that booking. | BookedNight |
| 3. Save the cancellation and its inbox notice together. | InboxNotification |

---

### OfferReplacementWorker

| Responsibilities | Collaborators |
|---|---|
| 1. When a winner declines, draw one replacement from the remaining entrants without rerunning the draw. | BookingOffer |
| 2. Keep the other winners and the original deadline. | Lottery |
| 3. Record each decline once, even when nobody is left to draw. | WaitlistEntrant |
|  | BookingProcessor |

---

### BookingProcessor

| Responsibilities | Collaborators |
|---|---|
| 1. Run rejection cleanup, confirmations, and replacements in one sweep. | ReservationConfirmationWorker |
| 2. Handle a single changed reservation or offer from an event. | ReservationRejectionWorker |
| 3. Keep going when one stage fails, and report every error so a later run retries. | OfferReplacementWorker |
|  | BookingAutomationServer |

---

### LotteryAutomationServer

| Responsibilities | Collaborators |
|---|---|
| 1. Receive authenticated events when lotteries change, and scheduled deadline checks. | LotteryWorker |
| 2. Reread Firestore instead of trusting the event, then draw due lotteries. | Lottery |
| 3. Acknowledge an event only after its draw is saved. |  |

---

### BookingAutomationServer

| Responsibilities | Collaborators |
|---|---|
| 1. Receive authenticated events when reservations or offers change, and run scheduled sweeps. | BookingProcessor |
| 2. Take the document from the verified event path and reread it. | Reservation |
| 3. Acknowledge only completed work so failures are retried. | BookingOffer |
