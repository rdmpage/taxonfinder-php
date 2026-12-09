# Names that are also ordinary words: a Yarowsky-style approach

Notes from a discussion in the bhl-elastic project (December 2026), to pick up here.
Nothing is built yet.

## The problem

A genus name can also be an ordinary word. taxonfinder finds the word and reports a
name, even when the text uses it as the ordinary word. Example, from *Annals of the
South African Museum* (BHL page 1522049, part 5071, p. 140), describing a snail:

> Umbilicus not very wide, but deep, extending to the apex. **Columella** weak, margin
> slightly reflexed, but in no way concealing the umbilicus.

Here "columella" is part of the shell, not the genus *Columella*. Its position at the
start of a sentence capitalises it, and taxonfinder reports it as a name. The same page
also gives "Caledon", which is a place (`Hab. Cape of Good Hope. Caledon (Connolly).`).

### What taxonfinder does now

`dictionaries/dict_ambig.txt` lists about 4,500 genus names that are also everyday
words. `Parser.php` scores such a word as an ambiguous genus (`g`, not `G`), and
`prepareReturnHash()` drops a standalone ambiguous genus; it is kept only inside a
binomial. This has two weaknesses:

- **The list only covers everyday English.** Technical terms such as *columella*,
  *lingula*, *ovula*, *pecten* and *bulla* are not on it, so they get through.
- **It is all-or-nothing.** A listed genus standing alone is always dropped, even when
  the context says it is a taxon ("Columella Westerlund", "the genus Columella").

### Why the CoL classification step can't fix it

bhl-elastic matches names to the Catalogue of Life and resolves homonyms (*Morus* the
bird or the plant) by the page's majority lineage. That chooses between two *taxa*.
Here the choice is between a taxon and an ordinary word, and the context *supports*
the wrong answer: the page is about snails, and the genus *Columella* is a snail. So
this has to be settled when names are found, from the words around each occurrence.

## Yarowsky (1995)

D. Yarowsky, "Unsupervised word sense disambiguation rivaling supervised methods",
ACL 1995: `reading/papers/P95-1026/`. Also in `reading/papers/`: Sánchez-de-Madariaga &
Fernández-del-Castillo, "The bootstrapping of the Yarowsky algorithm in real corpora"
(Information Processing & Management, 2008), not yet read for these notes.

Two observations:

- **One sense per collocation.** Nearby words strongly predict which meaning a word
  has. It is strongest for adjacent words and weakens with distance.
- **One sense per discourse.** A word tends to keep one meaning throughout a document.
  He found 99.8% agreement on his test words, and uses it as soft evidence, not a hard
  rule.

The algorithm:

1. Collect every occurrence of the ambiguous word, with its context.
2. Label a few examples of each sense using seed collocations (*life* against
   *manufacturing* for "plant"). This labels 1–2%; the rest is untagged.
3. Learn a **decision list** from the labelled examples: every clue (word just before,
   word just after, words within a window, ...), ranked by the log-likelihood ratio
   log(P(sense A | clue) / P(sense B | clue)), with smoothing. An occurrence is
   decided by the single strongest clue present; probabilities are not combined.
4. Apply it to the untagged examples, add those labelled above a confidence threshold,
   use one-sense-per-discourse to extend and correct labels, and repeat until stable.
5. Apply the final decision list to new text.

## Applying it to names

### The meanings

"Taxon" against "anything else". The second class is mixed: anatomical terms
(*columella*), places (*Caledon*), people, ordinary words. A yes/no decision is enough.

### Clues

- **Word sense:** an English adjective or verb after the name ("Columella weak",
  "Columella reflexed"); "the" before it.
- **Taxon sense:** a species epithet after it, an author, "gen.", "sp.", a subgenus in
  brackets.

The hard cases are nearly always a capitalised name at the start of a sentence;
mid-sentence, the ordinary word is lowercase and taxonfinder doesn't report it.

### Seeds come free from the text

- **Word sense:** the lowercase form in running text ("the columella is...").
- **Taxon sense:** the name in a binomial ("Columella edentula") or followed by an author.

These should label far more than Yarowsky's 1–2%. For common words this may make the
method nearly supervised (his 1994 decision lists), with the bootstrapping loop
mattering only for words with few seeds.

### A cheap first rule

Before any learning: a standalone capitalised ambiguous name followed by a lowercase
word that is *not* in taxonfinder's species-epithet dictionary but *is* a common English
word is the ordinary word. That alone catches "Columella weak".

## Where it goes

In taxonfinder-php, because the decision is made where tokens are classified (the `g`/`G`
choice in `Parser.php`), not afterwards in bhl-elastic, which only sees names and
offsets.

- **Offline (`tools/`):**
  1. Build the list of ambiguous words: `dict_ambig` plus CoL genera that appear in
     lowercase in BHL text. Elasticsearch can't count case (bhl-elastic's index
     lowercases text), so this is a pass over a sample of pages. `tools/bhl-archive.py`
     pulls an item's OCR out of the BHL archive. (`tools/make-corpus.php` builds test
     documents for comparing against node-taxonfinder, not BHL text.)
  2. Collect the contexts and learn the rules.
- **Shipped:** the learned rules as a dictionary file beside `dict_ambig.txt`, so the
  finder stays self-contained.
- **At runtime:** the Parser checks each standalone ambiguous name against the rules,
  keeps or drops it, and reports which rule decided (on the annotation), so cases can be
  checked by eye. The rules would also recover genera on `dict_ambig` that are currently
  always dropped when they stand alone.
- **In bhl-elastic:** almost nothing. It could keep the deciding rule on each name
  annotation, then recompute names for indexed pages (`load-annotations.php`), which also
  refreshes `name_ids` and `about_path`.

## The corpus

Step 1 of the algorithm builds a keyword-in-context corpus as a by-product. Each row is
one occurrence of an ambiguous name:

| Field | Example |
|---|---|
| where | PageID 1522049, byte offset |
| before | `...but deep, extending to the apex.` |
| word (surface form) | `Columella` |
| after | `weak, margin slightly reflexed, but in...` |
| label | not a taxon |
| how labelled | seed (lowercase, binomial, author), learned rule (which one), document majority, or hand-checked |

It would be useful beyond this task:

- **Comparing name finders:** taxonfinder against gnfinder or an LLM.
- **Training data** for a better classifier later.
- **A benchmark** for "is this word a taxon name here?", which as far as we know does
  not exist; it could be published as a dataset.

Cautions:

- **Most labels would be machine-made.** Seeds are reliable by construction; labels from
  the bootstrapping rounds are only as good as the rules. As a benchmark it needs a
  hand-checked slice. Yarowsky evaluated against 37,232 hand-tagged examples collected
  over three years; a few hundred to a few thousand would do here.
- **The easy rows look different from the hard ones.** Lowercase examples are labelled by
  their case, which is trivial; the hard cases are capitalised at sentence starts. Clues
  to the right carry over ("columella weak" and "Columella weak" both mean the shell
  part), but the corpus must record the surface form so the easy rows aren't mistaken
  for hard ones.
- **Size.** Probably too big for git; keep it out of the repo and publish (e.g. Zenodo)
  when it is worth sharing.

## How close is this to Yarowsky?

**The same:** a decision list per word, clues ranked by log-likelihood ratio with
smoothing, decided by the single strongest clue; seeds, then bootstrapping;
one-sense-per-discourse as soft evidence.

**Different:**

- **Seeds** come from the text's structure (case, binomials, authors), not hand-picked
  collocations, and should be far more plentiful.
- **The senses** are taxon against a mixed "anything else", not two specific meanings.
- **One sense per discourse will be weaker.** A mollusc monograph can use the genus
  *Columella* and the shell's columella on the same page. Nearby words should decide
  each occurrence, with the document only as a tiebreak. Measuring it on the corpus (his
  accuracy/applicability table, redone for taxon names that are also ordinary words) is
  a result in itself.
- **Rare words.** His rules are per word, with thousands of examples each. With
  thousands of ambiguous genera, many will have only a handful, so we'd probably need
  clues shared across words too: "followed by a word in the species-epithet
  dictionary", "followed by an English adjective", "followed by a measurement". That
  goes beyond the paper and is probably what makes it work for rare names.

So "Yarowsky-style": his algorithm, with our own seeds and some shared clues. State the
deviations in the README when it is built.

## Open questions

- How to find the ambiguous words beyond `dict_ambig`: lowercase frequency in BHL text,
  an English or anatomical word list, or both.
- The size of the context window, and which shared clue classes to use.
- How the rule file is laid out, and how big it gets.
- How to choose and hand-check the evaluation slice.
- Whether places (*Caledon*) are handled here or left to the geotagger in bhl-elastic
  (which has a gazetteer, and "Hab." is a strong clue).

## First measurements (9 December 2026)

Two quick checks against the test documents in `junk/` (2,337 text files). The scripts
were throwaway and are not in the repo; nothing in the finder was changed.

### The cheap first rule, as written, is too blunt

"A standalone genus followed by a lowercase English word (`/usr/share/dict/words`) that
is not in the species dictionary" fires on **3,917 of 25,148** standalone genera. Almost
all are real genera followed by a function word: `and` (887), `from` (445), `in` (304),
`of` (301), `by`, `was`, `with`, `as` ("Coffea and Psilanthus").

Narrowed to:

- the start of a sentence (after `.`, `;` or `:`);
- not followed by a function word;
- genus rank only, not a family or higher taxon;
- not after `sect.`, `ser.`, `subg.` or `Basionym:`;
- not a hyphen-broken epithet (`Mimulus gut- tatus`);

it leaves **about 121**. Roughly two-thirds are anatomy, the false positives we want gone:
`Sacculus short`, `Telson entire`, `Harpe strong`, `Digitus short and delicate`,
`Clavus finely punctate`, `Juga greatly swollen`, `Peridium persistent`,
`Dactylus serrated`. The rest are real taxa, most of them followed by a **verb**
(`Diptera made up about 70%`, `Copepoda differ`, `Thysanura associated with`). So an
adjective after the word points to the ordinary sense and a verb does not: the clue
needs part of speech, not just "is an English word".

### The lowercase seed is a strong signal for anatomy

"The same word also occurs in lowercase in the same document" marks **105 word-document
pairs out of 7,514** standalone genera (whole items only, families excluded). The list is
mostly anatomy and morphology: Prosternum, Telson, Corium, Clavus, Sterna, Embolus,
Cuneus, Hymenium, Sclerotia, Pileus, Peridium, Digitus, Tegula, Tylus, Harpago, Cymbium,
Pterostigma, Cucullus, Harpe, Lamella, Mesosoma, Ligula, Palpus, Rostellum, Pollinia,
Rachis, Palea, Furca, Epipleura, Columella, Paraphysis, Radula, Merus, Dactylus, Volsella,
Juga, Propleura. The seed is often in the same sentence: "Sacculus short, narrow, clavus
and harpe reduced".

Its errors:

- **Lowercase epithets.** `quercus`, `bubulcus`, `lumbricoides` occur in lowercase as
  species epithets, which made Quercus, Bubulcus and Ascaris look like ordinary words. A
  lowercase occurrence straight after a capitalised genus must not count as a seed.
- **Genuine ordinary words**, correctly caught: `Asparagus`, German `Mit`, French
  `Restes`.

It also surfaced a **separate class**: epithets standing alone at a line start and read as
genera (Capensis, Occidentalis, Brasiliensis, Macrophylla, Ventricosus, Pictus). These
are not ordinary words; they belong with the Latin-diagnosis problem (`Discus carnosus`)
rather than here.

### What this suggests

- **Start with anatomy.** It is the largest class, its seeds are plentiful, and it can be
  measured on `junk/` without the BHL-wide count of step 1 below.
- **Places are a poor fit.** Caledon, Negombo and Matara almost never occur in lowercase,
  so they have no seed. Leave them to the bhl-elastic geotagger (`Hab.` and "Lake" are
  its clues).
- **Shared clues from the start.** Most of these words occur only a few times per
  document, so per-word decision lists will be thin; "lowercase elsewhere, not after a
  genus" and "followed by an adjective" will carry most of the weight.
- **Suggested first build:** a `tools/` script that writes the keyword-in-context rows for
  every standalone genus in `junk/`, and a runtime rule combining the lowercase seed with
  "adjective after", which marks the annotation with the deciding rule rather than
  dropping it, so the results can be checked by eye before it is switched on.

## Next steps

1. Sample BHL pages; count capitalised against lowercase occurrences of CoL genera to
   size the list of ambiguous words.
2. Try the cheap first rule and see what it catches and breaks.
3. Build the context corpus for a few test words (*Columella*, *Lingula*, *Pecten*),
   learn decision lists from the free seeds, and inspect the top clues.
4. Hand-label a small slice to measure accuracy and one-sense-per-discourse.
