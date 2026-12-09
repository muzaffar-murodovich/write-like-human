# write-like-human

A Claude skill that makes text read like a person wrote it.

The checklist comes from Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) page, put together by WikiProject AI Cleanup after going through thousands of AI-written edits. I turned their observations into instructions and added a section on how the same habits show up in Uzbek ("muhim rol o'ynaydi", "shuni ta'kidlash joizki", "xulosa qilib aytganda" and so on).

## Install

Claude.ai: zip the `write-like-human` folder and upload it under Settings → Capabilities → Skills.

Claude Code:

```bash
cp -r write-like-human ~/.claude/skills/
```

## Use

Ask Claude to write something and add "odamga o'xshab yoz" or "write like a human". You can also paste a draft and ask it to de-AI it.

## O'zbekcha

Claude uchun skill: matnni AI yozgandek emas, odam yozgandek qiladi. Asos sifatida Wikipedia'dagi "Signs of AI writing" sahifasi olingan, ustiga o'zbek tilidagi qoliplar qo'shilgan. "Odamga o'xshab yoz" desangiz ishlaydi.

## Credit

Patterns are paraphrased from [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (CC BY-SA 4.0). Not every text with these patterns is AI-written; the page itself says so.
