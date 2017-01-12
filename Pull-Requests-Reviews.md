All contributions need to be submitted via github pull requests, and they must adhere to the guidelines described below. It is at the discretion of the committer merging the code to determine whether any of the guidelines described below can be violated exceptionally.

# Pull Requests
All submissions to the master are done through pull requests. If you'd like to make a change:

1. [[Create an issue|https://github.com/emccode/pravega/issues/new]] describing the problem / feature.
1. Fork a branch.
1. Make your change.
1. Verify all tests are passing and checkstyle is happy.
1. Submit a pull request.

# Voting on a pull request
Committers are the folks with write access to the repository. Only committers are able to merge code into the master branch. 

All community members can vote, but only committers have binding votes to code changes. To accept a set of changes, we use a lazy approval process. For any given code change, it is sufficient to have a +1 binding vote. In the case there is a -1 binding vote, the process switches to lazy consensus: _minimum of three votes and all of them must be +1 votes._ Clearly, the previous -1 needs to be reverted.

After the first vote, we should give at least 24 hours for other committers to cast their votes before merging.

The possible votes are:

* +1, yes I want these changes in
* +0, I'm not entirely convinced, but looks ok
* -0, I'm not entirely convinced, and it could be problematic
* -1, These changes do not look good because...

Note that 0+ and 0- are advisory and they do not really count. This should be rarely used, but it is available when folks want to express an opinion without actually giving a counting vote.

# Merging a pull request
After review and voting, a pull request should be merged. 
* The person performing the merge should different from the person submitting the pull request.
* Changes should be squashed when merging to keep the history concise.

# Pull Request Labeling

**Status labels**

| **Status**              | **Description**                                                                                                                                                                                                       |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| status/1-design-review  | Maintainers are expected to comment on the design of the pull request. Review of documentation is expected only in the context of design validation, not for stylistic changes.  |
| status/2-code-review    | Maintainers are expected to review the code and ensure that it is of good quality and in accordance with the documentation in the PR.                                             |
| status/3-docs-review    | Maintainers are expected to review the documentation in its bigger context, ensuring consistency, completeness, validity, and breadth of coverage across all existing and new documentation.                          |

**PR Workflow**

![PR Workflow](https://github.com/emccode/pravega/blob/bayarsaikhan-guidelines/doc/img/Github%20PR%20Workflow.png)

Note: This guideline is inspired by
[Docker](https://github.com/docker/dockercraft/blob/master/CONTRIBUTING.md) and its extension projects such as swarm. 
