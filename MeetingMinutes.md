# 2025-11-03 (In Person Meeting)

## Attendance: Nick, Tyler, Ethan, John

### Summary
- Each person will write user stories for two requirements
- Our main page has events and people
- Meet with TA friday? (feature discussion)

### Questions
- What should we use in place of pivotal tracker
  - Tyler suggests Jetbrains YouTrack

### Action Items
- Tyler: a,b
- Ethan: c,d
- Nick: e,f
- John: g,h

# 2025-11-05 (In person meeting)

## Attendance: Tyler, Ethan, John, James

### Summary
- Reassigning user stories
- finish user stories by friday and meet with TA

### Action items:
- Ethan: c
- James: d

# 2025-11-07

## Attendance: Everyone

### Summary
- All user stories done
- No road blocks

### Action Items:
- Nick: Add lofi drawings into project summary wiki page
- Everyone: Add short paragraph about features assigned user stories cover

# 2025-11-10

## Attendance: Everyone

### Summary:
- Must start coding in ruby and deploy
- implement some features

### Action Items:
- John: 
  - Deploy to heroku
  - Gifts model/views/tests
- Ethan:
  - Recipients
- Tyler:
  - User Login/Signin
- Nick:
  - Gift idea generation
- James:
  - Events Model/views/tests


### Questions:
- Do we need to do third party auth?

# 2025-11-12

## Attendance: Everyone

### Summary:
- improve wiki
- we need to setup rspec

### Action Items:
- Everyone make branch for all their features
- Add stuff to project summary
- John: Setup db and cucumber, get pr, host on heroku
- need rspec and cucumber

# 2025-11-14

## Attendance: Everyone

### Summary:
- Lots of pull requests getting added. Be sure to pull early to ensure main works with your branch and run migrations
- Need PR's in quick so we can deploy
- RAILS_ENV=test rails db:seed
- Progress update?
- what features to do next sprint?
- Need to release tag for project
- Sprint retrospective
- Update issue status in github project

- Gift belongs to recipients, users, and events
- User 

### Action Items:
- finish rest of PRs
- create simplecov report
- tag heroku release
- add link to GRADING.json
- add diagrams and lofi diagrams to Sprint1Summary
- Update status on project

# 2025-11-17

## Attendance: Everyone

### Summary:
- Try to get PR's done before break
- sprint planning
- need to make more commits
- Merge remaining sprint 1 PR's
- add .idea to .gitignore
- Delete old branches
- We are very busy this week

### Action Items:
- Tyler: Create recipient for self/customize profile
- Ethan: Filtering through recipients
- James: Assign recipients to events, create separate view
- John: Assign gifts to recipients, edit/delete gifts
- Nick: Add gifts to events, finish old pr

# 2025-11-19

## Attendance: Everyone

### Summary
- Completed 10 issues last sprint. We have 16 issues currently open. Goal 12 to increase velocity.
- Attach sprint2 milestone and assign issue to self to current issues being worked on.
- dont edit old create table. Start creating change tables
- Start creating reviews for PRs

### Action Items:
- Everyone: assign issues to self and select milestone to sprint2

# 2025-12-01

## Attendance: Everyone

### Summary
- How to integrate recipients with actual users?
- No tests this week so more time to work on features
- Lots of stories half done
  - Comments threads work for gifts but not events
- Everyone completed ~ 1.5 stories -> did not reach target velocty
- Sprint3 goal is to hit 12 issues done
- Add stories for sprint3
  - friends
  - chat
  - make gifts only from an event
- Storyboard next meeting

### Action Items:
- Make github action to run tests
- Add confirm prompt when deleting
- Tyler: Flush out friend feature
- James: Add recipients to an event
- Pair programming Tuesday 4:00pm in person meet at same meeting spot.
 
# Special Meeting: 2025-12-02 (2 hours)

## Attendance: Everyone

### Summary
- Storyboard drawn to show entire project workflow
- Discussed how to link events/recipients/gifts

### Action Items
- modify gift table to become "gift ideas": notes, idea status (idea, bought, liked)
- modify recipients table to reference the user it represents, if exists
- gifts will now be created from a recipient page -> change how gift controller works
- create new or reuse recipients for each event -> link them to users if needed

# 2025-12-03

## Attendance: Everyone

### Summary
- Tyler: Added github action to run tests
- Nick: Really close on finishing suggests
- James: Can now add users to events
- John: Adjusting gift models
- Ethan: Working on fixing views based on last meeting

### Action Items
- Ethan: Work on reminders
- Else: Continue working on current items

# 2025-12-05

## Attendance: Everyone

### Summary
- Suggestions almost done

### Action Items:
- Fix tests for changing views
- Change views to fit latest storyboard

# 2025-12-08

## Attendance: Everyone

### Summary
- Collab session thursday and tuesday @ 4pm
- get merge requests in by thursday so merge friday

### Action Items:
- Tyler: reminders (on website) also fix date inputs
- merge ethans branch (Tyler help)
- Nick: Add api to find cheapest item
- merge james branch (adding friends to event) merge before james

# Special Meeting: 2025-12-09 (3 hours)

## Attendance: Everyone

### Summary
- Worked on merging all current branches.
- Updating/fixing tests to work with final views.
- Work through any changes causing bugs

### Action Items
- modify gift and gift suggestions to hold optimal pricing
- modify views to work with all tests
- Complete all tests

# 2025-12-10

## Attendance: Everyone

### Summary
- Project really close to finishing
- Just need to integrate everything

### Action Items:
- Nick: Gift ideas
- James: Event comments
- Tyler: Integrate everything and reminders
- John: gifts
- Ethan: Fix tests
- Everyone: Create slides


# Special Meeting 2025-12-11 (3 hours)

## Attendance: Everyone

### Summary
- Pair Programming
- Testing
- Fix testing

### Action Items:
- Everyone: Fix tests made by merging, finishing touches
- Work on slides
- Work on remaining issues
 


