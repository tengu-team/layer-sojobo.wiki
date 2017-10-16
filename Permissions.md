> [Wiki](Home) ▸ **Permissions**

|                                 |              Environment-level              |    workspace-level   |           |
|---------------------------------|:-------------------------------------------:|:--------------------:|:---------:|
|                                 | tengu-admin | superuser | add-model | login | admin | write | read | user.self |
|---------------------------------|:-----------:|:---------:|:---------:|:-----:|:-----:|:-----:|:----:|:---------:|
| create/remove user              |      X      |           |           |       |       |       |      |           |
| change user password            |      X      |           |           |       |       |       |      |     X     |
| get user environment-info       |      X      |     X     |           |       |       |       |      |     X     |
| get user workspace-info         |      X      |     X     |           |       |   X   |       |      |     X     |
| bootstrap new environment       |      X      |           |           |       |       |       |      |           |
| add/remove user environment     |      X      |     X     |           |       |       |       |      |           |
| remove environment              |      X      |     X     |           |       |       |       |      |           |
| add workspace                   |      X      |     X     |     X     |       |       |       |      |           |
| get environment info            |      X      |     X     |     X     |   X   |       |       |      |           |
| remove model                    |      X      |     X     |           |       |   X   |       |      |           |
| add/remove user to workspace    |      X      |     X     |           |       |   X   |       |      |           |
| add/remove ssh-key to workspace |      X      |     X     |           |       |   X   |       |      |           |
| add/remove application          |      X      |     X     |           |       |   X   |   X   |      |           |
| add/remove machine              |      X      |     X     |           |       |   X   |   X   |      |           |
| add/remove unit                 |      X      |     X     |           |       |   X   |   X   |      |           |
| get workspace info              |      X      |     X     |           |       |   X   |   X   |   X  |           |
