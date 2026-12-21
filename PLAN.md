## Glossary

While I'll mostly mention vocab because my primary use is for studying languages
this could also be generic information or facts for flash cards.

## Entry types

Like Anki and other flash card type apps, different entry types could/should have different fields,
these would be used when generating quizzes which can draw on the different
fields, an entry might have fields, "Thai-phonetic", "Thai-script", "English",
"Audio-clip", "Picture", these might be required or optional

types could be an image, video clip, or audio clip, these should be defined
when creating entry types, collections need to specify an entry type and
should be uniform so different quizzes etc can be designed around the entry
source

Entry types could include categories or other tags that can be used as filters
when creating courses or revision sessions.

## Collections

A group of entries, collections have an entry type and must stick to it, the
entry type could be updated though but if an entry type is already in use new
required fields could not be added.

A collection could be a filtered list of entries, entries are still standalone
and collections group them either by type or some filter based on a filter, eg.
we could make an image only collection off the thai language learning example
by selecting only entries that have a picture attached.

## Collection of entries

Should be quick and easy from initial opening of the app with different simple
collection methods

- simple text input, choose collection or entry type, supply fields.
- photo, take a photo of a sign or word, use OCR to pull text, use AI to
  describe the photo and make suggestions for words, can pull from the
  collection description
- audio recording, use AI/API to get transcripts to make suggestions for cards,
  create audio snippets from audio, automatically add text, can use AI apis.

## Photos/OCR

Take a photo of a sign, allow for marking or highlighting of areas to focus on
to pull words from, us AI apis to find translations and pre-fill entry fields.

## Revision

Revision covers creating a quiz, flash card and different modalities for
revising items in a collection, they would be generated from the collection
targeting different fields from the entries, they might be simple flash cards
targeting only specific fields, or they might be multi choice where the options
are picked at random or based on some rules and might span different fields.

First main revision modalities are simple flash cards, and multi choice quizzes.

## Courses

Courses can be created for a collection using different revision methods,
courses can follow fixed rules on how many items to provide per Revision
modality and mix modalities, they could be spaced repetition and different
periods for which they run, eg. once a week, every day etc... courses
create structure and frequency

## Quick revision

Start a revision session from a collection, same building block used in a course
but less structured, might be to quickly do 5 minutes of multi choice on a
specific topic.

---

Full product description: [docs/product-description.md](docs/product-description.md)

UX & interaction plan: [docs/ux-plan.md](docs/ux-plan.md)
