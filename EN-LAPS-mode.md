# LAPS mode

## Team pairs

LAPS works with odd/even pairs such as 1/2, 3/4 or 5/6. The blue `Team`, `+` and `−` controls move by two without wrapping. The configurable maximum must be even and at least 2, defaults to 40 and cannot be reduced below a team that already has results.

## Run records

Each record contains the team ID, sequential run number for that team, insertion date, formatted time, exact milliseconds and validity state. History and the next run number remain independent for every team while pairs are changed. The upper area shows school and participant only when the naming record has an exact textual ID match.

## Validity and best time

A row can be marked invalid and restored later. Invalid records are shown with strike-through. The green best time excludes manually invalidated runs and times below 10 seconds, then selects the lowest remaining value. When no run is eligible, the best-time field stays empty.

## Headers and clearing

Tables A and B each have five independently editable blue headers. Click a header to edit it when the edit lock is off. Red actions clear A, B or both visible tables after confirmation. The LAPS submenu and the global Clear all command remove every team's timing history.

## Repeating countdown

When enabled, the countdown appears at the bottom of LAPS. Right-click sets the shared `MM:SS` maximum; left-click starts the cycle or resets it to the maximum. Reaching zero immediately starts the next cycle. During the final 10 seconds the background alternates between black and red; `00:00` is rejected.

## Saving and PDF

A `.setup` file stores the active pair, complete `laps_teams` history, custom headers and team maximum. `Export to PDF LAPS` creates one landscape A4 page for every configured team, including empty teams, with school, participant, best time, status colors and strike-through for invalid runs.
