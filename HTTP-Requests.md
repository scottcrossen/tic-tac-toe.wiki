All http requests will receive a response-body of the following form:

```
{
    session: "abcdefg", /* Required */
    board: [
             [1,0,2],
             [0,1,2],
             [0,0,1],
           ],
    size: 3,
    turn: 1, /* 
    player1: "Player name",
    player2: "Player name", /* You don't need to use these */
    updated: Date
}
```

Http post requests can specify individual fields such as turn, player, session, board. They MUST specify session in the request body. They can also add to a specific column via short-hand notation:

```
{
    session: "abcdefg",
    move: {
            player: 0, /* This will be auto-incremented by the api */
            column: 1, /* Index starts with 0 */
            row: 2
          }
}
```
Http get requests should be of form /board?session=[session]

Http delete requests should be of form /board?session=[session]