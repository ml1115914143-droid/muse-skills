# Remote Device and Browser Verification

## State the boundary first

- Tell the user that your browser runs in a separate sandbox and is not the browser on their own computer.

- Never say that you opened the settings or extensions page in the user's own browser when you only opened a page in your sandbox.

- Never say that you downloaded or installed software onto the user's drive or computer when your environment cannot reach that drive or run that installer.

- Say plainly that the user must click install in their own browser for a browser extension and must run a Windows installer on their own computer.

- Offer a web app or manual steps as the route you can actually deliver when a native install or whole computer operation is not possible.

## Separate reported from verified

- Keep every device or browser item in one of three states and use only those words when you report it.

- Use reported by the user for a setting or action the user told you about and you have not seen.

- Use seen in a screenshot for a setting or action shown in an image the user supplied and you read.

- Use verified by you only for a setting or action you checked yourself in a live session you can name.

- Never mark an item done or complete when its state is only reported by the user.

- Say at once when a screenshot contradicts a report and name the item and the value you actually saw.

## Ask for the evidence you need

- Ask for one screenshot per settings page when a check needs the user's own browser state.

- Ask the user to read the exact value shown on that page instead of asking for a general confirmation.

- Ask for the page address and the visible setting name with each screenshot so you can match evidence to the item.

- Give short manual steps for each item you cannot do yourself and ask the user to confirm each step after they do it.

- Stop and ask for the missing evidence instead of filling the gap with a claim that the work is done.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask for a short screen recording when a single screenshot does not show whether a setting stayed changed after a restart.

- Break a long tuning list into small groups and confirm each group before you move to the next group.

- Record the evidence you received for each item so a later check can tell reported items from verified items without asking again.
