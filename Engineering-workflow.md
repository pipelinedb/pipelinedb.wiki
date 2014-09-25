### Overview

This document describes the PipelineDB engineering workflow, and the tools we use within it. At a high level,

* We use GitHub Issues for all ticketing
* We organize everything into two-week sprints so that each engineer has a clear, high-resolution understanding of their goals and deliverables
* The `master` branch is always stable and progresses towards each major release
* All new code is submitted via pull requests for review
* All branches our automatically tested by CircleCI

### Tools

* **Team communication** - [[Slack|https://pipelinedb.slack.com]]. In addition to team chat, most of our other development workflow tools integrate with Slack, so it's a good place to get a consolidated overview of what's going on right now.

* **Ticketing** - [[GitHub Issues|https://github.com/pipelinedb/pipelinedb/issues]]. We also use [[HuBoard|https://huboard.com/pipelinedb/pipelinedb]] for organizing and prioritizing our sprints. Information about new tickets, discussions about tickets, and pull requests is pushed from GitHub to Slack.

* **Continuous Integration** - [[CircleCI|https://circleci.com/gh/pipelinedb/pipelinedb]] automatically runs our test suite on every commit to every remote branch. Test results are pushed to Slack.

* **Code review** - [[GitHub pull requests|https://github.com/pipelinedb/pipelinedb/pulls]]. All code is reviewed here before being merged into `master`.

### Sprints

All of our work is organized into two-week sprints. This helps us stay focused as well as keep track of our progress. A [[GitHub milestone|https://github.com/pipelinedb/pipelinedb/milestones]] is created for each sprint. A GitHub milestone is just a group of GitHub tickets. In HuBoard, you can move the tickets that represent your sprint's work into the "sprint" column and prioritize them. Stuff you're actively working on during the sprint can be put into the "active" column.

### Branching

Ideally, every issue is implemented or fixed on its own branch. When you begin working on something new, create a new branch off of `master`. Give the branch a name that begins with the corresponding ticket's number, then a couple of words that make it human readable. e.g.: `777-fix-memory-leak`.

### Code review

Once you're done with a ticket, submit a pull request for it with a useful description about the changes you made. Whoever is reviewing your code likely doesn't have as much context as you, so including a description is often a helpful thing to do. Also point out anything specific you'd like the reviewers to look for. Once all of the pull request's issues (if any) have been addressed and the tests pass, it will be merged into `master`. **Don't** use the merge functionality of GitHub to merge pull requests because it doesn't preserve a linear commit history. Instead wait for someone to give you a "lgtm" (looks good to me) on the PR, squash the branch against `origin/master` and push upstream.