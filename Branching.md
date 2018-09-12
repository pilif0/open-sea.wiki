Apart from `master`, there are two main types of branches: `release/___`, and `feature/___`. This scheme is meant to minimise the possibility of the `master` branch containing broken code.

## Release Branches
* Contain the stable minor versions of the project.
* Based on the `master` branch.
* After the branching point, only serious bug fixes are applied.
* Named `release/<major>.<minor>`.
* Patch versions on these branches are handled with tags.

## Feature Branches
* Contain any work currently in progress that will take more than one commit.
* Focus on one logical feature and avoid unconnected changes.
* Allow a team to work on one feature away from others by acting as the team's temporary `master` branch.
* Can be a base for further personal branches.
* Merged into `master` via a Pull Request once all issues are addressed.

## Other Branches
* When more than one commit of refactoring is done, a `refactor/___` branch should be used.

## Versioning
* Follows [Semantic Versioning](https://semver.org/).