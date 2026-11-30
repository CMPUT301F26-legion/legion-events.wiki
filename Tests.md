# Tests

The app has three kinds of automated tests. Run them from the repo root.

| Kind | Folder | What it checks | Command |
|---|---|---|---|
| Unit tests | `app/src/test` | Models, controllers, and repositories on the JVM, with fake repositories instead of Firebase | `./gradlew testDebugUnitTest` |
| Intent (UI) tests | `app/src/androidTest` | Whole screens and navigation on an emulator: the test taps buttons, types text, and checks what appears, using fake repositories | `./gradlew connectedDebugAndroidTest` |
| Firestore rules tests | `tests/firestore` | Who may read or write each collection, on the Firestore emulator | `firebase emulators:exec --only firestore "cd tests/firestore && npm test"` |

## Results on `main` (November 30)

| Kind | Tests | Result |
|---|---|---|
| Unit tests | 463 tests in 57 classes | All pass. The 6 skipped tests are `ProfileChatRulesIntegrationTest`, which needs a Firestore emulator (`CHAT_RULES_EMULATOR_HOST`); it passes when one is running. |
| Intent tests | 94 tests in 28 classes | Full suite run on November 29 on a 1080×2400 emulator: 92 of 92 passed. `OpenInMapsTest` (2 tests) was added on November 30. The full suite was also run on a 720×1280 screen in #140. |
| Firestore rules tests | 103 tests in 12 files | All pass. |

Three instrumented tests (`FirebaseRegistrationIntegrationTest` and both tests in `BookingOfferFirebaseIntegrationTest`) are opt-in live checks against a Firebase test project. They return immediately unless their test arguments are set.

## How the intent tests work

Our UI is written in Jetpack Compose, so the intent tests use Compose's test rule (`createComposeRule`, `onNodeWithText`, `performClick`) instead of Espresso. They drive the real `AppNavigation` router and the real screens and controllers. Only the repositories are replaced by in-memory fakes, so no test reads or changes real Firebase data.

`AdminRemovalLiveTest` runs two copies of the app side by side, an admin and an entrant, on the same in-memory data. This checks what the other user sees right after an admin acts, without a second device.

To run one intent test class on one emulator:

```
ANDROID_SERIAL=emulator-5558 ./gradlew connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.example.legion_events.LotteryNavigationTest
```

`connectedDebugAndroidTest` uninstalls the app when it finishes, which resets that emulator's device account. Run it on a separate test emulator, not one used for demos or manual testing.

## Intent tests by screen

| Test class | Screens | User stories |
|---|---|---|
| `OnboardingNavigationTest` | Account setup, S01 welcome, Account disabled | US 01.09.01 |
| `ProfileNavigationTest` | S01, policy, S11 profile, opt-out, owner and admin entry points, S11b entry | US 01.07.03, 01.08.01, 01.10.01, 01.11.01, 03.11.01 |
| `ProfilePhotoNavigationTest` | S11 profile picture | US 01.08.02 |
| `NotificationOptOutTest` | S11 opt-out switch and S07 Inbox | US 01.10.01 |
| `AccessibilityTest` | S11b Accessibility settings | WOW-01 |
| `ThemeSelectionTest` | Light and dark appearance | WOW-01 |
| `CampsiteSearchTest` | S02/S03 search and filters | US 01.01.01, 01.01.02, 01.01.03, 01.01.04 |
| `CampsiteDetailsTest` | S04 campsite details | US 01.01.05 |
| `OpenInMapsTest` | S04 Open in Maps | Campsite location |
| `QrScanNavigationTest` | S05 QR scanning | US 01.12.01 |
| `WaitlistNavigationTest` | Join and leave a waitlist, owner notices | US 01.01.06, 01.02.01, 01.02.02, 02.10.01, 02.10.02 |
| `BookingOfferNavigationTest` | Lottery result and booking offer, decline | US 01.03.01, 01.03.02, 01.04.03 |
| `BookingFlowScreenTest` | S08 booking flow, S08b rules | US 01.04.01, 01.04.02, 02.11.01 |
| `ReservationConfirmationTest` | S09 confirmation and CSV | US 01.05.01, 01.05.02, 01.07.02 |
| `ReservationNavigationTest` | S10 stays, cancellation | US 01.06.01, 01.06.02, 01.07.01 |
| `RatingNavigationTest` | S10c rate a stay and write a review | US 01.13.01, 01.13.02 |
| `MessagesNavigationTest` | Messages list and private chat | US 01.14.01 |
| `OwnerCampsiteNavigationTest` | S12 to S14 owner campsites | US 02.01.01 to 02.03.01 |
| `LotteryNavigationTest` | Lotteries tab, S15 create and edit, S16 manage, End registration now | US 02.04.01, 02.04.05, 02.04.06, 02.09.01 |
| `OwnerReservationsNavigationTest` | S17 owner reservations, messaging an entrant | US 02.06.01, 02.07.01, 02.07.02, 02.07.03, 02.08.01, 02.12.01 |
| `AdminNavigationTest` | S19 Campsites and Profiles tabs | US 03.04.01, 03.01.01, 03.05.01, 03.02.01, 03.07.01 |
| `AdminRemovalLiveTest` | S19 removals seen on another user's open app | US 03.02.01, 03.07.01, 03.05.01 |
| `AdminImagesNavigationTest` | S19 Images tab | US 03.06.01, 03.03.01 |
| `AdminRatingsNavigationTest` | S19 Ratings tab | US 03.09.01, 03.10.01 |
| `AdminLogsNavigationTest` | S20 Admin logs | US 03.08.01, 03.12.01 |

`BookingOfferFirebaseIntegrationTest` and `FirebaseRegistrationIntegrationTest` are the opt-in live checks described above. `ExampleInstrumentedTest` is the Android Studio template.

Shared lotteries (US 02.04.08) have no intent test. They are covered by `multi-owner-lottery.test.mjs` in the rules tests, by unit tests of the lottery controllers and repositories, and by a manual test with two owners and one entrant.

## Firestore rules tests

| File | What it checks |
|---|---|
| `existing-permissions.test.mjs` | Profiles, campsites, waitlists, and notices from Parts 2 and 3 |
| `lottery-edit.test.mjs` | Editing a lottery until registration closes (US 02.04.06) |
| `end-registration.test.mjs` | Ending registration early from S16 |
| `local-draw.test.mjs` | The owner's app drawing winners after registration closes |
| `local-booking.test.mjs`, `booking-contract.test.mjs`, `booking-worker.test.mjs` | Booking offers, booking requests, and reservations |
| `multi-owner-lottery.test.mjs` | Shared lotteries, invitations, and accepting or declining them (US 02.04.08) |
| `reviews.test.mjs` | Ratings and reviews (US 01.13.01, 01.13.02) |
| `owner-messages.test.mjs` | Owners can only start a chat with an entrant who has a requested or confirmed booking at their campsite (US 02.12.01) |
| `admin-logs.test.mjs` | Admin reads of notifications and messages (US 03.08.01, 03.12.01) |
| `admin-ratings.test.mjs` | Admin removal of ratings and reviews (US 03.09.01, 03.10.01) |
