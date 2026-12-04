# Rebuild a Legacy Access MDB File

## Diagnose the error before you rebuild

- Read the exact error the user reports, including the DAO error number, before you change anything.

- Do not blame missing field properties, date defaults, or a missing reference for a DAO error 3265 until you have compared the original file with the file you created.

- Compare the index collation of the original file with the index collation of the newly created file.

- Treat Japanese collation LCID 1041 indexes as a creation limit when the original file uses them and the creation tool cannot write them.

- Test one hypothesis at a time and recheck on the real device after each change instead of stacking several fixes at once.

## Rebuild on a byte copy of the original

- Keep the original file untouched and work only on a copy.

- Copy the original file byte for byte and use that copy as the base for the rebuilt file.

- Replace only the contents inside that base file and never deliver a freshly created MDB file as the replacement when the original uses LCID 1041 indexes.

- Tell the user when a personal data index had to use general collation instead of Japanese collation, because the sort order may differ from Japanese dictionary order.

- Keep the rebuilt file and the original file separate until the rebuilt file passes verification.

## Verify on the real device before you call the rebuild finished

- Ask the user to open the rebuilt file in the desktop Access environment and confirm both reading and writing.

- Treat a rebuild as unconfirmed until that real device check passes, even when local checks look clean.

- Report the check as pending when the user has not yet confirmed it, and do not describe the file as working.

- Record which file was confirmed, which file is still pending, and the collation compromise that applies to each one.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for the original file first when only a rebuilt file is available, because the original carries the collation the rebuild must preserve.

- Offer to rebuild one file at a time when several files need the same treatment, so a failure in one file does not block the others.
