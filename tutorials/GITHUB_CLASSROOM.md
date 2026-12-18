# GitHub Classroom – Getting Started

This course uses **GitHub Classroom** for all programming assignments.

Each assignment will create a **private GitHub repository** for you that only you and the instructor can see. You will write, commit, and push your code to that repository.

⚠️ **Most setup issues happen because students skip Step 1. Do not skip it.**

---
## Step 1: Check Your Email and Accept the Organization Invite

Before you can accept assignments, you must be a member of the course’s GitHub organization.

1. Check your Wright State email
2. Look for an email with a subject similar to:  
    > *Invitation to join an organization on GitHub*
3. Open the email and click Accept Invitation.

If you do **not** accept this invitation:

* GitHub Classroom links may fail
* You may see “permission denied” errors
* Repositories may not be created correctly

✅ **You only need to do this once for the entire semester.**

---

## Step 2: Make Sure You Have a GitHub Account

You must have a GitHub account to use GitHub Classroom.

If you already have one, log in at:
[https://github.com](https://github.com)

If not, create one at:
[https://github.com/signup](https://github.com/signup)

You may use any email as the **primary** email for the account, however if it is not the priamry email, you still **must add** your WSU email to the account. In addition, you **must verify** your WSU email through GitHub.

---

## Step 3: Accept an Assignment

Each assignment will have a unique GitHub Classroom link posted in Pilot.

1. Click the assignment link.
2. You will be taken to a GitHub Classroom page.
3. Click **Accept Assignment**.
4. Wait a few seconds while GitHub creates your repository.

When this finishes, you will see a page with a link to **your private repository**.

That repository is now yours for that assignment.

---

## Step 4: Clone the Repository to Your Computer

You can clone your repository using **CLion** or the command line.

### Option A: Clone Using CLion (Recommended)

1. Open CLion
2. Choose `Get from VCS`
3. Paste the repository URL
4. Choose a local directory
5. Click `Clone`

CLion will open the project and configure CMake automatically.

---

### Option B: Clone Using the Command Line
```bash
git clone <repository-url>
```

Then open the folder in CLion.

---

## Step 5: Work, Commit, Push

Your normal workflow will look like this:

1. Edit code
2. Build and run locally
3. Fix errors
4. Commit changes
5. Push to GitHub

### Commit Example

```bash
git add .
git commit -m "Completed push_back implementation"
git push
```

Or use CLion’s Git UI if you prefer. I'm not a command line snob, I use the UI all the time, and you have permission to as well.

---

### How Submissions Work

- **There is no separate “submit” button**
- Your submission is whatever is in your GitHub repository
- The most recent commit before the deadline is what gets graded

If you forget to push, your work is **not submitted**.

---

### Common Problems (Read This First)

❌ **“Permission denied” when cloning or pushing**

- You likely did not accept the organization invite
- Check your email again

❌ **Assignment link says you don’t have access**

- You may not be logged into the correct GitHub account
- Log out and back in

❌ **I accepted the assignment but don’t see a repo**

- Wait 30–60 seconds and refresh
- GitHub Classroom is sometimes slow

---

## Need Help?

If something doesn’t work:

- Ask during class
- Post on Discord
- Come to office hours

**Do not wait until the deadline.**