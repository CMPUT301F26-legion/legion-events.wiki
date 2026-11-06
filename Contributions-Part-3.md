# Contributions: Part 3 (Half-Way Checkpoint)

Period: October 26 to November 6, 2026.

Part 3 covers 33 of the 60 user stories. Each member owns a vertical slice and writes its model, view, controller, tests, KDoc, and file header comments. The other 27 stories are deferred to Part 4.

Status reflects pull requests merged into `main` as of November 6. All 33 Part 3 stories are merged, and their issues are closed.

## Summary

| Member | Slice | User stories | Merged pull requests |
|---|---|---|---|
| Jiawen Sun | Person 1: Profile and identity | US 01.09.01, 01.07.03, 01.08.01, 01.10.01, 01.11.01 | #67, #68, #69, #72, #73, #76, #78, #83, #85, #86, #88, #89 |
| balkirat-chahal | Person 2: Campsite discovery | US 01.01.01, 01.01.03, 01.01.04, 01.01.05, 01.12.01 | #63, #64, #65, #66, #82 |
| jvnguye1 | Person 3: Owner campsites | US 02.01.01, 02.01.02, 02.01.03, 02.01.04, 02.02.01, 02.03.01 | #74 |
| Jus1inLi | Person 4: Owner lottery setup | US 02.04.01 to 02.04.07, 02.09.01 | #70, #75, #77 |
| ShiHeng-Qi | Person 5: Waitlist and notifications | US 01.01.06, 01.02.01, 01.02.02, 02.10.01, 02.10.02 | Implemented by Jiawen Sun in #89 |
| bgodlonton | Person 6: Lottery draw and results | US 02.05.01, 01.03.01, 01.03.02, 01.04.03 | #71, #79, #80, #84 |

## Details

### Jiawen Sun (Person 1)
- **#67:** `ProfileRepository`, `FirebaseProfileRepository`, and `ProfileController` for editing name, email, and phone, the notification opt-out, and profile deletion. Unit tests in `ProfileControllerTest`.
- **#68:** S01 Welcome, S11 Profile and settings, the app policy screen, and the placeholder screen.
- **#69:** Navigation skeleton with a route for every mockup screen (S01 to S20) and the entrant bottom bar. S11 links to the owner dashboard (S12) and, for admins, the admin dashboard (S19). Intent tests in `ProfileNavigationTest`.
- **#72, #76:** File header comments for all Person 1 files.
- **#73:** Updated the `UserProfile` CRC card, added `ProfileRepository` and `ProfileController` cards, and added the profile UML class diagram (`doc/uml`).
- Updated the Firestore security rules so users can delete their own profile.
- **#78, #83:** UML class diagrams for the whole app on the [UML](UML) page and in `doc/uml`.
- **#85:** CRC cards updated to match the code, on the [CRC Cards](CRC-Cards) page and in `images/crc_cards`.
- **#86, #88:** AI use citation in the README.
- **#89:** The Person 5 stories: joining a lottery from S04 and leaving it from S06 (US 01.01.06, 01.02.01, 01.02.02), and S18 owner notices with the sent list, shown in the S07 inbox (US 02.10.01, 02.10.02). Unit tests in `WaitlistControllerTest` and `OwnerNoticesControllerTest`, intent tests in `WaitlistNavigationTest`. Added the `ownerNotices` Firestore rule. Also updated the UML diagrams, CRC cards, and mockups for this work.
- Updated the S04, S06, S06b, S07, S11, S18, and S21 mockups in Figma and on the [mockups](mockups) page to match the app.
- Reviewed #74 and #75.

### balkirat-chahal (Person 2)
- **#63:** Account creation on first launch with anonymous Firebase sign-in (the basis of US 01.09.01), and the `model`, `view`, `controller` package structure.
- **#64:** Campsite search and results.
- **#65:** App theme (light and dark mode).
- **#66:** Campsite details screen (S04). Added a placeholder button for QR scanning (US 01.12.01).
- **#82:** S05 QR code scanning into campsite details (US 01.12.01). Tests in `QrScanControllerTest` and `QrScanNavigationTest`.
- Tests: `CampsiteSearchTest`, `CampsiteDetailsTest`, `CampsiteListControllerTest`, `CampsiteDetailsControllerTest`, and the onboarding tests.
- Reviewed #77.

### jvnguye1 (Person 3)
- **#74:** S12 Owner dashboard, S13 Add or edit campsite, and S14 Owner campsite details with QR code generation, sharing, and download. Defined the QR payload format (`legionevents://campsite/{campsiteId}`). Unit tests for the three controllers and intent tests in `OwnerCampsiteNavigationTest`.

### Jus1inLi (Person 4)
- **#70:** `Lottery` model and `LotteryRepository` interface.
- **#75:** S15 Create or edit lottery, with `FirebaseLotteryRepository` and `LotteryEditController`. Aligned the `Lottery` fields with the Firestore security rules. Unit tests in `LotteryEditControllerTest`.
- **#77:** Owner Lotteries tab and S16 Lottery management, including the waiting list (US 02.09.01). Intent tests for the Lotteries tab, S15, and S16.
- Reviewed #68 and #69.

### ShiHeng-Qi (Person 5)
- No Part 3 pull requests. The Person 5 stories were implemented by Jiawen Sun in #89.

### bgodlonton (Person 6)
- **#71:** `BookingOffer` model and `FirebaseOfferRepository`: loading the signed-in user's offers and declining an offer in a Firestore transaction (US 01.04.03). Unit tests in `FirebaseOfferRepositoryTest`.
- **#79:** Booking offer screens and the decline flow (US 01.04.03). Tests in `BookingOfferControllerTest`, `BookingOffersControllerTest`, and `BookingOfferNavigationTest`.
- **#80:** The lottery draw worker in `lottery-worker/`, run by GitHub Actions, which draws winners once after registration closes (US 02.05.01). Tests in `LotteryWorkerTest`.
- **#84:** Win and loss notifications: delivery to the S07 inbox and push notifications (US 01.03.01, 01.03.02).
- Reviewed and approved #70.
