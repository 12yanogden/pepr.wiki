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
| Key             | Description                         | Notes                                         |
| --------------- | ----------------------------------- | --------------------------------------------- |
| -s              | Groupable boolean flag              |                                               |
| -s\|-S          | Groupable boolean flag with aliases |                                               |
| --status        | Boolean flag                        |                                               |
| --sts\|--status | Boolean flag with aliases           | '=' and '\[]' symbols can be added to the end |
|                 |                                     |                                               |

  

Flags ------------------------------------------------------------------------------------------------

Flags: Boolean ---------------------------------------------------------------------------------------

-s // Single dash flags must be boolean

-s|-S // Single dash flags must be boolean

--status

-s|--status // Single dash flags must be boolean

--sts|--status // Other aliases can have values, other symbols applied at end

  

Flags: Variable --------------------------------------------------------------------------------------

--status=

--status=default

--status=[]

--status=[default values]

  

Note: All options are optional

*/