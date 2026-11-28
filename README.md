# First Contributions · Git practice fork

Make a small edit and follow it all the way into a pull request. This fork of **First Contributions** is a practice space for the Git workflow. The original community tutorial is available in many languages.

![A first contribution, from a personal fork and local branch to a pull request and review](docs/images/guide.png)

[Original project](https://github.com/firstcontributions/first-contributions) · [Choose a translation](docs/translations/Translations.md) · [Use GitHub Desktop](docs/gui-tool-tutorials/github-desktop-tutorial.md)

## Make your first change

1. For the upstream exercise, open the original project and choose **Fork**. For practice against this repository, fork this repository instead.
2. Copy the clone URL from **your fork**. Replace `YOUR-USERNAME` in the following commands.

```sh
git clone https://github.com/YOUR-USERNAME/first-contributions.git
cd first-contributions
git switch -c add-my-name
```

3. Open [Contributors.md](Contributors.md) and add your name as a list item following the surrounding entries. Save the file.
4. Inspect your edit and publish the branch:

```sh
git diff -- Contributors.md
git add Contributors.md
git commit -m "Add my name to the contributors list"
git push -u origin add-my-name
```

5. On GitHub, select **Compare & pull request**. Check that the **base repository** is the project you intend to contribute to and the **head** is your branch. Submit the request.
6. If a reviewer asks for a change, edit, commit and push to the same branch. The open pull request updates automatically.

## Keep learning

[Git workflow scenarios](docs/additional-material/git_workflow_scenarios/additional-material.md) covers common follow-up tasks. The [GUI tutorials](docs/gui-tool-tutorials/) show how to perform the same exercise in desktop tools. The original tutorial and its contributors are credited in the [upstream repository](https://github.com/firstcontributions/first-contributions). See the [license](LICENSE).
