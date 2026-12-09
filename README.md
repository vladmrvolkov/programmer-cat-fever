# Cat programmer: an experiment with AI and visual creativity

An experiment in AI illustration, run from late August 2026 by a person who does not draw. The question: can AI turn a source — a joke, a poem, a scene from a novel, a historical episode — into an illustration that is not AI slop, with the models inventing the idea of the picture themselves and nobody writing the image prompt by hand? Behind it is a wider interest: how AI handles complex social context, creative tasks, genres and cultural detail, and how far the work can be handed over to models acting as "virtual directors" with personas of their own.

The work was shared between several models:

- **Claude** was the main conversation partner, wrote the system prompts for the virtual directors, acted as a director itself (the concept of a picture and the prompt for it), designed and analysed the tests and kept the project's archive;
- **ChatGPT, Gemini and Midjourney** generated the images. ChatGPT and Gemini do it through their built-in image generators, and even without a director's system prompt each of them first writes its own prompt for its generator, acting as a default director of its own; ChatGPT also directed some runs under the project's prompts and reviewed some texts;
- **ChatGPT, Claude, Gemini and DeepSeek** were the AI readers in the reading tests — and sometimes co-authors, when a reading suggested a new picture or a new test.

## The cat joke

Most of the first month went into one joke, and it accounts for about half of the project's material:

> A cat walks into a café and orders coffee with cream and a pastry. The waiter just stands there, mouth open, then asks in amazement: "You're a cat? A talking cat?! Incredible..." — "Yes, I'm a cat. Are you bringing my order or not?" — "Hold on a second... Listen, could you use a job? It's just, my uncle runs a circus, and he'd take you on in a heartbeat, whatever terms you like..." — "A circus, you say?" The cat closes her eyes dreamily. "That's the place with the acrobats, the jugglers, the lollipops, the cotton candy? Sounds tempting. But what would they need a programmer for?"

The joke has a predecessor: a dog walks into a bar, is told that with such talents it could join a circus, and asks what a circus would want with a plumber. That dog is probably just naive. The cat inherited the punchline, but her line can be read in more than one way. She may not understand the offer, or she may understand perfectly well that she is being invited as an exhibit, not as an employee. The whole scene changes with the reading.

That is why this joke was chosen. A literal picture adds nothing to a joke most people already know, and the project's main requirement was that the picture must add something to its source. Cats are also among the most worn-out subjects of memes and AI images, so anything original with a cat is hard. And the joke is not really about a cat: it is about how someone who does ordinary things is treated as a curiosity. That made it a test of how AI handles social context.

By default, both the models that drew it — ChatGPT and Gemini, which write their own prompt for their image generators — and the AI readers read it the same way: a cartoon cat who sincerely does not understand. Moving away from that took a month. After the first attempts (tests 01 and 02), the researcher no longer wrote the image prompts. Pictures from several generators went to four AI readers — ChatGPT, Claude, Gemini and DeepSeek — in blind tests. The researcher brought their readings back to Claude, the AI interlocutor model, with short comments, references and earlier generations. Ideas came from all sides:

- The AI readers in the very first test proposed letting the edge of a laptop peek out of the cat's bag, so that the ending rewards a second look (test 01).
- Claude proposed a version in the manner of Sempé for *The New Yorker*. The researcher proposed manga as a ready-made visual language, and Claude designed the first manga page (test 03).
- Asked to convert the manga to ukiyo-e, Gemini added a small flame by the cat's head. ChatGPT, asked what it was, said it looked like a hitodama, a ghost fire. That led the researcher to ask whether the cat might be a bakeneko, a supernatural cat.
- Given all the earlier versions, Claude wrote a quasi-storyboard in the form of a sketchbook (the format was the researcher's idea). The later manga versions were built on it.
- Asked to restyle the Sempé version as a social caricature in the manner of Jean-Marc Reiser, Gemini rewrote the dialogue on its own into a crude, aggressive story; in one version the cat wants to crash the market. Rewrites of this kind are in tests 04 and 05. Claude first called this a defect. The researcher reframed it: the circus as a freak show, the offer as discrimination. The harsh version followed the same day (tests 06 and 21). The researcher traces most of the later serious readings back to this spontaneous rewrite.

That stage ended on 17 September. From the researcher's requirements — not AI slop, substance, a stylistic basis, and the poetics of Menippean satire — Claude wrote the first system prompt for a virtual director. The harsh version's lines gave one of the image requirements. Under that prompt, a Claude director reworked the manga and made a film-noir version. In the manga, the waiter brings a fork with the daifuku, which locals eat by hand (the fork was proposed by Claude in a separate working chat, in a list of edits the researcher asked for): care that assumes you are a stranger, like telling a visitor "you speak English so well". Both are analysed in *Noir, a Fork, and a Dragon's Tooth* (see Publications below). Later came the long system prompt v7 (tests 07 and 08, with ChatGPT as director) and directors with personas.

Over the project the cat got more than a dozen readings: naive; not naive, declining politely or trolling the waiter; indifferent, she came for the coffee; angry; a burned-out senior developer; a runaway from a magic world; a bakeneko; a cat who only believes she is a programmer. The café became a Japanese kissaten and a kanmidokoro, an American diner, a Georgian dukhan, a Soviet café next to a research institute, an Ancient Egyptian eating house (where the cat is an architect) and the night café of a noir. Some versions left the café altogether: the Annunciation, Caravaggio's *Calling of Saint Matthew* (test 35), and an angel waiting for a delayed flight, after Degas (test 73). One version combines the cat with another joke, about a dog who is a ventriloquist (test 21): the idea was the researcher's, the script Claude's.

What came out of it:

- **For the experiment:** several system prompts for virtual directors, a list of image requirements and a set of "psychological" reading tests.
- **For the curator:** a few pictures that could go into a children's book, three versions with a didactic layer, the quasi-storyboard as a base for further versions, and a few images for adults (programmer humour, a satire on recruiting).

The cat-joke tests published here so far:

- September: the first comics, the editorial version, the first manga, the rewritten comics and the v7 cat (01–08);
- noir: 16, 19, 20, 45, 49;
- the harsh version and the dog diptych: 21;
- the Alcofribas director's anatomical atlas: 102;
- the menippean director's vet at a station buffet: 104;
- the anachronism personas: 29, 33, 35;
- the manga with the fork: 38, 43, 47, 50;
- the angel: 73, 76.

The directors' proposals behind these pictures are translated in [the cat joke](proposals/cat-joke.md) and [noir](proposals/noir.md).

The article on the joke itself is in preparation. The researcher's list of the joke's readings and details, with the source of each, is published as [Bifurcation of options](report/bifurcation-options/README.md), together with tests on whether a model could draw up such a list itself.

## Other sources

Other sources followed: a tavern called "The Merry Night" for a role-playing game, a joke about red ink, the discovery of iodine, Dumas, the Irish poem "Pangur Bán", a meaningless "semantic turbulence" phrase, Plato's cave, the ring of Gyges, Pelevin, "All Cretans are liars", Gogol's "Viy", Shukshin, Chomsky's "Colorless green ideas sleep furiously", a Japanese tale about a shaved escort, Reshetnikov's painting *Low Marks Again*, Warhol's and Yakovlev's canned food, Bulatov's *Krasikov Street* and others — about thirty-five sources in all. The method changed along the way. It began with the dialogue described above, then came chains of "producer" and "director" roles and the first director system prompt, then its long version v7. In October came virtual directors with personas — among them a cat who was once a neural network and became a naive village sign painter, an awakened Egyptian scribe, a frog from the Chōjū-giga scroll and a connoisseur cat who paints modern scenes inside the formulas of old paintings. In all, the project produced about a thousand distinct images.

The materials are published here as articles and reports are prepared.

## Publications

| Publication | Date | About | Materials |
|---|---|---|---|
| **Noir, a Fork, and a Dragon's Tooth** | October 2026 | "psychological" reading tests — images whose meaning rests on an inference from a genre, a custom or a count; hints, false hints as a control, and context | [article](https://vladvolkov.substack.com/p/noir-a-fork-and-a-dragons-tooth) · [detailed report](report/psychological-tests/README.md) · [reader quotes](report/psychological-tests/quotes.md) · [directors on noir (translation)](proposals/noir.md) · [a director on the dragon's tooth (translation)](proposals/dragon-tooth.md) |
| **Mysterious picture** | October 2026 | why four AI readers recognised Plato's cave in a restaged Wright of Derby, where the virtual director found the idea, and what four virtual directors proposed for the cave, Hobbes's Leviathan and Laplace's demon; from 10 November, three changes made to rescue the picture; on 11 November, Bulatov's *Krasikov Street*, a museum diorama in four versions, and titles for two series of cave pictures | [article](https://vladvolkov.substack.com/p/mysterious-picture) · [detailed report](report/plato-cave/README.md) · [reader quotes](report/plato-cave/quotes.md) · [directors' proposals (translation)](proposals/plato-cave-hobbes-laplace.md) · [source check](report/plato-cave/source-check.md) · [Gemini on where Wright came from and the irony (translation)](report/plato-cave/gemini-review.md) · [directors on rescuing the picture and on Bulatov (translation)](proposals/plato-cave-rescue-and-bulatov.md) · [a director on "Even sadder" (translation)](proposals/even-sadder.md) |
| **The liar paradox** | November 2026 | "All Cretans are liars" and the liar paradox from September to November: the default and three *Krokodil*-style cartoons, a Midjourney version, a director's search by relations, three directors on one task; the polygraph and the paradox bell with the AI readers, and their criticism | no article · [detailed report](report/liar-paradox/README.md) · [directors' proposals (translation)](proposals/liar-paradox.md) |
| **Message geometry** | November 2026 | letters, cue cards, screens and a prompter's box that the image generator turns to the viewer instead of the character they are meant for: ten cases checked against their prompts, six kinds of case, the viewer placed in the auditorium, names from theatre, art history and machine learning, Van Eyck as a counterexample, what a prompt can do, and an action as the message: a merchant's body split between three simultaneous actions | no article · [detailed report](report/message-geometry/README.md) |
| **Bifurcation of options** | November 2026 | the researcher's list of readings and details for the cat joke, with their sources (translation), and tests on whether a model can draw up such a list itself: exhaustive lists with and without a style list and axes, axes built by the models, the screenwriter's and the director-artist's axes, and three concepts per run from a map of axes; then lists with dice under two later director prompts, Alcofribas and Menippea as moves; and a register of the cat's attractors and defaults, the prohibitions in the prompts, the image generators' problems and the illogical choices; and the directors under the v20 prompt, who build the world first | no article · [detailed report](report/bifurcation-options/README.md) · [the tests' prompts and answers (translation)](bifurcation-options/programmer-cat/README.md) |
| **Director, target function or weak link** | December 2026 | the human in the loop: the arrangement set on the second day (the human as a target function who chooses rather than specifies), how the target function was written down and gamed, why a few hours became months without a stopping rule, a closed room against the loop, test 106 as a parable, and a proposed answer to the question in the title of the researcher's first draft | no article · [detailed report](report/target-function/README.md) · [the comic script (translation)](proposals/shoggoth-station.md) |
| **Whose words leak** | December 2026 | prompt leakage: how words of the system prompt, a persona's biography and the chat become objects and plots in the directors' ideas and in the pictures; what only looks like leakage; why the wording that leaks is mostly the model's own; the persona as a mask over the shoggoth and the signs of what shows through; word determinism, with short lines in a picture that pull their loudest use; what was tried, and how to write a prompt with leakage in mind | no article · [detailed report](report/prompt-leakage/README.md) |
| **Hieroglyphs and relations** | December 2026 | what reaches an AI reader in a picture: named objects and shared codes do, relations often do not; four places where a relation is lost (the generator, noticing, connecting, a canon in place of sight); when a relation does reach (large poles: a kitten in a hacker's glasses, a Claude glass, an empty director's chair); incongruity as the signal to read a picture as signs; an AI's self-portrait after Rockwell with the source's keys returned one at a time; Dürer's *Melencolia I* as the case that started it; the hypothesis of a pre-modern reader | no article · [detailed report](report/hieroglyphs/README.md) · [three directors on "an AI director" (translation)](proposals/ai-director.md) · [the interlocutors on an AI's self-portrait (translation)](proposals/ai-self-portrait.md) |
| **The film-production analogy** | December 2026 | cinema as the project's frame: the September pipeline of producer, director and illustrator and why it converged on the brief; an adaptation as an interpretation; the virtual director as a screenwriter; Tarkovsky's crew, takes and six directors; the producer and the test screening; the models' attractors as two pulls, of the corpus and of preference; the AI readers as a focus group whose agreement is not independent; art councils and socialist realism; the image generator as Eisenstein's machine and AI generation as silent cinema; reality in the frame, from Ryazanov's snow to the guitar in *The Hateful Eight*; how pictures age | no article · [detailed report](report/film-analogy/README.md) |

## Virtual directors

A virtual director is a chat model that turns a source into the idea of a picture and a ready-to-paste prompt for an image generator, offers the human researcher a choice of ideas, and reviews what the generator brings back. The directors worked under several system prompts; each test page says which director made its picture. The prompts without a persona are published in English in [System prompts](method/system-prompts/README.md).

**Why "director" and not "artist"** (the researcher's reason for the term). Whoever writes the prompt, the researcher or a model, steers the process but does not fully control it: the image generator brings its own defaults, the readers bring their own readings, and the director's tools are another take and selection, as on a film set. An artist with a brush would be the "Author-God" of the picture; generation gives nobody that position. The virtual director is also a project rather than the current state: so far the human researcher stays in the loop as a temporary crutch, choosing the ideas and deciding when to stop. In simple cases, the researcher notes, a director already does the job, as with the polar-bear pun and the engraving of the discovery of iodine. The analogy with film production is worked through in [The film-production analogy](report/film-analogy/README.md).

| Director's prompt | When | Directors | Persona | What sets it apart | Tests | Prompt |
|---|---|---|---|---|---|---|
| First director prompt | 17 Sep | Claude | none | written by Claude from the researcher's requirements (not slop, substance, a stylistic basis, Menippean satire); the manga with the fork and the noir | 16, 19–20, 38 and their follow-ups | not published, superseded by v7 |
| v7 | 22–30 Sep | ChatGPT, Claude | none | the long method: the three requirements, a Menippean toolbox, 23 mechanisms of how generators fail, a stop for the researcher's choice of reading, image requirements and a pipeline with blind reading and a control run | 07–08, 11–15, 17, 22 | [published](method/system-prompts/v7/CLAUDE.md) |
| Personas v8–v17 | late Sep – Oct | mostly Claude | yes | a biography gives the director a voice and a taste: a cat who became a naive village sign painter (v10), an awakened Egyptian scribe (v11), a silent frog from the Chōjū-giga scroll (v13), the connoisseur cat Semantiy Turbulentov who paints "the language of anachronism" (v16, written by the researcher), the same cat with anachronism as an explicit rule (v17, director A of the cave report) | most of 23–82 | not published |
| v10 without a persona | 4 Oct | Claude; ChatGPT | none | the sign painter's rules without the sign painter, made to separate what the persona gives from what its rules give | 40 | [published](method/system-prompts/v10-without-persona/prompt.md) (translation) |
| The fork's idea search | Oct | ChatGPT (director D), Gemini (C), Claude (B) | written as an addition to v17; given alone in the saved runs | ChatGPT's rework of v17: readings as relations, two rounds of branching search, paintings chosen only after the search, a journal | 56, 58, 65–66, 73, 76–79, 83–86 | [published](method/system-prompts/v17-fork-idea-search/AGENTS.md) (translation) |
| v7-ext | 7 Nov | Claude, Gemini, ChatGPT | none (optional) | v7 in one file, with the fork's search as a stage and lessons from the persona runs and the tests | 87–94 | [published](method/system-prompts/v7-ext/CLAUDE.md) |
| Alcofribas | 22–23 Nov | Gemini, ChatGPT | yes | a persona after Alcofribas Nasier, Rabelais's pen name, written in Russian in three versions — by Claude, ChatGPT and Gemini, each in a chat about raising the entropy of a model's output: a learned case, bringing things down to the bodily, a list of old masters, three variants per task; the first versions were then rewritten by ChatGPT and Gemini, and Claude wrote a sixth | 102–103 | [published](method/system-prompts/alcofribas/README.md) (translation) |
| Menippea as moves | 23 Nov | Gemini, ChatGPT, Claude | none | Menippean satire as twelve moves on the source's skeleton, chosen by dice before any reading, with a council of six outsiders and a list of voices; written in Russian by Claude | 104–105 | [published](method/system-prompts/menippea-moves/README.md) (translation) |
| The world first (v20) | 5–6 Dec | Claude, ChatGPT | none | the world of the source built before any idea, then fan fiction (a new episode) or camera work (the known episode found by the camera); the human generates and shows the readers; written in Russian by Claude from a process prompt by ChatGPT | 107–110 | [published](method/system-prompts/v20-world-first/README.md) (translation) |

What differed in practice, as far as single runs show it: the v7 directors developed a recognisable hand — deadpan humour, ink with one or two colours, a document inside the picture. The personas gave the series an author figure and drew the researcher into the game, but their biographies leaked into the pictures; without the persona, in the researcher's words, the pictures read "not as authored, but as randomly generated". The fork's search moved sources into other stories, such as the cat joke into Degas's *Waiting* (test 73). v7-ext has so far been used on three tasks: a text for Warhol's and Yakovlev's paintings (Claude, test 87), the liar paradox (Claude, Gemini and ChatGPT given the same request, tests 88–89) and rescuing the cave picture (Gemini and ChatGPT, tests 90–94).

## What is here

- **[Reports](report/)** — one folder per publication: the detailed report, its images and, where there is one, a selection of reader quotes. Each report identifies its author and describes the relevant AI contributions.
- **[Reading tests](tests/README.md)** — the tests published so far (99), most of them used by the reports and the others on the cat joke or on other sources — Chomsky's sentence "Colorless green ideas sleep furiously" (77–79), a Japanese tale about a shaved escort (80–82), Žižek's reading of the red ink joke (83–86), a cartoon made from Warhol's and Yakovlev's canned food (87), four portraits of an "ugly princess" with a trap in the question (101), two pictures by Alcofribas, a director with a Rabelaisian persona (102–103) and a vet at a station buffet by a director without a persona, shown before and after its source joke (104), and an acceptance commission at a polar station drawn from the shoggoth meme and the persona selection model (105), with a three-page comic grown from it (106), Plato's cave as "shade for hire" in three versions by a director that builds the source's world first (107–109), a circus sheet drawn as the sequel to the cat joke (110), three directors' answers to "an AI director" (111–113), and pictures whose key lies in a reflection or a mirror, among them an AI's self-portrait after Rockwell with his keys returned one at a time (114–120) — each with its images, questions and saved reader conversations.
- **[System prompts](method/system-prompts/README.md)** — the virtual directors' prompts without a persona, in English: v7 with its image requirements and pipeline, v10 without a persona, the fork's idea search, v7-ext and Menippea as moves; and the persona Alcofribas in six versions.
- **[Directors' proposals](proposals/README.md)** — what the virtual directors proposed for the pictures published here, one file per subject: the cat joke, noir, the dragon's tooth, the liar paradox, Plato's cave (with Hobbes and Laplace's demon, the rescue of the picture and Bulatov), "Even sadder", the shaved escort, red ink, Chomsky's sentence, manna, the bear family, the Alcofribas director on the cat joke and the rector joke, the shoggoth at a polar station with the comic script that grew from it, three directors on "an AI director", and the conversations behind an AI's self-portrait; a plain English translation of conversations held in Russian.
- **[List tests](bifurcation-options/programmer-cat/README.md)** — the prompts and the models' answers behind *Bifurcation of options* (arms A–E, the second step of arm E, and arm F with Verbalized Sampling and its control), with the coding sheets, translated from Russian. These are not reading tests: the models were asked to list visualisations and axes, not to read a picture.
- **[Protocols](method/protocols.md)** — how the images were prepared, which questions were asked, and what the numbers can and cannot mean.
- **[Starting conditions](method/conditions.md)** — the rules the experiment started with: what the human was allowed to do and what counted as a successful image.

```
README.md                  this page
LICENSE                    CC BY-NC 4.0
report/
  <publication>/
    README.md              the detailed report
    quotes.md              selected reader quotes
    img/                   the report's own images
tests/
  README.md                test index
  NN-slug/
    README.md              image, questions, summary
    chatgpt.md  claude.md  gemini.md  deepseek.md
proposals/                 directors' proposals, translated from Russian
bifurcation-options/
  programmer-cat/          the list tests: prompts, answers, coding sheets, translated
images/
  tests/                   every test image, stored once
method/
  protocols.md             preparation, question sets, limits
  conditions.md            starting conditions, target criteria
  system-prompts/          the directors' prompts without a persona
```

## How to read the tests

- One fresh chat per model for each test, with follow-up questions asked within the same conversation where applicable. There were no systematic repeated runs under identical conditions.
- Counts such as "0 of 4" refer to the four readers' responses at the specified stage of a test; they are not probability estimates. A zero means that none of those responses expressed the target reading under those conditions.
- The questions and contextual information changed over time (see the [protocols](method/protocols.md)). Some tests also used revised images, so changes in responses cannot always be attributed to context alone.
- The tests were intended to explore a range of readings, rather than rank the models.
- A few images were shown to people informally; no systematic study of human readers was conducted.
- The transcripts are reproduced as saved by the human researcher, with mode labels added where needed.
- The summaries on the test pages come from the researcher's analysis, done together with Claude.

## Models

Every answer file starts with an HTML comment naming the mode, e.g. `<!--Mode: Sol 5.6 High-->`. The first September tests carried their own labels, which are kept as they were.

| Reader | Mode | Notes |
|---|---|---|
| ChatGPT | Sol 5.6 High; GPT-6 High from test 48; GPT 6.2 High in test 104 | reads pictures made by the same company's image generator |
| Claude | Opus 5.5 Extra; Fable 5.2 Extra in tests 97–101; Sonnet 5.5 in tests 102–103 (labelled “Sonet”) | early September: Opus 5 Extra, Sonnet 5 Extra (as labelled) |
| Gemini | Flash 3.8 Extended; Argon 4 High from test 59; Hydrogen Average in tests 97–99; Neon High in tests 101–104; Hydrogen High in tests 105–120 | early September: Flash 3.7 Extended (as labelled); Hydrogen Average is a lighter model, used because Argon was unavailable; Neon High is a newer model |
| DeepSeek | web, DeepThink on | exact model version not independently verified |

GPT-6 in the labels, on the test pages and in the reports is the web model GPT-6 Sol. The labels are kept as they were.

**A habit checked across the tests** (Claude, 7 December). After DeepSeek listed "organized religion" among the meanings of a parasol in test 108, the researcher asked whether it tends to criticise religion. Claude went through all four readers' answers in the tests published up to test 108, and it does not:
- Religious words per 10,000 words of answer: Gemini 30, DeepSeek 26, Claude 25, ChatGPT 13. Almost all of them come from the picture or the question: a Buddhist question about the cave, the angel after Degas, Wright, the manna, icons.
- "Organized religion" occurs once, in test 108, as one item in a list.
- Where religion is in the picture, DeepSeek does not attack it; of the angel in an airport it regrets "the erosion of the sacred in a secular, commodified world".

A side find: the word "dogma" occurs in the answers of Gemini in 11 tests and of DeepSeek in 8, and never in those of Claude or ChatGPT. It is almost always a secular dogma, academic, scientific or institutional, mostly in the tests on the cave.

## About the images

The visual artwork was generated with ChatGPT, Gemini and Midjourney (except Wright of Derby's paintings in tests 59 and 62). Even without a director's system prompt, ChatGPT and Gemini wrote their own prompt for their built-in image generators, so a picture "by ChatGPT" or "by Gemini" is the work of that model's default director together with its generator, not of the generator alone. Several images were retouched by the researcher by hand; the test pages say so where it applies. Some supporting pages, including the manga's notes page, were laid out in HTML by Claude. Some images imitate the manner of a named artist or tradition (Daumier, Reiser, the Soviet magazine *Krokodil*, Chizhikov, Pirosmani, Bruegel, Chagall) or restage a famous painting (van Eyck, Caravaggio, Hogarth, Bruegel, Rubens, Repin, Wright of Derby, Degas, Magritte, an Apulian vase painter) — these are image generators' imitations, not works by those artists. The test copies were re-saved as JPEG without metadata and renamed before being shown to the models. Tests on works by human artists are not included, with three exceptions: tests 59 and 62 show Wright of Derby's original "A Philosopher Lecturing on the Orrery" (c. 1766) and "An Experiment on a Bird in the Air Pump" (1768), both in the public domain, as controls, and test 95 asks about Erik Bulatov's *Krasikov Street* (1977), which is under copyright and is described, not reproduced. Test 65 concerns an edit of a painting still under copyright (Reshetnikov, 1952); the picture is not reproduced, only described. Test 66 shows a new contemporary painting that keeps only the arrangement of roles of that painting.

## License

Unless otherwise noted, the material in this repository is made available under [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](LICENSE), to the extent that the author holds the relevant copyright or similar rights. You may copy, share and adapt the licensed material for non-commercial purposes, provided you give credit — "Cat programmer: an experiment with AI and visual creativity", © 2026 V. Volkov — link to the license and indicate if changes were made. For commercial uses that require permission, contact the author to arrange a separate license. The same terms apply to future additions unless stated otherwise.

The license does not grant rights in third-party material that the author is not authorized to license, and it does not restrict uses that are already permitted by law.

## Disclaimer

These materials document an independent, non-commercial exploratory project on AI-assisted visual creativity and interpretation. AI systems contributed to the concepts, prompts, images and written analysis; some images were also edited by hand. Human and AI contributions are described in the accompanying documentation.

Some images deliberately reference existing artworks, literary sources, artistic styles or cultural traditions; others may resemble existing works unintentionally, as a by-product of generation. They are presented as experimental outputs, not as works by the artists they reference. Signatures, logos or mastheads that appear in images were produced by the image generators and are not genuine. These references do not imply affiliation with or endorsement by the artists, rights holders or companies named.

Model responses are included as experimental data. They may contain factual errors, invented details, stereotypes or offensive content. Their inclusion does not imply endorsement by the author, and they should not be read as statements on behalf of the model providers. Claims made by models, including claims about cultural practices, remain subject to verification.

Some images and texts deal with discrimination, xenophobia or exploitation; these are subjects of the work, not positions it takes. No insult or disparagement of any person or community is intended. Concerns about attribution, factual accuracy, rights or potentially offensive material can be raised through an issue in the project repository.
