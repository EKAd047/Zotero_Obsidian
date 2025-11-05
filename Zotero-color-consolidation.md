```dataviewjs
//----------------------------------------------------
// Consolidate Zotero highlights by color (with comments)
//----------------------------------------------------

// 👇 Change this to where your Zotero notes live
const zoteroFolder = "Literature";      // e.g. "Literature" or "Highlighted notes"
const outFolder = "Zotero_Colors";      // must exist at vault root

// Gather all files from Zotero folder
const files = app.vault.getFiles().filter(f => f.path.startsWith(zoteroFolder));

dv.paragraph(`📁 Found **${files.length}** Zotero notes in folder "${zoteroFolder}".`);

let colorGroups = {};

for (const f of files) {
    const content = await app.vault.read(f);

    // Match highlight color and text
    const highlightRegex = /<mark class="hltr-([a-z]+)">["“]?(.+?)["”]?<\/mark>/gms;
    let match;

    while ((match = highlightRegex.exec(content)) !== null) {
        const color = match[1].toLowerCase();
        const text = match[2].trim();

        // Look for an optional comment directly below or nearby
        const commentRegex = new RegExp(`${match[0]}[\\s\\S]{0,200}?(?:\\n|\\r\\n)?([^>\\n].*?(?=\\n>|$))`, "m");
        const commentMatch = content.match(commentRegex);
        let comment = "";
        if (commentMatch && commentMatch[1] && !commentMatch[1].includes("<mark")) {
            comment = commentMatch[1].trim();
        }

        if (!colorGroups[color]) colorGroups[color] = [];

        let entry = `> ${text}`;
        if (comment) entry += `  \n💬 *Comment:* ${comment}`;
        entry += `  \nSource: [[${f.basename}]]`;

        colorGroups[color].push(entry);
    }
}

// Write color-based summary notes
for (const [color, texts] of Object.entries(colorGroups)) {
    const path = `${outFolder}/${color.charAt(0).toUpperCase() + color.slice(1)} Highlights.md`;
    const header = `# ${color.charAt(0).toUpperCase() + color.slice(1)} Highlights\n\n`;
    const body = texts.join("\n\n---\n\n");
    await app.vault.adapter.write(path, header + body);
}

dv.span("✅ Consolidation complete! Check your `" + outFolder + "` folder.");
```
