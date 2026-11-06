# CMPUT 301 Project Part 2 Team Carbon Feedback

## Product Backlog:

Evaluation:
- Product backlog managed by Github Issues.
- All user stories are addressed.
- Each issue is evaluated based on its risk level and story points.
- Half of the user stories are marked for completion by the halfway checkpoint.

Comments:

- Consider creating a project board to make organizing and managing your issues/tasks easier!

## Object Oriented Analysis and CRC Cards

Evaluation:
- Key classes are identified.
- User stories are not fully represented in the CRC cards which can be improved.
- Responsibilities and Collaborators are clearly identified
- Class relationships are comprehensively identified
- Responsibilities are clearly defined
- Fair amount of object oriented analysis and design

Comments:

- Some user stories are not well represented in your CRC cards. eg. User profile should let the user update personal information as well as let them toggle notifications on or off. Additionally, Lottery should let owner edit the listing. Campsite should let the owner view booked dates etc. These user stories among others are not represented well in the various classes and their responsibilities. Please make revisions so that they are well represented.

- The key classes are assigned a broad range of general responsibilities that can be handled by more specific entity/service classes. Consider defining some more servicer or controller classes. e.g. LotteryService (help you draw the lottery), QRService (help you generate or scan QRcodes), LotteryController (manages the lottery) etc. to help improve object oriented design. The AppNotification class shouldn't be responsible to send notifications from owners to entrants. Consider an additional NotificationService that manages that responsibility.

## User Interface Mockups and Storyboard Sequences

Evaluation:
- Most User stories are well represented in the UI Mockups
- UI Mockups are intuitive and aesthetic
- UI Mockup descriptions and labels are clear and detailed
- Plenty of dialog screens uploaded
- WOW factor feature represented and demonstrated
- Storyboard sequences are logical, well formatted/labeled, and detailed. They effectively demonstrate the logical flow of your app.
- Alternative flows are shown in the storyboard sequences
- Transitions are clearly labeled and logically sequenced

Comments:

- Consider adding some more UI screens for intermediate steps. e.g. Showing what the screen looks like after the owner clicks on the Lotteries tab before jumping straight to editing the lottery (S16).

- Consider adding some more UI screens in general, e.g. Showing what the screen looks like after the user clicks the apps policy and guidelines button

- US 03.11.01 requires that admins can behave like a campsite owner and/or an entrant. Your admin UI screens indicate that an admin can't behave like an entrant or campsite owner.

- US 02.09.01 As a campsite owner, I want to view a list of entrants who have joined the waitlist for my campsite lottery. This user story wasn't explicitly shown in the UI Mockups and storyboard sequences.

- Rating a campsite is shown in the UI mockups but not in the storyboard sequences.

- Owner viewing the past and cancelled reservations is shown in the storyboard sequence but not in the UI Mockups.


## Tool Use

- Good use of Github as a tool to manage the project (tracking issues etc.).
- Github Wiki is organized and formatted.
- All Project part 2 delivarables uploaded to Github Wiki.

## Overall Score

Good 4/5

A not quite excellent submission that meets the majority of all the requirements without problem.

## Additional Comments

- Well done on the UI Mockups and Storyboard Sequences guys. Just some minor polishing is needed. Regarding the CRC cards, some revisions are needed to make them more object oriented. Try to make sure each class achieves a focused purpose and each responsibility is specific. Here is an example of excellent CRC cards: https://github.com/CMPUT301F22T02/well-fed/wiki/Part-2:-CRC-Cards

- Additionally, your WOW factor feature isn't implemented in the CRC cards.