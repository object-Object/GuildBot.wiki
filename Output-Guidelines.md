* All output messages, except for those that need to ping a user, should be in an embed.
* In most cases, embeds that are not an error message should have the color `0x007fff`.
* All embeds that are an error message should have the color `0xff0000`.
* Error messages should have a title telling the user what happened, and a description telling the user why it happened.
  * For example:

    ![](https://i.imgur.com/N7Um3xs.png)
  * List of error titles:

    | Title | Use case |
    |-|-|
    | Command couldn't be run! | A pre-command check fails and the command's code is not executed. |
    | Command failed! | Something goes wrong while the command's code is being executed. |