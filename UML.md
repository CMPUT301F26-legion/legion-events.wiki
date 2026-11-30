# UML Class Diagrams

Fourteen class diagrams cover every class in the app as of the final checkpoint: one model overview, then one diagram per slice of the Part 3 and Part 4 work splits. The Graphviz source for each image is stored next to it in the wiki repo (`images/uml/*.dot`).

**Notation**
- Hollow triangle: extends (the Firebase classes implement the repository interfaces).
- Open arrow: one-way navigability.
- Filled diamond: composition (the owner creates and owns the part).
- Hollow diamond: aggregation.
- Numbers at each end are multiplicities.
- Each class has three compartments: name, then attributes and constructor parameters, then methods. `+` is public and `-` is private.
- `~` is internal (module) visibility. `#` is protected (only MainActivity's lifecycle methods).
- Grey boxes are interfaces, green boxes are model classes, blue boxes are controllers, and orange boxes are views.
- A class drawn in another slice's diagram shows only the members that slice uses; `...` marks members left out.

## Model overview

The model classes and how they link through Firestore document IDs, including reservations, booked nights, ratings, and private conversations.

![Model overview UML class diagram](images/uml/overview.png)

## Profile and device identity

Covers US 01.07.03, 01.08.01, 01.08.02, 01.09.01, 01.10.01, and 01.11.01 (Person 1). S11 adds, changes, and removes the profile image, and before a profile is deleted, `AccountCleanup` leaves open waiting lists, declines open offers, and requests cancellation of upcoming reservations.

![Profile and device identity UML class diagram](images/uml/profile_identity.png)

## Campsite discovery

Covers US 01.01.01, 01.01.02, 01.01.03, 01.01.04, 01.01.05, and 01.12.01, including QR code scanning (Person 2). The search screen filters by location, available date, and number of guests, and campsite details show ratings and reviews.

![Campsite discovery UML class diagram](images/uml/campsite_discovery.png)

## Owner campsites

Covers US 02.01.01 to 02.01.04, 02.02.01, and 02.03.01 (Person 3).

![Owner campsites UML class diagram](images/uml/owner_campsites.png)

## Lottery setup and management

Covers US 02.04.01 to 02.04.08 and 02.09.01 (Person 4). An owner can invite other owners' campsites into a lottery, and the invited owners accept or decline on the Lotteries tab. S16 can also end registration early.

![Lottery setup and management UML class diagram](images/uml/lottery_setup.png)

## Booking offers

Covers US 01.04.03: viewing booking offers and declining one (Person 6).

![Booking offers UML class diagram](images/uml/booking_offers.png)

## Booking flow

Covers US 01.04.01, 01.04.02, 02.11.01, and 01.05.01 (Person 6). A winner opens an offer, chooses a campsite, dates, and guests, accepts the campsite rules and cancellation policy, reviews the request, and submits it. The owner's device processes requested reservations through `LocalBookingController`.

![Booking flow UML class diagram](images/uml/booking_flow.png)

## Lottery draw and booking workers

Covers US 02.05.01, 01.03.01, and 01.03.02, plus the worker steps for booking (Person 6). The worker is a separate Kotlin program in `lottery-worker/` that a GitHub Actions workflow runs on a schedule. It draws winners, creates their booking offers, and queues notifications. Other commands deliver queued notifications, confirm or release requested reservations, replace declined offers, and process cancellation requests. `LocalLotteryDrawController` draws a lottery on the owner's device when registration closes.

![Lottery draw and booking workers UML class diagram](images/uml/lottery_worker.png)

## Waitlist and notifications

Covers US 01.01.06, 01.02.01, 01.02.02, 02.10.01, and 02.10.02 (Person 5), plus the lottery result inbox from Person 6. Entrants join an open lottery from campsite details and leave it from My lotteries. Owners send a notice to a lottery's waitlist from the Notices tab and see every notice they sent. Lottery results, reservation confirmations and cancellations, and owner notices all appear in the entrant's inbox, and `InboxAlertWatcher` shows a phone notification for each new one when notifications are on.

![Waitlist and notifications UML class diagram](images/uml/waitlist_notifications.png)

## Entrant reservations and ratings

Covers US 01.05.02, 01.06.01, 01.06.02, 01.07.01, 01.07.02, 01.13.01, and 01.13.02 (Person 2). Entrants see active, past, and cancelled reservations, download a confirmation or cancellation CSV, request a cancellation, and rate and review a past stay.

![Entrant reservations and ratings UML class diagram](images/uml/entrant_reservations.png)

## Owner reservations

Covers US 02.06.01, 02.07.01, 02.07.02, 02.07.03, and 02.08.01 (Person 3). S17 shows the booked-dates calendar and the Active, Past, and Cancelled tabs, accepts or rejects a requested booking, and opens a private chat with the entrant.

![Owner reservations UML class diagram](images/uml/owner_reservations.png)

## Private messaging and accessibility

Covers US 01.14.01, 02.12.01, and WOW-01 (Person 5). Entrants and owners exchange private messages in a conversation about a campsite or reservation. The accessibility settings change colours, text size, and button size across the app.

![Private messaging and accessibility UML class diagram](images/uml/messaging_accessibility.png)

## Admin moderation

Covers US 03.04.01, 03.01.01, 03.05.01, 03.02.01, and 03.07.01 (Person 1). The S19 Campsites tab lists every campsite, including removed ones, with search; its details screen removes a listing. The Profiles tab lists every profile with its role and removes a profile, or an owner together with all of their campsites. Removing sets `active` to false on a campsite or `disabled` to true on a profile, because the security rules never allow deleting either.

![Admin moderation UML class diagram](images/uml/admin_moderation.png)

## Admin images, ratings, and logs

Covers US 03.03.01, 03.06.01, 03.08.01, 03.09.01, 03.10.01, 03.11.01, and 03.12.01 (Person 4). The S19 Images and Ratings tabs list every uploaded image and rating and remove one, or only a rating's review. S20 shows the logs of all notifications and owner-to-entrant messages. An admin can also use the entrant and owner screens.

![Admin images, ratings, and logs UML class diagram](images/uml/admin_images_logs.png)
