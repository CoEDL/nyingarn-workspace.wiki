# To build the production containers:
```
./version-and-push.sh [minor | patch]
```

This will set the version in all the relevant places of the source code (api, tasks, ui and ui-repository) and create a git tag with that version. The repo will then be pushed to github where an action will create the containers.

To see the build progress go to [https://github.com/CoEDL/nyingarn-workspace/actions](https://github.com/CoEDL/nyingarn-workspace/actions)

