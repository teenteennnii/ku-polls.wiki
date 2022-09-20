## Goal
user can vote only one vote on each polls, but that vote may be changed after it has been cast. user must always login before vote.

## Feature
1. only an authenticated(login) user can submit a vote
2. during the voting session, a user can modify his vote on a question, and his new vote takes the place of the previous one.
3. user can change his vote only in voting sesstion(before question expired).

## Acceptance Criteria
1. user can vote one vote per user
2. user can modify a vote before its expired

## Retrospective Summary
I learned more software process with django and html. I divided the tasks into smaller tasks and added them to the project board, that made it easier for me to plan them. You have to be very careful when working in model.py. When adding code, you must migrate every time so your program doesn't crash.