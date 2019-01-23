## Contributing Code Changes

### Essential Git Theory

**Git** is our source control software. Git DOES NOT use the model of a "central repository" that synchronizes "the latest files" between a server and multiple client (e.g. SVN). Instead, Git is used to manage "sets of changes to files" that can be shared between repos of equal authority.

Git is essentially just a collection of utilities that manages sets of changes called "commit objects" or more colloquially **commits**.

There are three important ideas around Git commits that may make it easier to understand how Git does its magic.

- A commit contains the instructions needed to change a file. Git can "replay" these instructions to change files on-the-fly.
- Every commit contains a reference to the commit that immediately preceded it, and every commit is uniquely identified. Therefore, Git can reconstruct the entirety of a project's history by following the "chain of commits" given a starting commit.
- Because each commit contains a list of changes and is linked to a parent, it is possible to "replay" chains of changes in-order. Chains of commits are called **branches**, and are designated by the unique identifier (called a **hash**) of a commit object.

We use the Git utilities to:

- Create a "working set of files" that you can edit
- Track your changes and pack them into a new commit
- Add the new commit to your repo
- Create and switch between different "branches" of code
- Share and receive commits from other repos on the network

### Operation

For NetCreate, we use **GitHub** to host the public repository. The formal steps are:

- Clone our GitHub repo to your own computer
- Checkout the `dev` branch
- Create your own private branch named `dev-` followed by your initials, a `/`, then the `feature` you are working on.
- Make focused commits to your private dev branch. Each commit should be explanable with a short sentence.
- If you want to share your feature, use Git to push your private branch to GitHub.
- If you want your feature to be added to the GitHub `dev` branch, **merge** the current `dev` branch into your private dev branch, test, and repush it back to GitHub. Then use the **pull request** function on the GitHub site to generate the Pull Request. See past pull requests for an idea about how to write them.
