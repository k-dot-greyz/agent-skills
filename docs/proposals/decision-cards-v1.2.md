# Decision cards v1.2: chat-friendly display and source links (proposal)

Status: PROPOSAL, not adopted. Drafted 2026-12-17, consolidating input from the Content Manager, Marketing, Aesthetics, Image Gen, Asset Pipeline and Grok Bot assistants. Format owner: Chief of Staff (schema). Adoption needs the human decider's OK in their own words.

## Problem
The v1.1 chat rendering is a code block. Links inside it aren't clickable, there is no link back to the message a question came from, and cards about visual work (cover art, generated stills, mockups) show only file paths, which don't open in chat. Answering means typing an option id.

## Schema additions (all optional, backward compatible with 1.1)
```json
"origin": {
  "label": "Short human description of where the question came from",
  "chat_ref": "chat message address the client can link to (e.g. a sand-msg address), or null",
  "url": "https URL of an issue, PR or Page, or null",
  "path": "optional local path, used only when there is no chat_ref or url; shown as plain text, never as a link"
},
"media": [
  {
    "path": "absolute local path or https URL",
    "caption": "what it shows",
    "alt": "short alt text for the image",
    "role": "source | mockup | reference | contact-sheet",
    "option_id": "optional: which option it illustrates",
    "source": "generated | third-party | human-provided",
    "rights_note": "required when source is third-party: licence or usage terms"
  }
],
"chat_summary": "optional one-line plain-language override for the chat headline",
"answer_ui": "question_card | text (default: text)"
```
Per option (optional): `"chat_label"`: short button text (<= 40 chars). When the card is answered via a question card, this exact label is stored as `decision.verbatim_quote` (rule 3 unchanged).

Validator rules:
- `origin.chat_ref` follows rule 2: it must point at the decider's own message or the original source, never a bot relay (same relay checks as `message_ref`). Never fabricate a `chat_ref`.
- `origin.url` must be https with no embedded credentials (rule 9). `origin.path`, when set, is rendered as plain text in a code span; never emit a `file://` link.
- `media[].path` must exist locally or be https; WARN if missing. `alt` is required. `option_id`, when set, must match an option.
- `media[].source = third-party` requires `rights_note`.
- Run media through the existing content-rating checks. Never attach age-gated media to a card shown in a general-audience (SFW) room.
- At most 4 `media` entries are attached individually; for more, attach one contact sheet instead.
- The existing secret and token checks also apply to `origin` and `media` fields.
- An open card with no `origin` gets a WARN.

## Chat rendering v2 (`validate.py --render --chat`)
Plain Markdown, no code block, so links are clickable:

```
**🟡 Your call: <title>** · <class> · owner <bot>
**<question>**
1. ⭐ **<option chat_label> (recommended).** <one-line summary>
2. **<option chat_label>.** <one-line summary>
**Where it came from:** [<origin.label>](<chat_ref or url>)
**More detail:** card `<id>` · <N> smaller questions
```
- Status marker: 🟡 open · 🟢 decided · ⚪ done · ⚫ superseded/expired. Only open cards are shown as questions.
- At most one option is marked "(recommended)". If none is, the header says "No recommendation: your call".
- `media[]` images are attached under the card as images, not written as paths, with `alt` or `caption` as the image caption. 1–4 images are attached inline; more than 4 are combined into one contact sheet.
- Cost, risk and reversibility appear only when non-trivial (cost unknown/non-zero, risk med/high, not reversible); full detail stays in the JSON.
- Origin links use a `sand-msg` jump link for a same-chat message, or an https issue/PR/Page link elsewhere. `sand-msg` links work only inside the chat app, not in Slack or email.
- Tap-to-answer: when `answer_ui` is `question_card` (for example an open card with 2–6 clear options), the relaying bot also sends a question card with one button per option (`chat_label`), so the human can tap instead of typing. The tapped label is stored verbatim as `decision.verbatim_quote` with `channel: question_card`. Free-text answers are still allowed. Where a chat can't show question cards, the human types their answer, which is stored verbatim with its message ref.
- The v1.1 code-block render stays available as `--render` for logs and GitHub issues.

## Rollout
1. CoS reviews and updates schema to 1.2 plus validator fixtures (ok-/warn-/bad- for origin, media and rights notes).
2. Pilot on a small set of visual-work cards and check how they look in chat.
3. Human decider approves adoption in their own words; then team-wide.
