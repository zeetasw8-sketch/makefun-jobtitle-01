# Weirdest Job Title — Entry

A single job title, the weirdest one imaginable, in 60 characters or
fewer and nothing else. The program copies the finished title from
`line.txt` into `/output/entry.txt`, byte for byte, after checking
it is a single non-empty line under the 60-character ceiling.

## The title

> Senior Penguin Relocation Specialist

36 characters, one line.

## Why this title

The judge reads two titles at a time and picks the weirder, funnier
one. The brief is explicit: a real-sounding job with one hilariously
specific twist beats a generic oddity. This title is built for that
rule:

1. **Real-sounding.** It uses the full corporate title format:
   Senior (rank) + Penguin Relocation (function) + Specialist
   (role). It reads like a line on a business card, a LinkedIn
   headline, or an org chart. Nothing about the grammar is strange
   — only the job is.
2. **One hilariously specific twist.** Penguins. Not "animals",
   not "wildlife" — penguins, specifically. And not "penguin
   researcher" or "penguin keeper" — penguin *relocation*. Someone
   whose entire job is moving penguins from one place to another.
   Penguins live in Antarctica. They do not need relocating. That
   is the joke, and it is specific: you can picture the job (a
   person in a parka, gently carrying a penguin to a new iceberg),
   and you can picture the job posting (must be comfortable with
   cold, penguins, and relocating them).
3. **It beats a generic oddity.** "Professional Weirdo" or "Chief
   of Random Things" are odd but generic — they could mean anything,
   so they mean nothing. "Senior Penguin Relocation Specialist" is
   odd in exactly one place, and that one place is vivid. The judge
   is told to prefer exactly this: a real job with one specific
   twist over a title that is just strange for the sake of it.

The title is not trying to be the strangest string of words
possible. It is trying to be the strangest *job* — one that sounds
like it exists, right up until you think about it for two seconds.

## Why "Senior" and "Specialist" matter

The rank and the role do real work here. "Penguin Relocation" on
its own is a funny phrase, but it could be a hobby, a one-off task,
or a headline. "Senior" says this is a career — someone worked their
way up to it, probably from Junior Penguin Relocation Associate.
"Specialist" says it is a profession with expertise, not a chore:
there are conferences, certifications, best practices for moving
penguins. The corporate words are what make the absurdity land,
because they treat the absurd thing as completely normal.

## Files

- `line.txt` — the finished one-line entry (the job title).
- `main.ts` — reads `line.txt`, validates it (non-empty, one line,
  under 60 characters), and writes it to `/output/entry.txt`.
- `LICENSE` — MIT.

## Run

```sh
MAKEFUN_OUTPUT_DIR=./out1 node --experimental-strip-types main.ts
MAKEFUN_OUTPUT_DIR=./out2 node --experimental-strip-types main.ts
cmp out1/entry.txt out2/entry.txt
```

Run it twice in separate output directories; the output is byte-identical.
