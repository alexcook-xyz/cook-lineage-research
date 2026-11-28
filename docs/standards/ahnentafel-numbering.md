# Ahnentafel Numbering

This repository identifies each person on the patrilineal line by an **Ahnentafel number** instead of a plain generation count.

## Rules

1. The starting point (the living subject) is **No. 1**.
2. A person's father is numbered **2n**; a person's mother is **2n + 1**.
3. Because this repository follows the direct paternal line only, the numbers are consecutive powers of two. Generation *g* has number 2^(g−1).
4. Mothers (odd numbers) are recorded inside the profile of the child on the line, and receive their own number in the text when known (for example, Eliza E. Cole, mother of No. 16, is No. 33).

## Line in this repository

| Old label | Ahnentafel No. | Profile |
|:---:|:---:|---|
| Gen 1 | 1 | [Living subject](../../people/ahn-001-living-subject.md) |
| Gen 2 | 2 | [Living line member](../../people/ahn-002-living-line-member.md) |
| Gen 3 | 4 | [Arlin Cook](../../people/ahn-004-arlin-cook.md) |
| Gen 4 | 8 | [Russell Cook](../../people/ahn-008-russell-cook.md) |
| Gen 5 | 16 | [George William Cook](../../people/ahn-016-george-william-cook.md) |
| Gen 6 | 32 | [George W. Cook](../../people/ahn-032-george-w-cook.md) |
| Gen 7 | 64 | [George Cook ("George B")](../../people/ahn-064-george-cook-b.md) |
| Gen 8 | 128 | [George Cook Sr.](../../people/ahn-128-george-cook-sr.md) |
| Gen 9 | 256 | [George Cook (Harris's Creek)](../../people/ahn-256-colonial-piedmont-ancestor.md) |
| Gen 10+ | 512+ | [Colonial immigrant ancestor](../../people/ahn-512-immigrant-ancestor.md) |

The immigrant ancestor is unidentified, so "512+" means No. 512 or a higher power of two, depending on how many generations separate No. 256 from the immigrant.

## File names

Profile files are named `ahn-NNN-slug.md`, where `NNN` is the zero-padded Ahnentafel number.
