# Contributions: Part 4 (Final Checkpoint)

Period: November 6 to November 30, 2026.

Part 4 covers the 27 stories deferred from Part 3, WOW-01, and the six stories added in the updated project description (US 01.08.02, 01.13.02, 01.14.01, 02.04.08, 03.09.01, 03.10.01). Each member owns a vertical slice and writes its model, view, controller, tests, KDoc, file header comments, UML, and mockups.

Status reflects pull requests merged into `main` as of November 30. All 66 user stories and WOW-01 are merged, and their issues are closed.

## Summary

| Member | Slice | User stories | Merged pull requests |
|---|---|---|---|
| bgodlonton | A: Booking flow | US 01.04.01, 01.04.02, 02.11.01, 01.05.01 | #93, #107, #120, #122 |
| balkirat-chahal | B: Entrant reservations, ratings, chat, profile picture | US 01.06.01, 01.06.02, 01.05.02, 01.07.01, 01.07.02, 01.13.01, 01.13.02, 01.14.01, 01.08.02 | #95, #96, #101, #102, #106, #113, #128 |
| jvnguye1 | C: Owner reservations | US 02.06.01, 02.07.01, 02.07.02, 02.07.03, 02.08.01 | #104 |
| ShiHeng-Qi | D: Messaging, filtering, WOW | US 02.12.01, 01.01.02, WOW-01 | #125, #126, #127, #149 |
| Jiawen Sun (SturkaCircutz) | E: Admin moderation, shared lotteries; sprint records | US 03.04.01, 03.01.01, 03.05.01, 03.02.01, 03.07.01, 02.04.08 | #90, #97, #98, #99, #100, #105, #123, #124, #131, #132, #133, #134, #135, #136, #137, #138, #139, #140, #143, #144, #145, #146, #147, #148 |
| Jus1inLi | F: Admin images, ratings, and logs; integration lead | US 03.06.01, 03.03.01, 03.08.01, 03.12.01, 03.11.01, 03.09.01, 03.10.01 | #91, #92, #94, #108, #109, #110, #111, #112, #129, #130, #141, #142 |

## Details

### bgodlonton: A, Booking flow
- #107: fixed the lottery draw and notifications after the Part 3 demo; the owner's open app now draws winners after registration closes, with matching Firestore rules.
- #120: booking offers backend: offers, booking requests, and reservation confirmation.
- #122: S08 booking flow (see available dates, choose the campsite and dates in a multiple-campsite lottery) and S08b rules confirmation (US 01.04.01, 01.04.02, 02.11.01, 01.05.01).
- #93: storyboard screen fixes for the Part 3 checkpoint.

### balkirat-chahal: B, Entrant reservations
- #95, #96: S10 active and past reservations with the `Reservation` model and `ReservationRepository` (US 01.06.01, 01.06.02).
- #101: S09 reservation confirmation with CSV download (US 01.05.02).
- #102: cancelling a reservation, with a confirmation and CSV (US 01.07.01, 01.07.02).
- #106: S10c rate a campsite after a stay (US 01.13.01).
- #113: Messages and Chat screens for private entrant–owner chat (US 01.14.01), and adding, changing, or removing a profile picture on S11 (US 01.08.02).
- #128: written reviews with ratings (US 01.13.02).
- CRC card updates on the wiki.

### jvnguye1: C, Owner reservations
- #104: S17 owner reservations: booked-dates calendar, Active, Past, and Cancelled tabs, booking details, and rejecting or cancelling a reservation, plus `firestore.rules` in the repo (US 02.06.01, 02.07.01, 02.07.02, 02.07.03, 02.08.01).

### ShiHeng-Qi: D, Messaging, filtering, WOW
- #125: owners message entrants who are reserving their campsite (US 02.12.01).
- #126: filter campsites by location, date, and number of guests (US 01.01.02).
- #127: Accessibility mode on S11b: colour blind colours, text size, and button and control size (WOW-01).
- #149: CRC card images updated to the final code.

### Jiawen Sun (SturkaCircutz): E, Admin moderation
- #97, #98, #99, #100: S19 admin dashboard: browse and remove campsites, browse and remove profiles, remove owners with their campsites, and its UML (US 03.04.01, 03.01.01, 03.05.01, 03.02.01, 03.07.01).
- #124, #138: the Account disabled screen, shown as soon as an admin removes the open account.
- #131, #132, #133: shared lotteries: an owner invites other owners' campsites into one lottery, and they accept or decline (US 02.04.08).
- #123, #134 to #137, #139, #140, #143 to #147: fixes from review and final testing: booking flow review fixes, owner Messages loading, ratings and reviews shown on campsite details, wording, conversation rules, intent tests on short screens, Open in Maps, the date filter hiding booked nights, profile deletion cleanup, phone notifications for new Inbox items, and notice targets.
- #90, #105, #148: file headers and library credits, a small fix, and UML updated to the final code.
- Sprint records, the backlog, the TA feedback page, and the November 23 sprint review on the wiki.

### Jus1inLi: F, Admin images, ratings, and logs; integration lead
- #108: S19 Images tab: browse every uploaded image and remove one (US 03.06.01, 03.03.01).
- #110: S20 Admin logs of notifications and owner-to-entrant messages, and an admin acting as an entrant and owner (US 03.08.01, 03.12.01, 03.11.01).
- #129, #130: S19 Ratings tab: remove a rating, or only its review (US 03.09.01, 03.10.01).
- #109, #111, #112: fixes from the Part 3 demo: owners can edit a lottery until registration closes (US 02.04.06), "End registration now" on S16, and draw failures logged without endless retries.
- #141, #142: fixes from final testing: owner chats start from S17 as campsite threads, so only booked entrants can be messaged and the messages appear in the admin log; Large controls made a separate setting from Large text; one remove button per admin profile card; intent tests for live admin removal, notification opt-out, and control size.
- #91, #92, #94: S16 draw winners, UML sync, and repo cleanup for the Part 3 checkpoint.
- Integration lead: reviewed and merged pull requests, resolved merge conflicts, published the Firestore rules after each rules change, and ran the full unit, intent, and rules test suites before the deadline. Wiki: Tests page, Part F UML, mockup updates, and sprint and meeting notes.
