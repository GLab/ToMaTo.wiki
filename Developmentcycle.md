## Repository access
The git repository is writable by all facility administrators. Additional developers can get write access on demand.

## Branches
The repository currently has two branches: master and stable. The branch stable should always contain a running version that will be run on the main server. All bugfixes for stable code are committed to the stable branch.
All new features and new code goes to the master branch which will a some specific points be merged into the stable branch. The master branch should regularly be merged with the stable branch to get the bugfixes into the master branch.