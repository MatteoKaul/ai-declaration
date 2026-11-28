# Implementing an AI Declaration badge

Use this guide when adding or updating an AI Declaration badge in a project README.

1. **Establish the label.** Check the maintainer’s declaration against the [label definitions](AI_DECLARATION.md). Use the stated scope of the project and ask for a decision when the available information does not establish a label. Use a written disclosure if none of the labels fits. An AI-written patch counts as a direct contribution when the project adopts it, even if someone applies it by hand.
2. **Embed one badge per README language.** Use the Capsule Signal Markdown example for the selected status and language. Place it near the project title or alongside existing project badges. Keep the status-specific alt text, link to the corresponding declaration heading, and visible `\*` immediately after the badge. Use the [English template](README.md#use-in-other-repositories) or the [German template](README.de.md#in-anderen-repos-verwenden).
3. **Include the asterisk note.** Copy the note directly below the badge or badge row in the same README. The note states that the badge was generated with AI and that the badge itself is excluded from the project code classification. Include it for every status, including **No AI Content**.
4. **Resolve the URLs.** Use the account, repository, and branch of the published declaration repository. If it has no published URL yet, keep the snippet as a draft with placeholders. Remote creation or publication requires the maintainer’s explicit authorization.
5. **Verify the result.** Check that the Markdown renders the intended SVG and the visible asterisk, that the badge opens the matching status in the chosen language, and that the note appears with the badge. Report any draft URL that still needs to be filled in.
