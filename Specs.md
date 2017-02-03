Exit/return codes
==========

Exit codes for commands (`ttcopy` and `ttpaste`)
-------------------------------------------------

| Description                        | Exit status   | Note                                                                                    |
| -------------                      | ------------- | ------                                                                                  |
| Exit successfully                  | 0             |                                                                                         |
| Undefined or General errors        | 1             | something undefined for future use.                                                     |
| TTCP_ID/TTCP_PASSWORD is undefined | 3             |                                                                                         |
| Invalid option/argument            | 4             | same as GNU `sed`                                                                       |
| Nothing has been copied yet.       | 5             |                                                                                         |
| `openssl` got something wrong.     | 8             | Maybe, invalid password?                                                                |
| Failed to upload the content.      | 16             | transfer.sh might be down.                                                              |
| Failed to get the content url.     | 17             | cl1p.net might be down.                                                                 |
| Necessary commands are not found   | 127           | we can use it.. maybe.. http://stackoverflow.com/questions/1763156/127-return-code-from |
| Terminated by Ctl-C                | 130           | Try `$ cat` and type Ctrl-c.                                                            |

Return codes for functions (like `__ttcp::opts`, `__ttcp::is_env_ok`)
---------------------------------------------------------------------

| Description                              | Exit status   | Note                                                                                                     |
| -------------                            | ------------- | ------                                                                                                   |
| success and allow to continue procedure. | 0             | `return 0`                                                                                               |
| let command exit successfully            | 254           | `return 254` i.e, `--help` and `--version` options.                                                      |
| Other is same as commands.               | N/A           | i,e, if the function supposed that the command exits with `4`, the function should exit with `return 4`. |
