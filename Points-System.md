**Note:** This is WIP draft version.

A user with more points implies a good reputation for the user. This reputation can allow the user to get faster approvals of PRs in a team so that their PR moves to release quicker. A good reputation means that a user,

* Writes good code (see below for criteria that define good code in a context of a PR)
* Is a good reviewer (see below for criteria)

### What makes a good code for a PR (the list is not exhaustive)

##### 1. Size of the PR

Various studies show that human brain can process no more than 400 LOC (Lines of Code) per hour effectively ([article](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/)). So based on the LOC changes in a PR, points can be assigned as

i. LOC (additions) <= 400 : 20 points   
ii. 400 < LOC < 600 : 10 points   
iii. LOC > 600 : -5 points   

##### 2. Review comments

For each review comment that ends up being addressed by the user i.e., the developer changes the line (or function/class) that got the review comment; **-5** points get deducted

##### 3. Number of approvals

For each approval, the user gets **5 points**. 

Note: A user can add a lot of reviewers to get more points. But more reviewers also means more people looking at the code and chances of getting more review comments (for which points gets deducted). So I think giving points for approval is a fair deal.

So, max points that can be earned on a PR is,

20 (for LOC) + 5 * (number of approvals)

### What makes a good reviewer?

One of the key goals for Parma gamification is to address an issue that usually happens in a big development team is that it's very hard to get developers to review other's PRs. Based on our experience most of the time developers are too busy finishing their own PRs and making it to the release train. For this reason, we are putting more weight on giving reviews. A user can earn up to **30 points** for each review comment on a PR that ends up getting addressed by the PR author.

Additionally, if you are a reviewer and approve a PR, you get **5 points**.

So, max points that can be earned by reviewing a PR is,

30 * (number of review comments that gets addressed) + 5 for approving the PR

Note: A possible way to game the system is by asking a peer developer to add you as a reviewer and you simply approving it without checking the code, which results in you getting 5 points. We can record such activity and add checks to avoid it in the future by analyzing the data.