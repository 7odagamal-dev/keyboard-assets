# keyboard-assets

Data files that our Android keyboard downloads when they are needed: dictionaries, emoji pictures, tables for Chinese
and Japanese input, and a swipe model. There is no program code here, and the keyboard never sends anything to this
repository.

The files are in the release named [`packs`](../../releases/tag/packs).

## What is in it

| Files | Content | Licence |
|---|---|---|
| `dict-*.zip` | Words by frequency, and which words follow each other | CC BY-SA 4.0. `dict-am`: CC BY 4.0 |
| `emoji-twemoji-*.zip` | Twemoji pictures | CC BY 4.0 |
| `emoji-noto-*.zip`, `emoji-blob-*.zip` | Noto Emoji and Blobmoji pictures | Apache 2.0 |
| `emoji-openmoji-*.zip` | OpenMoji pictures | CC BY-SA 4.0 |
| `input-ja-*.zip` | Kana to kanji, from the open source Mozc dictionary | BSD 3-Clause, IPAdic and Okinawa dictionary terms |
| `input-zh-*.zip` | Chinese words with their pinyin | CC BY-SA 4.0, readings MIT |
| `swipe-latin-*.zip` | Swipe model for Latin keyboards | MIT |

Every zip has a `notice.txt` with its sources, contributors and full terms. The data was normalised, filtered and changed
in format. The licences allow you to reuse it under the same terms.

## How the keyboard checks a file

`packs.txt` lists every pack with its size and SHA-256. Its first line is an ECDSA P-256 signature of the rest. The
keyboard contains the public key. It refuses a list with a wrong signature, a list older than one it has already seen,
and any file whose size or hash differs.

File names contain the start of the hash, so a published file never changes.

## Problems with the content

If you hold rights in something here and it is credited wrongly or should not be here, please open an issue.
