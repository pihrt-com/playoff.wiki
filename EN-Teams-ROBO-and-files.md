# Teams, ROBO and files

## Team naming

The Team naming dialog stores school, participant and backward-compatible legacy data for each textual ID. IDs are matched exactly: `3` does not match `03` or `+3`. The table title and four headers are editable. Best time is always derived from eligible LAPS runs and is not permanently copied into naming data.

## Excel

Excel import accepts empty optional cells. Export uses four columns: ID, school, participant and best time; the final cell contains raw integer milliseconds rather than formatted text. Save the current `.setup` before a large import.

## Online ROBO import

ROBO settings contain the HTTPS API address, key and rules for the pre-round and round of 16. Preview and confirmation are available only when the pre-round is enabled. Playoff uses the `rank` supplied by the ROBO API rather than recalculating it from times, and shows teams, mapping rules and the local generation time before confirmation.

The default key places ranks 9 through 24 in the pre-round and directly seeds 1, 8, 5, 4, 3, 6, 7 and 2 into the round of 16. The eight pre-round winners have stored target positions. Missing ranks, duplicates, an invalid response or a non-HTTPS URL stop the import with an error.

## Save formats

`Save to file (settings only)` writes JSON to `.setup` or `.json`. It contains the bracket, appearance, teams, LAPS, USB and other settings but does not package external media. `Save to folder (ZIP)` adds `settings.json`, the custom sound library and the current background image. Loading the ZIP restores expected media into local storage and verifies custom sounds by content.

## Backward compatibility

Older `.setup` files receive safe defaults. The legacy `desc` field is loaded as school, projects without LAPS history start with empty history and a maximum of 40, and new optional features do not change previous project behavior until configured.
