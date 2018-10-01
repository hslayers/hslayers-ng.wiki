## Git workflow ([detailed explanation](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow))
* two main branches - _master_ and _develop_ - and _feature_ branches
  * master for stable releases only
  * develop for testing and combining new features
* create branches for new features named either after the feature purpose (e.g. _geolocation_, _vector-tiles_) or the issue number (e.g. _issue-121_) or e.g. _hotfix_ branch.

Example of the workflow:
1. create a new branch based on `develop`:
```sh
git checkout develop
git checkout -b feature_branch
```
2. develop new features and commit the changes (see [commit guidelines](commit_guidelines) on how to write a good commit message):
```sh
git commit -am "Add new supercool feature"
```
3. if other changes happened on `develop` branch meanwhile, you need to rebase:
```sh
git fetch -all
git rebase develop
```
4. in case of any conflicts, resolve them during the rebase and then push the changes:
```sh
git push -u origin feature_branch
```
5. create a pull request for the `feature_branch` to merge into `develop`