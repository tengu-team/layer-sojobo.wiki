# Controller access level actions
|                                   | tengu-admin | company-admin | superuser | add-model | login | user.self() |
|-----------------------------------|:-----------:|:-------------:|:---------:|:---------:|:-----:|:-----------:|
| Get info all environments         |    **X**    |               |           |           |       |             |
| Bootstrap environment             |    **X**    |               |           |           |       |             |
| Get info environment              |    **X**    |     **X**     |           |           |       |             |
| Remove environment                |    **X**    |               |           |           |       |             |
| Get models of authenticated user  |    **X**    |     **X**     |   **X**   |   **X**   | **X** |    **X**    |
| Create model                      |    **X**    |     **X**     |   **X**   |   **X**   |       |             |
| Get info all users                |    **X**    |     **X**     |           |           |       |             |
| Create user                       |    **X**    |               |           |           |       |             |
| Get info user                     |    **X**    |     **X**     |   **X**   |           |       |    **X**    |
| Change password user              |    **X**    |     **X**     |   **X**   |           |       |    **X**    |
| Delete user                       |    **X**    |     **X**     |           |           |       |             |
| Get ssh keys of user              |    **X**    |     **X**     |   **X**   |           |       |    **X**    |
| Edit ssh keys of user             |    **X**    |     **X**     |   **X**   |           |       |    **X**    |
| Get credentials of user           |    **X**    |     **X**     |   **X**   |           |       |    **X**    |
| Add credential for user           |    **X**    |     **X**     |   **X**   |           |       |    **X**    |
| Delete credential of user         |    **X**    |     **X**     |   **X**   |           |       |    **X**    |
| Get access of controllers of user |    **X**    |     **X**     |   **X***  |           |       |    **X**    |
| Get access of controller of user  |    **X**    |     **X**     |   **X**   |           |       |    **X**    |
| Grant controller access to user   |    **X**    |     **X**     |           |           |       |             |
| Get access of models of user      |    **X**    |     **X**     |   **X**   |           |       |    **X**    |
| Get access of model of user       |    **X**    |     **X**     |   **X**   |           |       |    **X**    |
| Grant model access to user        |    **X**    |     **X**     |   **X**   |           |       |             |

# Model access level actions

|                                      | admin | write |  read |
|--------------------------------------|:-----:|:-----:|:-----:|
| Get info model                       | **X** | **X** | **X** |
| Deploy a bundle                      | **X** | **X** |       |
| Delete a model                       | **X** |       |       |
| Get all applications of model        | **X** | **X** | **X** |
| Deploy an application                | **X** | **X** |       |
| Get info application                 | **X** | **X** | **X** |
| Expose application                   | **X** | **X** |       |
| Delete application                   | **X** | **X** |       |
| Get info config application          | **X** | **X** | **X** |
| Change config application            | **X** | **X** |       |
| Get info machines                    | **X** | **X** | **X** |
| Add a machine                        | **X** | **X** |       |
| Get info machine                     | **X** | **X** | **X** |
| Delete machine                       | **X** | **X** |       |
| Get info units of application        | **X** | **X** | **X** |
| Add unit to application              | **X** | **X** |       |
| Get info unit of application         | **X** | **X** | **X** |
| Delete unit of application           | **X** | **X** |       |
| Get info relations in model          | **X** | **X** | **X** |
| Add relation in model                | **X** | **X** |       |
| Get relations of application         | **X** | **X** | **X** |
| Delete relation between applications | **X** | **X** |       |