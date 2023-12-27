## Rule Anatomy
\[-|--]key\[|alias]\[\[]]=

## Arguments
| Key                    | Description               | Notes                                                 |
| ---------------------- | ------------------------- | ----------------------------------------------------- |
| status                 | Required arg              |                                                       |
| status?                | Optional arg              | Must be last argument                                 |
| status=default         | Arg with default          |                                                       |
| status?=default        | Optional arg with default | Must be last argument                                 |
| status[]               | Array arg                 | Must be last argument                                 |
| status[]?              | Optional array arg        | Must be last argument                                 |
| status[default values] | Array arg with default    | Must be last argument, Can optionally have '?' at end |

## Options
| Key                      | Description                          | Notes                                         |
| ------------------------ | ------------------------------------ | --------------------------------------------- |
| -s                       | Groupable boolean flag               |                                               |
| -s\|-S                   | Groupable boolean flag with aliases  |                                               |
| --status                 | Boolean flag                         |                                               |
| --sts\|--status          | Boolean flag with aliases            | '=' and '\[]' symbols can be added to the end |
| --status=                | Flag with variable                   |                                               |
| --status=default         | Flag with variable and default       |                                               |
| --status=[]              | Flag with array variable             |                                               |
| --status=[default values] | Flag with array variable and default |                                               |

NOTE: All options are optional :P