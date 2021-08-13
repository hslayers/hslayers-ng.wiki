## Component and naming style guide

HSLayers-NG should follow the Angular style guide:

https://angular.io/guide/styleguide

## Git workflow ([detailed explanation](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow))
* two main branches - _master_ and _develop_ - and _feature_ branches
  * master for stable releases only
  * develop for testing and combining new features
* create branches for new features named either after the feature purpose (e.g. _geolocation_, _vector-tiles_) or preferably the issue number (e.g. _issue-121_) or e.g. _hotfix_ branch.

Example of the workflow:
1. create a new issue on GitHub to reflect the purpose of the new branch
2. create a new branch based on `develop`:
```sh
git checkout develop
git checkout -b feature_branch
```
3. develop new features and commit the changes (see [commit guidelines](Development-Guidelines#commit-messages-more-information-on-chris-beams-blog-and-tbaggery-blog) on how to write a good commit message):
```sh
git commit -am "Add new supercool feature"
```
4. if other changes happened on `develop` branch meanwhile, you need to **rebase**:
```sh
git fetch --all
git rebase develop
```
**Do not skip the rebase.** It is important to do a rebase first instead of merging to keep the commit history clean.

5. **resolve** any conflicts during the rebase and then push the changes:
```sh
git push -u origin feature_branch
```
6. merge `feature_branch` into `develop`
  * either by directly merging:
```sh
git checkout develop
git merge --ff-only feature_branch
```
  * or by creating a **pull request** for your branch if you want to have your work approved by others

***
## How to add new icon from the WHHG font
1. Find the icon you need at https://www.webhostinghub.com/glyphs/#preview
2. Inspect the icon to find its code, e.g. `.icon-addcomment::before {content: '\f74a';}`
3. Copy this CSS style into whhg.css file (projects > hslayers > src > css > whhg-font > css)
4. Add correspondingg new line inside the subset-font.sh file (projects > hslayers > src > css), e.g. `# icon-addcomment U+f74a` and the icon's code into the penultimate line, e.g. ...`",U+f05c,U+f74a" --output-file="`...
5. Run the subset-font.sh script
6. Navigate to https://www.giftofspeed.com/base64-encoder/ , encode the updated subset.ttf file and copy the base64-encoded content
7. Paste the base64-encoded font inside the `src` property of `@font-face` rule inside the whhg.css file. E.g. ```@font-face {
    font-family: 'WebHostingHub-Glyphs';
    /* Encoded using https://www.giftofspeed.com/base64-encoder/ */
    src: url(data:font/opentype;charset=utf-8;base64,AAEAAAAQAQAABAAAR0RFRgASAE....```. Don't touch the `url(data:font/opentype;charset=utf-8;base64,` prefix, neither the `) format('truetype');` suffix
8. DONE

***
## Commit messages

We follow the **[conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)** guidelines.

For additional formatting of commit messages see [Chris Beams blog](https://chris.beams.io/posts/git-commit/) and [tbaggery blog](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)

Seven rules of a good commit message:
1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs. how

For example:
```
Summarize changes in around 50 characters or less

More detailed explanatory text, if necessary. Wrap it to about 72
characters or so. In some contexts, the first line is treated as the
subject of the commit and the rest of the text as the body. The
blank line separating the summary from the body is critical (unless
you omit the body entirely); various tools like `log`, `shortlog`
and `rebase` can get confused if you run the two together.

Explain the problem that this commit is solving. Focus on why you
are making this change as opposed to how (the code explains that).
Are there side effects or other unintuitive consequences of this
change? Here's the place to explain them.

Further paragraphs come after blank lines.

 - Bullet points are okay, too

 - Typically a hyphen or asterisk is used for the bullet, preceded
   by a single space, with blank lines in between, but conventions
   vary here

If you use an issue tracker, put references to them at the bottom,
like this:

Resolves: #123
See also: #456, #789
```

***
## Release workflow
We make public releases to GitHub and [npm](https://www.npmjs.com/package/hslayers-ng).

### Before releasing
If there is a demand for a new release, the **developer** then
1. provides a complete list of changes for the new release
2. creates a Pull request from `develop` to `master`
3. notifies one of the testers about it

The **tester** then
1. creates a ticket with list of features for testing in Trello (as a check-list)
2. does the actual testing – see [[Testing]]
3. moves the Trello ticket to "Done"
4. approves the Pull request

Either of those can make the actual public release then.

### Creating the release
The easy way of making a new public release is to use release-it which is also included in devDependencies. In order to automatically create a release with bundled files as assets on GitHub, you must provide a GitHub access token first.

Copy `.env.example` file and rename it to `.env`. Then obtain a GitHub access token as described [here](https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line) and fill it in the `.env` file.

Then just run:

`npm run release`

Note: never forget to run `npm run build` or similar command before release!

Without further settings, this will create new release on GitHub and publish the new version in npm.

### After releasing
When the changes goes public, the **tester** makes a fresh install of hslayers-ng from npm and checks that everything works as expected.

***
If you want to develop hslayers-ng and have a project which uses hslayers-ng at the same time, do a symlink to you local hslayers repository. Execute `npm link` inside hslayers-ng directory and then `npm link hslayers-ng` inside your projects directory. See [[Set up a dev environment]] for more dev tips.