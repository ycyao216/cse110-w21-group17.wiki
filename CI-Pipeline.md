# This page gives an overview of our CI/CF pipeline
![diagram](https://raw.githubusercontent.com/ycyao216/cse110-w21-group17/main/specs/cipipeline/ci.drawio.svg?token=ANX42UBHW2QUGJUC7YZ5TXLAFODUS)

## Watch this video to see the CI pipeline in action
[![video_thumbnail](https://i.ytimg.com/vi/ooNYrDOJ0S8/maxresdefault.jpg)](https://youtu.be/ooNYrDOJ0S8)

## Step-by-step Walkthrough Document
**If you are opening an issue:**

Kenneth opened an issue and assigned Bo. Issues should:

- follow the [issue template](#bookmark=kix.1lkqlju1m8fn)
- Pick Bo as one of the Assignees
- Labeling
  - Assignment(Y/N)
  - Difficulty(L/M/S)
  - Feasibility(Should/could/must do) )
- Organizing (Pick Milestone+Put it to Project Todo)
- Notify the assignees (DMs, etc.)

**If you are assigned for an issue:**

Bo, should:

- Review the issue, update the Difficulty Label & Feasibility Label
  - If the updated Feasibility == Won’t do -> (review?) -> close the issue
  - If feasible,
    - Bo should:
      1. Comment on the issue with his [Agile Story](#bookmark=kix.k6fet2i4nlr9) & on Discord
      2. Move the issue to “In Progress” in the project tab
      3. Update in the scrum meeting (biweekly)
    - If there is no branch for the milestone the issue belongs to, create and publish a new branch with the name milestone-{MILESTONE-name}
    - Make a new branch with the name issue-{ISSUE-name} and publish it to remote (git push -u origin issue-{ISSUE-name})
    - Work on the code on that branch, commit & push on that branch
    - If there are multiple assignees, all assignees should work on the same branch
    - Unit tests should be submitted by the assignees using Jest. They should have their code coverage >80% for **THE EDITED FILE**
    - Run the manual pipeline, all should pass
    - Create a pull request with the [pull request template](#bookmark=kix.6xmd5ivg3yn3) for the branch to the milestone branch
    - In the Reviewer field, we should have at least: 4. 1 person from the QA team 5. If Difficulty == L: \* 1 leader

**If you are in the QA team:**

The QA team, when received a pull request they should:

- Run the manual pipeline
- Review documentation quality (!!)
- Write Integration Test Cases so the code coverage >80% for **THE ENTIRE PROJECT**
- If the issue is an assignment:
  - Make sure the checklist is all checked for the assignment

**If you are a robot:**

The automation cleanup script should:

- Lint the codebase, entirely
- Run all tests, check if all tests passed

**If you are one of the leaders:**

The Leaders should:

- Think about topics to discuss with the TA
- Contact the TAs and make sure that everything is ok
- Update TA’s responses in the comments section

**What happens after..?**

Everything done:

- The pull request is merged to the milestone branch, and the branch is removed
- The assignees should close the issue
- The assignees should present their work in the next scrum meeting (We will generate a list of issues that is solved automatically before the meeting)

## Detailed Walkthrough Video

[![video_thumbnail](https://i.ytimg.com/vi/KBYh9mTZa7Y/maxresdefault.jpg)](https://youtu.be/KBYh9mTZa7Y)

## Current Status
1. **Auto Pipeline** by Github Action
    1. **✓Working** Trigger when push
    2. **✓Working** Linting Javascript 
    3. **✓Working** Linting CSS
    4. **✓Working** Validating HTML
    5. **✓Working** Linting JSON files
    6. **✓Working** Run Jest Unit Tests & report coverage
    7. **✕Not Done** Code quality via tool  (Paid services)
2. **Manual Pipeline** by Bash Scripts
    1. **✓Working** Install Nodejs dependencies automatically
    9. **✓Working** Linting Javascript 
    10. **✓Working** Linting CSS
    11. **✓Working** Validating HTML
    12. **✓Working** Linting JSON files
    13. **✓Working** Formatting Javascript 
    14. **✓Working** Formatting CSS
    15. **✓Working** Formatting HTML
    16. **✓Working** Run Jest Unit Tests & report coverage
    17. **✓Working** Generate HTML coverage report
    18. **✓Working** Generate JSDoc
    19. **✓Working** .gitignore file to filter out unnecessary files in commits
    20. **✕Not Done** Formatting JSON files
3. **Inputs from Team Members**
    1. **✓Working** Issue Templates
    22. **✓Working** Issue Assignee Rules
    23. **✓Working** Agile Story Template
    24. **✓Working** Pull Request Templates
    25. **✓Working** Pull Request Reviewers Rules
4. **Automation by Github Project**
    1. **✓Working** Move Issue to TODO when created
    27. **✕Not Done** Move Issue to IN PROGRESS when the assignee starts to work on the issue (not sure how to implement this)
    28. **✓Working** Move Issue to REVIEW IN PROGRESS when pull request created
    29. **✓Working** Move Issue to REVIEWER APPROVED when all reviewers approved the pull request
    31. **✓Working** Move Issue to DONE when pull request merged to main-devel branch
    32. **✓Working** Linking an pull request to an issue using _closing keywords_ 
    33. **✓Working** Updates the Project/Sprint progress bar as the issues are resolved