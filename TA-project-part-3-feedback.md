# CMPUT 301 Project Part 3 Team Legion Feedback

## Product Backlog

Evaluation:
- Half of the required user stories were completed by the halfway checkpoint.
- Tasks and requirements were managed well with the product backlog and the project board.
- 6 user stories planned for the halfway checkpoint were not closed. Instead, 6 stories planned for the final checkpoint were closed.

Comments:

- Keep the backlog consistent with the actual progress. Update the status and milestone of each user story when it is completed.

## Code Base of Prototype

Evaluation:
- Source code follows a consistent coding convention.
- The prototype supports half of the required user stories.
- Source code is maintained in the source repository.

Comments:

- No changes requested.

## Code Documentation

Evaluation:
- KDoc documentation is provided for every model class and its public methods.
- Documentation style is inconsistent. Some files use KDoc, while others use only normal comments.

Comments:

- Standardize the comment format across all source files.

## Test Cases

Evaluation:
- Runnable unit tests are provided for the model and control classes.
- Test data is provided and uploaded to the source repository.
- No intent tests are provided for the UI screens.

Comments:

- Add intent tests for the user stories that have been completed.

## Object-Oriented Design (UML)

Evaluation:
- UML class diagrams show a clear understanding of object-oriented design.
- Controllers (e.g. LotteryService), models (e.g. Lottery), and views (the screens) are clearly separated.
- Key attributes and methods are included.
- Brief notes clarify the class relationships.

Comments:

- Keep the UML section of the wiki up to date as the design changes.

## User Interface Mockups and Storyboard Sequences

Evaluation:
- The UI mockups page on the wiki is broken: images do not display and some links do not work.
- TA feedback from Part 2 on the UI mockups and storyboards was not addressed, or only partially addressed.

Comments:

- Fix the images and links on the UI mockups page. Update the UI mockups and storyboards to match the current app and the Part 2 feedback.

## Sprint Planning and Reviews

Evaluation:
- Sprint planning and reviews are uploaded to the GitHub Wiki.
- Weekly TA notes are summarized clearly.
- Responsibility for user stories is clearly distributed among team members.
- Completed pull requests and planned action items for the next week are listed.

Comments:

- Be more specific about each individual's contributions. For example, list who worked on which user stories, which pull requests they link to, and what each person is working on next.

## Demonstration

Evaluation:
- A working prototype was demonstrated with no major issues.
- User stories were shown in a logical and realistic order.
- Most team members were present.
- The team showed a good understanding of the prototype.

Comments:

- Good job!

## Tool Use

Evaluation:
- All team members used the GitHub Wiki regularly and consistently to upload deliverables, track issues, and manage tasks.
- Git was used effectively, following good industry practices (branches, pull requests, etc.).

## Overall Score

Good 8/10

## Additional Comments

- Overall, well done! Start on Project Part 4, since presentations are in less than two weeks. Look at the new user stories posted in the project description. Remember to update the UI and UML sections of the wiki, and standardize the comment format in all files.

---

# Sprint Review: Week of November 23, 2026

Period: November 23 to 27 (end of Sprint 6). Status is taken from pull requests merged into `main` and from the GitHub issues as of November 27. Part ownership follows the Part 4 work split.

## User Story Progress

**54 of the 60 original user stories are implemented in `main`.** 51 of their issues are closed. Three more are implemented but their issues are still open (#15, #26, #60, listed below). Six stories and WOW-01 remain.

Two newly added stories from the updated project description are already implemented in #113: US 01.08.02 (profile image) and US 01.13.02 (two-way entrant–owner chat). They do not have GitHub issues yet.

### Work this week, by member

| Member | Part | Work this week (Nov 23–27) | Linked PRs | Status |
|---|---|---|---|---|
| Jus1inLi | F: Admin images and logs; integration lead | S19 Images tab: browse and remove images (US 03.06.01, 03.03.01). S20 Admin logs: notifications and owner messages, and an admin acting as entrant and owner (US 03.08.01, 03.12.01, 03.11.01). Owners can edit a lottery until registration closes (US 02.04.06 fix). "End registration now" on S16. Lottery draw failures are logged and permanent failures are no longer retried. Refactored the Firestore rules. Reviewed and approved #107. | #108, #109, #110, #111, #112 | Part F done |
| balkirat-chahal | B: Entrant reservations | S10c Rate your stay (US 01.13.01). New stories: Messages and Chat screens for private entrant–owner chat (US 01.13.02), and add, change, or remove a profile image on S11 (US 01.08.02). Fixed photo cleanup on profile deletion after review. | #106, #113 | Part B done |
| bgodlonton | A: Booking flow | Fixed automatic lottery triggering and notifications after the November 19 demo test, with local triggering and matching Firestore rules. | #107 | Part A stories not started in `main` |
| jvnguye1 | C: Owner reservations | No pull requests this week. Part C merged on November 21 in #104 (US 02.06.01, 02.07.01, 02.07.02, 02.07.03, 02.08.01). | (#104) | Part C done |
| Jiawen Sun (SturkaCircutz) | E: Admin moderation; sprint records | Reviewed #113 (photo cleanup on profile deletion, chat send retry, Firestore rule checks). Merged #106 and #113. Updated the S19 mockup and the Part 4 sprint plan on the wiki (November 21). Wrote this sprint review. | (review of #113) | Part E done (November 13) |
| ShiHeng-Qi | D: Messaging, filtering, WOW | No pull requests. | (none) | Part D stories not started in `main` |

### Implemented, but the issue is still open

| Issue | User story | Implemented in | Action |
|---|---|---|---|
| #15 | US 01.05.02: receive the reservation by notification or downloadable CSV | #101 (S09 confirmation and CSV) | Verify and close |
| #26 | US 01.13.01: rate a campsite | #106 | Close |
| #60 | US 03.12.01: logs of owner-to-entrant messages | #110, with messages written by the chat in #113 | Close |

### Remaining user stories

| User story | Issue | Assigned to | Current state | Target |
|---|---|---|---|---|
| US 01.04.01: see available dates after winning | #11 | bgodlonton | Not started. S08 is still a placeholder. | Final checkpoint |
| US 01.04.02: choose the campsite and dates in a multiple-campsite lottery | #12 | bgodlonton | Not started (S08). | Final checkpoint |
| US 02.11.01: confirm the campsite rules before reserving | #49 | bgodlonton | Not started (S08b). The reservation create rule already requires `rulesAccepted == true`. | Final checkpoint |
| US 01.05.01: receive confirmation of the reservation | #14 | bgodlonton | Not started. The worker only sends `reservation_cancelled` notifications today. | Final checkpoint |
| US 02.12.01: owner messages a user who is reserving | #50 | ShiHeng-Qi | Partly covered by #113: an owner can reply to a thread but cannot start one. The `conversations` rule only lets the entrant create a thread, so owner-started chats need a rule change. | Final checkpoint |
| US 01.01.02: filter by location, date, and number of guests | #2 | ShiHeng-Qi | Not started (S02b). | Final checkpoint |
| WOW-01: change the app colours, font size, and button size | #61 | ShiHeng-Qi | Light and dark theme exist (#65). Font size and button size are not started. Needs mentor TA approval. | Final checkpoint |

## UML Implementation

The diagrams were compared against `main`. The wiki UML page has nine diagrams and was last updated on November 13. The gap is the Part 4 classes, which are missing from the diagrams:

- `doc/uml/admin_images_logs.png` (#110) is in the repo but not on the wiki.
- `doc/uml/owner_reservations.dot` has no rendered PNG and is not on the wiki.
- No diagram covers entrant reservations, cancellation, CSV, or ratings (`Reservation`, `ReservationRepository`, `ReservationCsv`, `RatingRepository`).
- No diagram covers chat or profile images (`Conversation`, `ChatMessage`, `MessageRepository`, `MessagesController`, `ChatController`, `ProfilePhotoController`).
- `doc/uml/overview.dot` was last updated on November 6 and has none of the Part 4 classes.

Comments:

- Each part owner adds or updates their slice's diagram in `doc/uml` and on the wiki. The overview is then updated to the final code, with notes on the design patterns used (MVC, the repository interfaces, observer flows).

## Addressing Part 3 Feedback

| Feedback item | Status | Evidence (November 27) |
|---|---|---|
| Close the correct user stories and keep the backlog consistent | In progress | 51 of 60 issues are closed. #15, #26, and #60 are implemented but still open. US 01.08.02 and 01.13.02 have no issues. Issues use `checkpoint:` labels but no milestones are set, and many closed Part 3 issues have no assignee. |
| Standardize the comment format (KDoc) across all files | In progress | 125 of 131 source files have the standard header comment. Missing: `BookingOffer.kt`, `OfferRepository.kt`, `FirebaseOfferRepository.kt`, `LotteryMessagingService.kt`, `CampsiteQr.kt`, `Photo.kt`, plus 6 test files. KDoc on public methods was not rechecked. |
| Add intent tests for completed user stories | Mostly done | 22 instrumented test files, including `AdminImagesNavigationTest`, `AdminLogsNavigationTest`, `MessagesNavigationTest`, `OwnerReservationsNavigationTest`, `RatingNavigationTest`, and `ReservationNavigationTest`. The full suite still has to be run before the deadline. |
| Fix the broken images and links on the UI mockups wiki page | Done for images | All wiki-hosted images on the mockups and UML pages exist, and the eight storyboard attachments load. |
| Update the UI mockups and storyboards | In progress | S19 was updated on November 21. The page still calls the Images tab, the S20 logs, and the S18 Message tab "later" or "still planned", although #108, #110, and #113 have shipped. There are no mockups yet for Messages, Chat, or the profile image. |
| Update the UML section of the wiki | In progress | See UML Implementation above. |
| List individual contributions and linked PRs in sprint reviews | Done | This review lists each member's work, PRs, and next tasks. A Contributions: Part 4 page is still needed. |

## Action Items for Next Week

Owners are proposed from the Part 4 split; confirm them at the next meeting.

| Owner | Action items |
|---|---|
| bgodlonton | Part A booking flow: S08, S08b, and the confirmation notification (US 01.04.01, 01.04.02, 02.11.01, 01.05.01). This is the top priority: until S08 exists, the demo cannot show a winner booking a campsite. Also: the demo script, and header comments on the booking offer files. |
| ShiHeng-Qi | US 01.01.02 filters (S02b). WOW-01, after mentor TA approval. US 02.12.01 owner-started chat from S17, building on `MessageRepository` from #113 (needs a `conversations` rule change). |
| balkirat-chahal | Close #15 and #26. Create and close issues for US 01.08.02 and 01.13.02. Add UML for entrant reservations, ratings, chat, and profile images. Add mockups for Messages, Chat, and the S11 profile image. Header comment on `Photo.kt`. |
| jvnguye1 | Render `owner_reservations.png` and add it to the wiki UML page. Check the S17 mockup against the app. Header comment on `CampsiteQr.kt`. |
| Jus1inLi | Close #60. Add the admin images and logs diagram to the wiki. Update the S19 and S20 mockup text. As integration lead: run the full unit and intent test suites before the deadline. |
| Jiawen Sun (SturkaCircutz) | Backlog cleanup: milestones on every issue, and assignees on closed issues. Update the overview UML. Keep the TA feedback page current. Start the Contributions: Part 4 page. |
| Everyone | If Part A or Part D is blocked, raise it at the next meeting so the stories can be rebalanced before the demo. Prepare and rehearse the final demo (under 5 minutes, live app, with a backup video), and test the projector the week before. |

---

# Final Status: November 30, 2026

Status is taken from `main` and the GitHub issues on November 30, before the final demo.

## Addressing Part 3 Feedback

| Feedback item | Status | Evidence (November 30) |
|---|---|---|
| Close the correct user stories and keep the backlog consistent | Done | All 66 user stories and WOW-01 are implemented and their issues are closed: the original 60 plus the six new stories (#114 to #119). No issues or pull requests are open. |
| Standardize the comment format (KDoc) across all files | Done | Every source file has the standard header comment (Purpose, Role, Outstanding issues), and public classes and methods use KDoc. |
| Add intent tests for completed user stories | Done | 94 intent tests in 28 classes cover every screen. The full suite passed on November 29 (92 of 92; two Open in Maps tests were added on November 30). The Tests page maps each test class to its screens and user stories. |
| Fix the broken images and links on the UI mockups wiki page | Done | All images and storyboard attachments load. |
| Update the UI mockups and storyboards | Done | The mockups page now describes the S19 Images and Ratings tabs, S20 logs, messaging from S17, shared lotteries, and S11b Accessibility settings, and the requirements coverage tables list the six new stories. |
| Update the UML section of the wiki | Done | The UML diagrams (#148) and CRC cards (#149) were updated to the final code on November 30. |
| List individual contributions and linked PRs in sprint reviews | Done | Sprint 7 on the Weekly Sprint Meetings page and the Contributions: Part 4 page list each member's stories and pull requests. |

## Part 3 Demo Issues

| Issue raised at the November 19 demo | Fix |
|---|---|
| An owner could not edit a lottery after it was created | #109: owners can edit a lottery until registration closes; the start date and campsites lock once entrants have joined. #111 adds "End registration now" on S16. |
| The lottery draw never produced winners | #107: the owner's open app draws the winners after registration closes. #112 logs draw failures and stops retrying permanent ones. |
| No intent tests | Intent tests existed before the Part 3 deadline; they are now listed by screen and user story on the Tests page. |
