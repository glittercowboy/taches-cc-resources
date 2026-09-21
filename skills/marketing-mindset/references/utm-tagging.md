<overview>
A campaign you cannot attribute is a campaign you cannot kill. The rule is mechanical: **every link that leaves for the user's own property carries UTM; internal links never do.**
</overview>

<parameters>
- `utm_source` - the channel that sent the click: `devto`, `github`, `npm`, `telegram`, `habr`, `reddit`, `colony`
- `utm_medium` - the placement: `article`, `readme`, `package`, `post`, `comment`, `profile`, `bio`
- `utm_campaign` - the product or cluster: `mindset`, `tapac`, `hire`, `lyzhi`, `engine`

Adjust the vocabulary to the channels the user actually runs, then keep it fixed. A drifting vocabulary is the same as no tagging.
</parameters>

<rules>
- Tag only destinations the user owns. A third-party link stays clean.
- **Never tag internal site links.** An internal link with UTM restarts the session, so one visit looks like two and the page's own report becomes wrong.
- Never tag twice: a URL that already has `utm_source` is done. Tagging happens before the text ships, not after.
- Keep existing query params - append, never rebuild the URL.
- Tag at write time. Retro-tagging a published post loses the clicks that already happened.
</rules>

<procedure name="tag_a_piece">
1. Collect every outbound link in the piece before publishing.
2. For each link: is the destination owned by the user? No - leave it. Yes - append `utm_source`, `utm_medium`, `utm_campaign`.
3. Leave every internal navigation link untouched.
4. Verify: search the file for `utm_` and confirm each hit belongs to an external link to an owned destination.
</procedure>

<example>
```
https://example.com/guide.html?utm_source=devto&utm_medium=article&utm_campaign=mindset
```
</example>

<why_it_pays>
A channel with a tagged link can be read in the same report as everything else and killed on evidence. An untagged one only feels like it is working.
</why_it_pays>
