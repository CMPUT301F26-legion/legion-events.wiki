# UML Class Diagrams

Nine class diagrams cover every class in the app as of the half-way checkpoint: one model overview, then one diagram per slice of the work split. The Graphviz source for each image is stored next to it in the wiki repo (`images/uml/*.dot`).

**Notation**
- Hollow triangle: extends (the Firebase classes implement the repository interfaces).
- Open arrow: one-way navigability.
- Filled diamond: composition (the owner creates and owns the part).
- Hollow diamond: aggregation.
- Numbers at each end are multiplicities.
- Each class has three compartments: name, then attributes and constructor parameters, then methods. `+` is public and `-` is private.
- `~` is internal (module) visibility. `#` is protected (only MainActivity's lifecycle methods).
- Grey boxes are interfaces, green boxes are model classes, blue boxes are controllers, and orange boxes are views.

## Model overview

The model classes and how they link through Firestore document IDs.

![Model overview UML class diagram](images/uml/overview.png)

## Profile and device identity

Covers US 01.07.03, 01.08.01, 01.09.01, 01.10.01, and 01.11.01 (Person 1).

![Profile and device identity UML class diagram](images/uml/profile_identity.png)

## Campsite discovery

Covers US 01.01.01, 01.01.03, 01.01.04, 01.01.05, and 01.12.01, including QR code scanning (Person 2).

![Campsite discovery UML class diagram](images/uml/campsite_discovery.png)

## Owner campsites

Covers US 02.01.01 to 02.01.04, 02.02.01, and 02.03.01 (Person 3).

![Owner campsites UML class diagram](images/uml/owner_campsites.png)

## Lottery setup and management

Covers US 02.04.01 to 02.04.07 and 02.09.01 (Person 4).

![Lottery setup and management UML class diagram](images/uml/lottery_setup.png)

## Booking offers

Covers US 01.04.03: viewing booking offers and declining one (Person 6).

![Booking offers UML class diagram](images/uml/booking_offers.png)

## Lottery draw worker

Covers US 02.05.01, 01.03.01, and 01.03.02 (Person 6). The worker is a separate Kotlin program in `lottery-worker/` that a GitHub Actions workflow runs on a schedule. It draws winners, creates their booking offers, and queues notifications. A second command, `deliver-notifications`, publishes queued results to each entrant's inbox and sends a push when allowed.

![Lottery draw worker UML class diagram](images/uml/lottery_worker.png)

## Waitlist and notifications

Covers US 01.01.06, 01.02.01, 01.02.02, 02.10.01, and 02.10.02 (Person 5), plus the lottery result inbox from Person 6. Entrants join an open lottery from campsite details and leave it from My lotteries. Owners send a notice to a lottery's waitlist from the Notices tab and see every notice they sent. Lottery results and owner notices both appear in the entrant's inbox.

![Waitlist and notifications UML class diagram](images/uml/waitlist_notifications.png)

## Admin moderation

Covers US 03.04.01, 03.01.01, 03.05.01, 03.02.01, and 03.07.01 (Person 1). The S19 Campsites tab lists every campsite, including removed ones, with search; its details screen removes a listing. The Profiles tab lists every profile with its role and removes a profile, or an owner together with all of their campsites. Removing sets `active` to false on a campsite or `disabled` to true on a profile, because the security rules never allow deleting either.

![Admin moderation UML class diagram](images/uml/admin_moderation.png)
