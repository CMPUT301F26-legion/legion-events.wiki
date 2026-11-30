# Weekly Sprint Meetings

## Part 3 sprint plan

Planned at the October 22 meeting and written up in the Part 3 work split on October 26. Each member owns one slice of user stories for the half-way checkpoint (33 of 60 stories).

| Owner | Slice | Planned user stories |
|---|---|---|
| Jiawen Sun (SturkaCircutz) | Person 1: Profile and identity | US 01.09.01, 01.07.03, 01.08.01, 01.10.01, 01.11.01; navigation skeleton |
| balkirat-chahal | Person 2: Campsite discovery | US 01.01.01, 01.01.03, 01.01.04, 01.01.05, 01.12.01 |
| jvnguye1 | Person 3: Owner campsites | US 02.01.01, 02.01.02, 02.01.03, 02.01.04, 02.02.01, 02.03.01 |
| Jus1inLi | Person 4: Owner lottery setup | US 02.04.01 to 02.04.07, 02.09.01 |
| ShiHeng-Qi | Person 5: Waitlist and notifications | US 01.01.06, 01.02.01, 01.02.02, 02.10.01, 02.10.02 |
| bgodlonton | Person 6: Lottery draw and results | US 02.05.01, 01.03.01, 01.03.02, 01.04.03 |

### Sprint 1: October 22 to October 29
- **Planned:** shared setup (model classes, one repository per model, navigation skeleton, seed data), then each member starts their slice.
- **Done (merged):** #63 account creation and MVC packages, #64 campsite search, #65 app theme (balkirat-chahal).

### Sprint 2: October 29 to November 5
- **Planned:** finish each slice with tests, KDoc, and file header comments.
- **Done (merged):** #66 campsite details; #67, #68, #69 profile, S01/S11 screens, and navigation skeleton; #70 lottery model; #71 booking offer repository; #72, #76 file headers; #73 profile CRC and UML; #74 owner campsite screens S12 to S14; #75 S15 create/edit lottery; #77 S16 lottery management.

### Sprint 3: November 5 to November 6 (checkpoint)
- **Planned:** remaining stories, UML, CRC cards, mockups, and README citations, from the November 5 meeting.
- **Done (merged):** #79 booking offer screens; #80 lottery draw worker; #82 QR scanning; #84 win/loss notifications; #89 waitlist join/leave and owner notices; #78, #83 UML; #85 CRC cards; #86, #88 AI citation.

All 33 planned stories are merged, and their GitHub issues are closed.

## Part 4 sprint plan

Planned in the Part 4 work split after the half-way checkpoint. Part 4 finishes the remaining 28 user stories and the WOW feature. Each member owns one self-contained part; Parts B and C read reservations, so the `Reservation` model, `ReservationRepository`, and the reservations section of SCHEMA.md came first.

| Owner | Part | Planned user stories |
|---|---|---|
| bgodlonton | A: Booking flow | US 01.04.01, 01.04.02, 02.11.01, 01.05.01; demo script |
| balkirat-chahal | B: Entrant reservations | US 01.06.01, 01.06.02, 01.07.01, 01.07.02, 01.05.02, 01.13.01 |
| jvnguye1 | C: Owner reservations | US 02.06.01, 02.07.01, 02.07.02, 02.07.03, 02.08.01 |
| ShiHeng-Qi | D: Messaging, filtering, WOW | US 02.12.01, 01.01.02, WOW-01 |
| Jiawen Sun (SturkaCircutz) | E: Admin moderation | US 03.04.01, 03.01.01, 03.05.01, 03.02.01, 03.07.01; sprint records, backlog labels, TA feedback page |
| Jus1inLi | F: Admin images and logs | US 03.06.01, 03.03.01, 03.08.01, 03.12.01, 03.11.01; integration lead |

Everyone, for their own part: KDoc and a header comment on every new file, unit tests for model and controller classes, at least one intent test per screen, and updated UML and mockups.

### Sprint 4: November 6 to November 12
- **Planned:** agree on the Part 4 split; ship the reservation model and repository first; settle the Firestore rules for reject, notifications, and admin removal.
- **Done (merged):** checkpoint follow-ups on November 6: #90 file headers, library credits, and waitlist UML/CRC; #91 draw winners on S16; #92 UML sync; #93 storyboard fixes; #94 repo cleanup. Then #95 active reservations with the `Reservation` model and `ReservationRepository` (US 01.06.01).

### Sprint 5: November 12 to November 19
- **Planned:** Parts B and E, and start Part C once reservations were merged.
- **Done (merged):** #96 past reservations (US 01.06.02); #97, #98, #99, #100 admin moderation: S19 Campsites and Profiles tabs, removing campsites, profiles, and owners, and its UML (US 03.04.01, 03.01.01, 03.05.01, 03.02.01, 03.07.01); #101 S09 reservation confirmation and CSV download; #102 reservation cancellation with confirmation and CSV (US 01.07.01, 01.07.02); #105 small fix.
- **Review:** Part 3 demo with the TA mentor on November 19.

### Sprint 6: November 19 to November 26
- **Planned:** finish the remaining stories: Part A booking flow (US 01.04.01, 01.04.02, 02.11.01, 01.05.01); Part B reservation notification and ratings (US 01.05.02, 01.13.01); Part D messaging, filters, and WOW (US 02.12.01, 01.01.02, WOW-01); Part F images, logs, and admin as owner/entrant (US 03.03.01, 03.06.01, 03.08.01, 03.12.01, 03.11.01).
- **Done (merged):** #104 owner reservations: booked-dates calendar, Active/Past/Cancelled tabs, accept and reject, and `firestore.rules` in the repo (US 02.06.01, 02.07.01, 02.07.02, 02.07.03, 02.08.01); updated the S19 admin mockup in Figma to match the app. #106 rate a campsite (US 01.13.01). #107 lottery draw and notification fix after the Part 3 demo. #108 S19 Images tab (US 03.06.01, 03.03.01). #109 owners can edit a lottery until registration closes (US 02.04.06 fix from the Part 3 demo). #110 S20 Admin logs (US 03.08.01, 03.12.01) and admin acting as entrant and owner (US 03.11.01).
- **Review:** Sprint review for the week of November 23 on the Part 3 TA feedback page.

### Sprint 7: November 26 to November 30 (final checkpoint)
- **Planned:** finish Parts A and D and the six new stories from the updated project description (US 01.08.02, 01.13.02, 01.14.01, 02.04.08, 03.09.01, 03.10.01); test everything and update the wiki. Owners:
  - bgodlonton: Part A booking flow (US 01.04.01, 01.04.02, 02.11.01, 01.05.01).
  - ShiHeng-Qi: Part D owner messaging, filters, and WOW (US 02.12.01, 01.01.02, WOW-01).
  - balkirat-chahal: profile image, reviews, and messaging the owner (US 01.08.02, 01.13.02, 01.14.01).
  - Jiawen Sun (SturkaCircutz): shared lotteries (US 02.04.08); backlog cleanup, overview UML, and the TA feedback page.
  - Jus1inLi: admins remove ratings and reviews (US 03.09.01, 03.10.01); as integration lead, run the full unit and intent test suites.
  - jvnguye1: owner reservations UML and the S17 mockup check.
  - Everyone: UML, mockups, and header comments for their own part; rehearse the final demo.
- **Done (merged):**
  - Part A booking flow: #120 booking offers backend, #122 booking flow screens S08 and S08b, #123 review fixes (US 01.04.01, 01.04.02, 02.11.01, 01.05.01).
  - Part B: #113 private chat and profile pictures (US 01.14.01, 01.08.02), #128 reviews (US 01.13.02).
  - Part D: #125 owner messaging (US 02.12.01), #126 filters by location, date, and guests (US 01.01.02), #127 Accessibility mode (WOW-01).
  - Part E: #124 and #138 Account disabled screen, shown as soon as an admin removes the open account; #131, #132, #133 shared lotteries (US 02.04.08).
  - Part F: #111 End registration now; #112 draw failures logged; #129 and #130 admins remove ratings and reviews (US 03.09.01, 03.10.01).
  - Fixes from final testing: #134 owner Messages loading; #135 ratings and reviews shown on campsite details; #136 and #137 wording and a dead placeholder; #139 conversation rules; #140 intent tests on short screens; #141 and #142 owner chats started from S17 so they appear in the admin log, Large controls made distinct from Large text, one remove button per admin profile card, and new intent tests for live admin removal and notification opt-out; #143 Open in Maps; #144 date filter hides nights already booked; #145 profile deletion releases waitlists and stays; #146 phone notifications for new Inbox items; #147 notices only for undrawn lotteries.
  - Docs: #148 UML and #149 CRC cards updated to the final code; Tests wiki page.
- **Result:** all 66 user stories and WOW-01 are implemented, and every story issue is closed. Unit, intent, and Firestore rules tests all pass on `main` (see the Tests page).

## Meeting notes
MEETING SEP 24:

First meeting with the group, met with the TA, overview of how the project will go. 



MEETING OCT 1: 

second meeting, we finished the project part 1 together , met with TA, who explain the project part 1 to us


MEETING OCT 8: 


Met with TA, who explained project part 2. No progress items to report this week.



MEETING OCT 15:

We were all done with the UI mockups, crc cards, and backlog stuff,
Ta asking us to say what we did, and gave us an overview of what to do for project part 3


MEETING OCT 22:


Ta asking us to say what we did, 
We discussed, and decided on the work spilt and tried to make it minimal dependent on each other. 




MEETING OCT 29:

Ta asking us to say what we did, 
fill the project part 2 feedback form on canvas, 
and then one person has to keep a formal record of all group meetings in a md file in github wiki



MEETING NOV 5: 

TA asked us to have a document in Wiki that shows what we have done regarding TA feedback.
TA asked each one of us individually about what we did.
TA reminded us there will be a demo a week after reading week.
TA reminded us to fill the peer review form before 5pm friday.
We discussed about our current progress, decided to Update CRC cards and user interface mockups.



MEETING NOV 12:

No meeting (reading week holiday).



MEETING NOV 19:

Part 3 demo with the TA.
TA feedback from the demo: an owner could not edit a lottery once registration opened, and the lottery draw never produced winners.
TA said the Part 4 demo will be short, and each of us will be asked conceptual questions, such as how the controllers work, how a part is designed, and our plans going forward.
Follow-up: lottery editing fixed in #109, the draw fixed in #107, and the intent tests listed on the Tests wiki page.



MEETING NOV 26:

TA asked about our progress and asked each of us individually what we did.
TA gave an overview of what the final project demo will look like.
