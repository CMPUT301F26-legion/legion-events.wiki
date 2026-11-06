# UML Class Diagrams

Seven class diagrams cover every class in the app as of the half-way checkpoint: one model overview, then one diagram per slice of the work split. The Graphviz source for each image is stored next to it in the wiki repo (`images/uml/*.dot`).

**Notation**
- Hollow triangle: extends (the Firebase classes implement the repository interfaces).
- Open arrow: one-way navigability.
- Filled diamond: composition (the owner creates and owns the part).
- Hollow diamond: aggregation.
- Numbers at each end are multiplicities.
- Each class has three compartments: name, then attributes and constructor parameters, then methods. `+` is public and `-` is private.
- `~` is internal (module) visibility. Nothing in the app is `protected`.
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

Covers US 02.05.01, 01.03.01, and 01.03.02 (Person 6). The worker is a separate Kotlin program in `lottery-worker/` that a GitHub Actions workflow runs on a schedule. It draws winners, creates their booking offers, and queues notifications.

![Lottery draw worker UML class diagram](images/uml/lottery_worker.png)

Waitlist and notification classes (Person 5) will be added when that work is merged.
