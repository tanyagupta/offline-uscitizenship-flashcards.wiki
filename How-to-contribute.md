## Welcome!
Thanks for your interest in contributing to this repo. Please feel free to propose code revisions and enhancements

## Types of Contributions
Contributions can be code, documentation and any minor revisions that are needed

### Coders can:

* Open an issue

* Look at any issue that looks interesting

* If you find bugs, fix them

* Any new functionality on this app would be great

### Newcomers can:

* Suggest new issue labels

* Help to fix or improve the project's documentation.

* Contribute to the project's wiki

### Anyone with a sense for design can:

* Help with graphics, css and logos

## How to Contribute

If you'd like to contribute, please look at the issues, or open an issue. If it is a major change, definitely open an issue so we can discuss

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

1. Add or change documentation as needed.

1. After commiting changes, push your branch to your fork on Github, the remote `origin`:



   ```shell
   $ git push -u origin <YOUR-NEW-BRANCH>
   ```

1. From your forked GitHub repository, open a pull request in the branch containing your contributions. Target the project's `development` branch for the pull request.


Happy contributing!

