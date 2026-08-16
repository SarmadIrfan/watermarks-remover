---
name: remove-ai-marks
description: Clean invisible Unicode watermarks and rewrite statistical AI text patterns.
---

# Remove AI Watermarks & Text Marks

When the user types /remove-ai-marks [text], process the input as follows:

## 1. Invisible Character Stripping (Layer A)
Inspect and strip all invisible Unicode characters, including:
* Zero-width spaces (U+200B)
* Zero-width non-joiners (U+200C)
* Zero-width joiners (U+200D)
* Left-to-right/Right-to-left marks (U+200E, U+200F)
* Soft hyphens (U+00AD) and tag characters (U+E0000–U+E007F)

## 2. Statistical Pattern Rewriting (Layer B)
Rewrite the provided text to remove generative sampling watermarks while maintaining the exact original meaning and structure:
* Vary sentence structures and phrase lengths.
* Replace predictable AI word pairings with natural synonyms.
* Retain technical terminology, quotes, and specific facts without alteration.

## Output Format
Return the sanitized, watermark-free text directly to the user along with a brief summary of removed marks.
