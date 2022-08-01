### Things you need to know first:
Pull requests in rocket.chat are automatically merged as soon as they meet certain requirements:

- At least one approver (and from all codeowners)
- No comments pending resolution

![image](https://user-images.githubusercontent.com/5263975/182194305-45cf130d-46f0-4e40-ba68-3e02bba2db8b.png)

- All green ci tasks

![image](https://user-images.githubusercontent.com/5263975/182194264-ecc06a2d-b5da-488a-8483-80cccbe8cf65.png)

- Label marked as 'stat: QA skipped' or 'stat: QA tested'

![image](https://user-images.githubusercontent.com/5263975/182193873-bbfea43d-cc8a-4442-92dd-1e8d6ecf34f8.png)


## Rule number 1
### Start your work on draf.

At rocket.chat we have several automations that notify teams when there is a new review pending.

If you open a pull request "read to review" the team will be notified. The team will look at your PR with CI issues, description issues, or even missing changes, they will then ignore it because it looks like an incomplete work and your PR lost its momentum, and went to a potential forgotten queue.

So the suggestion on how to deal is
Create pull request in draft
do everything you need to do
Create tests for the proposed problem
Ask a colleague, check if it looks minimally good
Ask a colleague to test if the solution does what it needs
Adjust the PR title
Make sure the description is good
Put all related issues in the description
Ensure all CI tests and checks are passing

Then, only now, finally, you should move your pr from `Draft` to `Ready to review`


## Rule number 2: 
### MILESTONES!
**This is a rule that doesn't apply to community members**. As soon as you start working on a task you know when it should be released. Whether it is a correction, an improvement or a chore. So to ensure that your precious work will be released at the right time, put the milestone. This helps when making the release, enabling the releasers to monitor PRS that are still pending.