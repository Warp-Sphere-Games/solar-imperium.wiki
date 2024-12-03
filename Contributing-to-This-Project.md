# How to Contribute

Welcome! We appreciate your interest in contributing to this project. Please follow the steps below to ensure a smooth contribution process.

## 1. Assign Yourself an Issue

Before making any changes, please assign yourself to an open issue. To do this:

1. Go to the **Issues** tab of the repository.
2. Find an open issue you want to work on.
3. In the right sidebar, under **Assignees**, click **Assign yourself**.
4. If there are no open issues that match what you'd like to contribute, feel free to create a new issue describing the change you'd like to work on.

## 2. Create a New Branch

Now that you have assigned yourself an issue, create a new branch off the **staging** branch to work on your changes.

1. **Clone** the repository to your local machine:
2. Navigate into your local repository:
3. **Fetch the latest changes** from the upstream repository (the original repository):
4. **Switch to the `staging` branch for that issue**:
5. **Pull the latest changes** into your local `staging` branch:
6. **Create a new branch** for your changes:

This creates a new branch off of `staging` for you to work on the issue.

## 3. Make Your Changes

Now that you have your branch set up, you can make your changes:

1. Edit the files necessary to address the issue.
2. **Test your changes** to make sure they work as expected.
3. If applicable, write or update tests for your changes.

## 4. Commit Your Changes

Once you're satisfied with your changes, commit them to your branch:

1. **Stage your changes**:
2. **Commit your changes** with a descriptive message:

## 5. Push Your Changes

Now that you've committed your changes, it’s time to push them to GitHub:

1. **Push your branch** to the remote repository:

## 6. Create a Pull Request

1. Go to the **Pull Requests** tab on the GitHub repository page.
2. Click **New Pull Request**.
3. Set the **base branch** to `staging` and the **compare branch** to your feature branch (the one you just pushed).
4. Add a description of your changes and link the pull request to the relevant issue by referencing it, e.g., `Fixes #42`.
5. Click **Create Pull Request**.

## 7. Review and Feedback

Once your pull request (PR) is created:

1. The owner or another contributor will review your code.
2. They may ask for changes, which you should implement in the same branch.
3. Once the PR is approved, the owner or admins will merge it into the `staging` branch.

## 8. Sync Your Branch (Optional)

If the repository has been updated while you were working, you may need to sync your branch with the latest changes:

1. **Switch to the `staging` branch**:
2. **Fetch the latest changes** from the upstream repository:
3. **Merge the changes** into your local `staging` branch:
4. If there are merge conflicts, resolve them and push the changes back:

## 9. Celebrate!

Once your PR has been merged into `staging` (or another appropriate branch), you’ve successfully contributed to the project. Congratulations!
