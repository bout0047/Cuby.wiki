# Branching Rules 
## Branch Types

- **Main**: The main branch is the production-ready branch. **DO NOT COMMIT TO MAIN!!!**

- **Develop**: The development branch where new features and bug fixes are integrated. All feature branches should be merged into this branch.

- **Release/**: Release branches are created for preparing a new production release. They branch off from the `develop` branch and are named with the version number being prepared. Naming convention: 'release/1.x.y`.

- **Feature/**: Feature branches are created for developing new features or enhancements. They branch off from the `develop` branch and are named with a descriptive title of the feature. Naming convention: `feature/feature-description`.

- **Testing/**: Testing branches are offshoots of feature branches. They are to be used when multiple possible solutions appear, and the development of the feature is already in progress. Naming convention: 'feature-description/solution-description'.

- **Bugfix/**: Bugfix branches are created for fixing specific bugs. They branch off from the `develop` branch and are named with a reference to the issue they are fixing. Naming convention: `bugfix/issue-#`.

- **Hotfix/**: Hotfix branches are created to address critical issues in the production environment. They branch off from the `main` branch and are named with a descriptive title of the issue. Naming convention:`hotfix/issue-description`.

## Pull Request Guidelines

- Before a feature, bugfix, or hotfix branch is merged into `develop` or `main`, a pull request must be created.

- Pull requests should be reviewed by at least one other team member other, preferably one familiar with the issue.

- Code should be tested and documented before creating a pull request.

- The pull requested should be labeled appropriately, indicating its purpose.

- Create a pull requested after successfully resolving an issue, don't allow them to get too long.

## Code Review

- Code reviews should be thorough and focus on code quality, readability, and adherence to coding standards.

- Use the pull requests comments to address any issues / uncertainties.

- Ensure that automated tests pass before merging the code.

## Issue Tracking

- Use GitHub issues to track and manage feature requests, bug reports, and tasks.

- Link pull requests to relevant issues by mentioning the issue number in the description.

## Continuous Integration (CI)

- Integrate CI/CD tools to automate testing and deployment processes. Ensure that the CI pipeline runs on every PR to catch issues early.

## Branch Cleanup

- Delete feature, bugfix, release, and hotfix branches after they are merged to keep the repository tidy.