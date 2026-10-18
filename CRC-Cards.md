# CRC Cards

CRC cards for the CMPUT 301 project.

---

## UserProfile

| Responsibilities | Collaborators |
|---|---|
| 1. Keep the user ID, name, email, phone, alert setting, and photo ID. | FirebaseRepository |
| 2. Remember if the user is blocked from owner actions. | Campsite |
| 3. Let the same account use entrant, owner, or admin pages when allowed. | Reservation |
| 4. Delete profiles. | Photo |

---

## Campsite

| Responsibilities | Collaborators |
|---|---|
| 1. Keep name, location, GPS point, guest limit, price, rules, tags, rating, and photo ID. | UserProfile |
| 2. Provide a unique QR code that links to this campsite. | Lottery |
| 3. Keep which nights the owner made available. | Reservation |
| 4. Show info to entrants, and allow its owner to edit it. | BookedNight |
| | Photo |
| | Rating |

---

## Lottery

| Responsibilities | Collaborators |
|---|---|
| 1. Keep the campsite IDs, registration start/end, booking start/end, winner count, and waitlist limit. | Campsite |
| 2. Show if joining is open or closed. | WaitlistEntry |
| 3. Keep a status so the draw happens only once. | BookingOffer |
| | LotteryWorker |

---

## WaitlistEntry

| Responsibilities | Collaborators |
|---|---|
| 1. Keep one user ID and one lottery ID. | UserProfile |
| 2. Keep joined, left, won, or lost status. | Lottery |
| 3. Stop the same user from joining the same lottery twice. | FirebaseRepository |
| | LotteryWorker |

---

## BookingOffer

| Responsibilities | Collaborators |
|---|---|
| 1. Store which winning user may book and which lottery they won. | Lottery |
| 2. Remember offer status: open, used, declined, or expired. | UserProfile |
| 3. Allow choosing only an offered campsite and free dates. | Reservation |
| | FirebaseRepository |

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
| 3. Free the night when the booking is cancelled or rejected. | FirebaseRepository |

---

## AppNotification

| Responsibilities | Collaborators |
|---|---|
| 1. Store sender, recipient, type, message, and time. | UserProfile |
| 2. Remember whether it should be pushed and if it was sent. | Reservation |
| 3. Keep records for owners and admins when allowed. | LotteryWorker |
| 4. Send notifications from an owner to entrants who joined that owner's campsite lottery waitlist. | |

---

## OwnerMessage

| Responsibilities | Collaborators |
|---|---|
| 1. Store a text message sent by an owner to a booked entrant. | UserProfile |
| 2. Tie the message to a reservation. | Reservation |
| 3. Allow the recipient and admin to view it; no entrant reply button. | FirebaseRepository |

---

## Photo

| Responsibilities | Collaborators |
|---|---|
| 1. Keep a compressed JPG/WebP image in a Firestore document. | UserProfile |
| 2. Remember whether it belongs to a profile or campsite. | Campsite |
| 3. Allow its owner or an admin to remove it. | FirebaseRepository |

---

## Rating

| Responsibilities | Collaborators |
|---|---|
| 1. Keep one 1–5 score per user per campsite. | UserProfile |
| 2. Help display an average rating on campsite cards. | Campsite |
| | FirebaseRepository |

---

## FirebaseRepository

| Responsibilities | Collaborators |
|---|---|
| 1. Be the one main place where Kotlin reads/writes Firestore and gets the current Firebase user. | UserProfile |
| 2. Use transactions when joining waitlists and booking nights. | Campsite |
| 3. Enforce owner and admin permissions. | Lottery |
| 4. Load campsite data, users, offers, photos, alerts, ratings, and messages. | WaitlistEntry |
| 5. Find campsites by location, dates, and guest count. | BookingOffer |
| 6. Remove campsites and profiles. | Reservation |
| | BookedNight |
| | AppNotification |
| | OwnerMessage |
| | Photo |
| | Rating |

---

## LotteryWorker

| Responsibilities | Collaborators |
|---|---|
| 1. Run from GitHub Actions around once per hour using the Firebase Admin SDK. | Lottery |
| 2. Find closed lotteries that have not been drawn. | WaitlistEntry |
| 3. Choose unique winners, save winner/loser records, and create booking offers. | BookingOffer |
| 4. Send pending FCM notifications and save results without exposing secret keys in the app. | AppNotification |