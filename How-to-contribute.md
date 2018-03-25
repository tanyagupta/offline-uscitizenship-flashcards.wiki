# Welcome!
Thanks for your interest in contributing to this repo. Please feel free to propose code revisions and enhancements

## Types of Contributions
Contributions can be code, documentation and any minor revisions that are needed

### Coders can:

* Open an issue

* Take a look at the [open issues][issues] and find one you can tackle.

* Locate and fix bugs.

* Implement innovative and awesome new features.

* Help to improve tooling and testing.

### Newcomers can:

* Suggest new issue labels

* Go through the [open issues][issues] and suggest closing old ones.

* Help to fix or improve the project's documentation.

* Contribute to the project's [Wiki][wiki].

### Designers can:

* Design wire frames, mock-ups, graphical assets, and logos.

## How to Contribute

If you'd like to contribute, a good place to start is by searching through the [issues][issues] and [pull requests][pull-requests] to see if someone else had a similar idea or question.

If you don't see your idea listed, and you think it fits into the goals of the project, you should:

* **Minor Contribution _(e.g., typo fix)_:** Open a pull request
* **Major Contribution _(e.g., new feature)_:** Start by opening an issue first. That way, other people can weigh in on the discussion and planning before you do any work.

To start making a contribution:

1. `fork` the project repository by clicking the **fork** button on GitHub.![fork](https://help.github.com/assets/images/help/repository/fork_button.jpg) 

1. `clone` your forked repository (_noob tip: the actual command you type in is everything after the $_):

   ```shell
   $ git clone https://github.com/<YOUR-USERNAME>/googleMaps-offline-navigator
   ```

1. Add a new remote that points to the original project so you can sync project changes with your local copy:

   ```shell
   $ git remote add upstream https://github.com/TheDevPath/googleMaps-offline-navigator
   ```

1. Pull upstream changes into your local repositories `development` branch:

   ```shell
   $ git checkout development
   $ git pull upstream development && git push origin development
   ```

1. Create a new branch from the `development` branch:
![branch](https://help.github.com/assets/images/help/branch/branch-selection-dropdown.png)

   **IMPORTANT:** Make sure you are on the `development` branch first.

   ```shell
   $ git checkout -b <YOUR-NEW-BRANCH>
   ```

1. Make your contribution to the project code.

1. Write or adapt tests as needed.

1. Add or change documentation as needed.

1. After commiting changes, push your branch to your fork on Github, the remote `origin`:



   ```shell
   $ git push -u origin <YOUR-NEW-BRANCH>
   ```

1. From your forked GitHub repository, open a pull request in the branch containing your contributions. Target the project's `development` branch for the pull request.


Happy contributing!

