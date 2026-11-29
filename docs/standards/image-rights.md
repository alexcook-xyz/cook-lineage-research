# Image Provenance and Permissions

**Status: project policy, not legal advice.** This file sets how the repository records where each image came from and under what terms. It states **no copyright conclusion** about any image. Unknown terms are written "terms not recorded". Open questions for the owner are in section 5.

## 1. Basis

- **BCG Genealogist's Code of Ethics** (updated 11 March 2025): identify the sources used and quote precisely; do not claim another's work as one's own. Verified in `docs/standards/STANDARDS.md` row 4.
- **NGS Guidelines for Using Records Repositories and Libraries** (2016) and **NGS Guidelines for Sharing Information with Others** (2016): follow each repository's rules on access and copying; give credit; respect privacy and restrictions when sharing. These are recommendations, not NGS requirements (`STANDARDS.md`, rows 9 and 11, and the note on NGS Guidelines).
- **Guiding Principles for Responsible AI in Genealogy**, principle **Compliance**: comply with contracts, terms of service, intellectual-property and data-privacy rules when AI is used (`STANDARDS.md`, row 13).

## 2. Rules for this repository

1. Every image in `sources/` has a row in `docs/SOURCES_REGISTER.md` that names its provider and any known terms, or says "not recorded".
2. Cite the original record and its repository first; name the website or provider that supplied the image second.
3. Do not bypass a login, paywall, bot check or access restriction to obtain an image. A locked record is logged as a gap (as in the Prince Edward and Amelia index entries in `sources/muse-checkpoints/v4/Findings_So_Far.md`), not worked around.
4. Do not add images whose terms forbid redistribution. If the terms are unknown, treat the file as needing the owner's decision (section 5) before any public release or DOI deposit.
5. Processed images (`paper/plates/`) are derivatives. Always cite the unprocessed source image, and keep the original unaltered in `sources/`.
6. Images of living persons' details are handled by `docs/standards/living-persons.md` (restrict or redact; do not delete).
7. Any use of AI to retrieve or read images is disclosed (`docs/methods/ai-disclosure.md`) and must stay inside the provider's terms.
8. Private family images (obituary clippings, photographs, a family-tree backup folder) need the donor's or owner's permission recorded in the register.

## 3. Where the images come from, as far as the repository records it

| Repository or provider | What the repo holds from it | What the repo records about terms |
|---|---|---|
| **FamilySearch** (catalog films, DGS numbers, ARKs) | Q-2 census sheets and will pages (`sources/ky-adair/`); Prince Edward, Amelia, Spotsylvania, Orange, Caroline, Pittsylvania Deed Book 6 and 7 pages (`sources/va-colonial-lva/`, `sources/muse-checkpoints/`, `sources/va-pittsylvania/`); a screen capture of a locked index (`PE_DeedIndex_Locked_Screen.pdf`) | Terms not recorded. The locked-index capture shows FamilySearch's own wording: 'We don't have permission to share this image group. Access is usually determined by the records' creator or custodian or by data privacy laws.' The Muse requests say the agent used its own FamilySearch account. |
| **Library of Virginia** (patents, grants, Chancery Records Index) | Patents 21 and 29, Grants A images (`sources/va-colonial-lva/`); chancery files are cited, not archived | Terms not recorded. Reel numbers and TIFF names are recorded for Patents 29 (reel 27), Grants A (reel 42) and Grants P (reel 56, not archived). |
| **County courthouses** (Adair Co., Ky.; Pittsylvania Co., Va.; Prince Edward, Amelia, Spotsylvania, Orange and Caroline Cos., Va.) | The records themselves are the custodians' holdings; the images came through the providers above or by routes not recorded | Custodian terms not recorded. For the Pittsylvania and several Adair images the provider is not recorded at all. |
| **Ancestry** | Index leads only (`questions/Q-2/log.md`); the owner's session was used to find ED and page numbers; the owner's 'Cook Family Tree' backup folder is the local source of the obituary clippings and the draft card (`scripts/prepare_plates.py`) | Terms not recorded. Ancestry-hosted images, if any, are not identified as such. |
| **Internet Archive** | The paper cites Internet Archive leaves for Pittsylvania Deed Books 6 and 7, the index to wills, and Court Record Book 28; none is archived except through the Deed Book 6 and 7 files | Terms not recorded. |
| **Newspapers** (a Columbia, Ky. paper and a Campbellsville, Ky. paper) | Two obituary clippings (`sources/ky-modern/`) | Publisher, date, page and the site or archive that supplied the clipping are not recorded. Terms not recorded. |
| **Kentucky vital records (State Board of Health, Bureau of Vital Statistics) and the Adair County Clerk** as custodians (death certificate, marriage record); supplier of the images not recorded | One death certificate image, one marriage image (`sources/ky-modern/`) | Provider and terms not recorded. |
| **Selective Service registration card** (the original cards are a federal record; custodian and supplier of this image not recorded) | One card image (`sources/ky-modern/`) | Provider and terms not recorded. |
| **Find a Grave** | Cited only, no image; memorial numbers are cited | Not archived; terms not recorded. Memorial text is user-contributed and is a lead. |
| **KYGenWeb transcriptions** | Cited only (`p1860_*.txt`, `c70_1870adair*.txt`); not in repo | Not archived; terms not recorded. |
| **Owner's private files** (family photograph, backups) | Referenced only | The owner's permission is assumed but not recorded. |

## 4. What this policy does not do

It does not say any image is public domain, licensed, or restricted. It does not give a view on fair use, database rights or contract terms. Those need the owner's decision and, if wanted, a lawyer's.

## 5. Questions for the owner

1. For each provider in section 3: have you read the current terms of use for downloaded images, and do they allow republishing on a public GitHub repository and in a DOI deposit (Zenodo)? Please record the answer here.
2. Are the Muse passes' use of FamilySearch (the agent's own account) and Ancestry (your account, for leads) within each service's terms for automated or agent-driven access?
3. The 119 files under `sources/` and `paper/plates/`: which should stay public, which should be restricted, and which should be removed from the public tree (not deleted) until terms are known?
4. Who supplied the obituary clippings and the draft card, and may they be published? Which newspaper and date is each?
5. May processed plates (`paper/plates/`) be published, given they alter the images?
6. Should the byte-identical duplicates (23 + 2 images under `sources/muse-checkpoints/`) be retired to keep one copy of each provider's image?
7. Are there any county or state restrictions on publishing vital records dated within 100 years (the 1911 marriage record is over 100 years old; the 1935 death certificate is 91 years old; the draft card is for a man born in 1916)?
