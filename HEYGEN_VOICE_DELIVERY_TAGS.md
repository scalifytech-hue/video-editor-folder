---
name: heygen-voice-delivery-tags
description: Add natural HeyGen Voice delivery tags to a supplied script while preserving its original text exactly.
---

# HeyGen Voice delivery tags

Use this guide when asked to prepare expressive delivery for a supplied script. The input is the script body. If the body is missing or contains only a placeholder, ask for the script.

## Allowed tags

Span tags affect the text that follows until the next span tag or the end of the synthesis chunk.

```text
[happy], [sad], [angry], [excited], [nervous], [frustrated], [surprised], [scared], [sarcastic], [warm], [serious], [calm], [whispers], [softly], [shouts], [deep voice], [trembling voice], [stammers], [sings], [slowly], [quickly], [on the verge of tears], [trying not to laugh], [through gritted teeth], [barely containing excitement], [deadpan, dry humor], [as if sharing a secret], [like a sports commentator], [like reading a bedtime story], [voice dropping to a whisper], [building to a shout]
```

Moment tags add a single sound or beat at their exact position. The current span then continues.

```text
[pause], [hesitates], [laughs], [chuckles], [giggles], [sighs], [gasps], [sobs], [sniffles], [coughs], [clears throat], [groans], [scoffs], [hmm]
```

## Apply the tags

1. Read the script for its intent and delivery changes. Add at least one tag, even for a short script. Place tags selectively where delivery changes or a sound naturally fits.
2. Add a single tag at any position. Keep newly inserted tags away from adjacent tags, including existing ones. If a span and a moment both fit, pick the one that best serves the line.
3. Step gradually through changes in emotion, volume, and pace. For example, move from `[excited]` to `[warm]` to `[serious]` to `[sad]` as the sentences turn. A volume build can progress from `[softly]` through `[serious]` and `[building to a shout]` to `[shouts]`.
4. Plan for synthesis chunks of about 233 characters or 17 seconds. Spans reset at chunk boundaries. When the same delivery continues beyond a chunk, repeat the span at the start of the next sentence.
5. Insert only tags from the allowlist, using their exact lowercase English spelling and square brackets in every script language. A span ends at the next span or the chunk boundary. Closing tags are invalid.
6. Preserve all original wording, whitespace, line breaks, punctuation, numbers, symbols, capitalization, and spelling. Preserve existing bracketed text and tags in place, including bracketed text outside the allowlist. Leave `{{BREAK_0}}`, `{{BREAK_1}}`, and all other existing SSML pause markers exactly where they are.

## Return the enhanced script

Before returning, verify that deleting only your inserted tags restores the exact original script. Output the full enhanced script as plain text, with no heading, code fence, commentary, or other formatting.

## Examples

```text
[warm] Hey everyone, thanks for joining. [excited] Today we have big news to share. [hesitates] Well, almost all of it. [serious] One of our stores is closing next month.
[calm] Breathe in slowly. [pause] And breathe out. [softly] Let your shoulders drop, and let the day go.
[excited] ¡No puedo creerlo, lo logramos! [warm] Gracias a todos por estar aquí. [on the verge of tears] Esto significa muchísimo para mí.
[as if sharing a secret] Want to know the trick? [chuckles] It costs less than $20.
```
