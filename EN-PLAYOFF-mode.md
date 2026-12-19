# PLAYOFF mode

## Creating the bracket

Set the number of teams, optionally enable the pre-round and third-place match, then generate the teams. Playoff supports brackets with up to 28 teams. Default round titles can be edited and are stored with the project. Line width, font size, color and background image can be changed without modifying results.

## Match control

Use the left mouse button to edit a team or value at a selected position. Use the right mouse button to advance a winner to the next round. Pre-round matches use stored links to the round of 16; overwriting another team requires confirmation. Solid connectors represent these advances in the same way as the rest of the bracket.

## Participants and best time

The participant table uses teams from the enabled pre-round and Round 1 and removes duplicate IDs. It shows configurable headers, school, participant and the best eligible time derived from LAPS. The best time is displayed as `MM:SS:mmm (milliseconds)` and is not written back into team naming data.

## START, countdown and gate

START can launch the one-shot countdown and send a command to the timing gate. When a gate is configured, Playoff blocks START until active-mode synchronization finishes and `ready_playoff` is received. This prevents a delayed synchronization command from cancelling a newly started race.

## Results and export

After a match, advance the winner with the right mouse button and edit the result when needed. `Export to PDF PLAYOFF` creates a vector bracket PDF with the background, round titles, teams, pre-round links and participant table. Enable the edit lock before operation if direct manual changes should be protected.
