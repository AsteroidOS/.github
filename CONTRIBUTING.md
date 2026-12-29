# Contributing to AsteroidOS

Thank you for helping out! AsteroidOS is built by volunteers, and code, documentation, watchfaces, translations, bug reports and testing on real watches are all useful contributions.

This page covers the basics for every AsteroidOS repository. The wiki has the full versions of our [Contributing Guidelines](https://wiki.asteroidos.org/index.php/Contributing_Guidelines), [Contributors Agreement](https://wiki.asteroidos.org/index.php/Contributors_Agreement) and [Code of Conduct](https://wiki.asteroidos.org/index.php/Code_of_Conduct).

## Before you start

- Look through the open issues and pull requests in case someone is already working on the same thing.
- For anything larger than a small fix, talk to us first in the [Matrix room](https://matrix.to/#/#Asteroid:matrix.org) or in an issue. A short conversation early on can save you a rewrite.
- Not sure where a bug belongs? Report it in the [main issue tracker](https://github.com/AsteroidOS/asteroid/issues) and we will help you find the right repository.
- Translations are done on [Weblate](https://hosted.weblate.org/projects/asteroidos), not by pull request.

## Making a change

1. **Fork** this repository on GitHub and clone your fork.
2. **Create a branch** for your change. Start from `master` (or `main`) unless you are fixing a stable release:

   ```bash
   git remote add upstream https://github.com/AsteroidOS/<repository>.git
   git fetch upstream
   git switch -c fix-short-description upstream/master
   ```

3. **Make your fix or enhancement.** Follow the style of the code around it, and leave unrelated cleanups out.
4. **Build it and try it**, on a watch if you can or in the [emulator](https://wiki.asteroidos.org/index.php/Emulator) if you can't. See [Building AsteroidOS](https://wiki.asteroidos.org/index.php/Building_AsteroidOS) and [Installing the SDK](https://wiki.asteroidos.org/index.php/Installing_the_SDK).
5. **Commit** with a short summary that names the part you changed, such as `NotificationView: fit the app row to its column`. Use the body to explain *why* the change is needed.
6. **Push** the branch to your fork and **open a pull request**.

## What makes a pull request easy to review

- It does one thing. Put unrelated changes in separate pull requests.
- The description says what was wrong or missing, why this is the right fix, and links any related issue.
- It says how you tested, including which watch or emulator you used. If there is something you couldn't test, say so. That is fine, and someone else may have the hardware.
- Visible changes come with a screenshot or photo. Round and square screens can behave differently, so tell us which you checked.
- Unfinished work is welcome as a draft.

## Using AI tools

You are welcome to use AI tools. What we ask is that **you understand what you submit**. It is your contribution, whatever helped you write it.

Before you open the pull request:

- **Read every line of it.** You should be able to explain what the change does, why it is correct, and why you chose this approach. "The model wrote it that way" doesn't help a reviewer.
- **Build and run it yourself.** Code that looks plausible but has never run takes longer to review than it took to generate.
- **Tell us about it.** In the pull request, name the tool, include or link the key prompts, and say how you checked the result.
- **Check where it came from.** Make sure the output doesn't copy code whose license doesn't fit this repository.
- **Use your own words** when you talk to us in pull requests, issues and Matrix. Imperfect English is completely fine.

If you aren't sure about part of your change, say so. "I don't fully understand why this is needed" is a good way to start a review conversation, and we are happy to help you work it out.

If you point a coding agent at this repository, have it read [AGENTS.md](AGENTS.md) first (if that file exists).

## Review

At least one maintainer other than the author reviews every change before it is merged. Everyone here is a volunteer, so reviews can take a while. If it has been quiet for some time, a friendly reminder is fine.

Expect questions and requests for changes; they are a normal part of getting code merged. If you disagree with a suggestion, explain your reasoning. Sometimes we will close a pull request because it doesn't fit the project, or because it isn't ready and nobody is able to take it further. That is a decision about the patch and not about you, and you are welcome to rework it or try something else.

## License

Contributions are accepted under the license of the component they change; see the license files in this repository. You keep the copyright to your work. By contributing, you confirm that you have the right to submit it and that you accept the [Contributors Agreement](https://wiki.asteroidos.org/index.php/Contributors_Agreement).
