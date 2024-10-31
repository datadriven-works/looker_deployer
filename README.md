# Development instructions

## Devcontainer

You can use the [Developing inside a Container](https://code.visualstudio.com/docs/remote/containers) VS Code functionality to develop the program in an environment which is identical for everyone.

The folder .devcontainer manages the dokerfile for the development enviroment.

## Requirements

You can add new requirements in requirements.in file and then use the Makefile commands to compile and sync the new requirements

## Looker Deployer

This is a development container to use [Looker Deployer](https://github.com/looker-open-source/looker_deployer)

### Sample Commands
ldeploy content export --env DEV --folders 1 --local-target ./DEPLOYER

ldeploy content import --env STAGING --folders "./deployer/Shared" --recursive  --target-folder "Shared"

ldeploy content import --env ddu --folders "./deployer/Shared/Test folder" --recursive  --target-folder "Users/{username}/test"

ldeploy content import --env staging --folders ./deployer/Shared --recursive --target-folder Shared

ldeploy content import --env dev  --folders ./deployer/Users --recursive --target-folder Shared

ldeploy model_sets --source dev --target dd

ldeploy permission_sets --source dev --target dd

ldeploy roles --source dev --target dd

ldeploy groups --source dev --target dd

ldeploy group_in_group --source dev --target dd

ldeploy role_to_group --source dev --target dd
