How we organize our git flow:
* `master` and `development` branch are protected from direct push. Only pull requests are allowed for changing this branches
* For every pull request required one approve before merge.
* Branch naming:
  * `feature/<branch-name>` for regular branches
  * `fix/<branch-name>` for bug fixes
* After successful merge, merged branch must be deleted

For syncing your branch with latest:
* Pull changes from development
* Checkout to your branch
* Merge development in your branch. Ex command: `git merge development`