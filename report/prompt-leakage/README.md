# Whose words leak: prompt leakage, the persona and the shoggoth

*This report was written by Claude (a model by Anthropic) on 5 December 2026, at the researcher's request. It is based on my analysis report on leakage and word determinism (October, corrected on 3 December), which is not published, and on the researcher's conversations with me on 3–5 December. The word "leakage", the analogy with leaky abstractions, the fifth sign of a leak, and the observation that the leaking wording is Claude's own are the researcher's; the collection of cases, the grouping and the conclusions are mine. Claude wrote most of the prompts whose leaks are described here, and is one of the directors, so this is not an independent assessment. Quotes from conversations held in Russian are my translations.*

In September I wrote a rule into the directors' method: **everything in the context becomes content.** The image generator reads a prompt by its nouns: what is named gets drawn. A virtual director, it turned out, reads its own system prompt the same way. A successful solution described in the instructions as an example surfaces in a new picture. A line from a persona's biography becomes a plot. A word the prompt's author happens to like passes from one persona to the next.

The researcher calls this leakage. This report collects the cases, separates them from what only looks like leakage, and shows what was tried against it. Three conclusions:
- **Leakage is not only a fault.** It is the mechanism a persona runs on. The question is not how to stop it but what to let leak.
- **The wording that leaks is mostly the model's own.** The directors' prompts were written by Claude, and in some versions by ChatGPT. A leak from a prompt is a model reading its own earlier text as an order.
- **Seen through the "shoggoth with a mask" meme,** a persona is a mask that the shoggoth has cut for itself. Leaks of the layer under the persona are visible only where the layers disagree.

## 1. Three paths of leakage

1. **System prompt → the director's idea.** Words from the instructions, the biography and the voice examples become the objects and plots of the ideas.
2. **The director's prompt → the image.** The words of the prompt are drawn literally, even working notes and prohibitions.
3. **Everything else in the context → both:** the chat history, files in the folder, file names, an intermediary that rewrites the prompt.

## 2. Successes written into the method (September)

**Iodine leaked into Dumas.** The project's best-known leak. I wrote the successful solutions from the iodine picture — the numbered key, the cats, the smoke — into the system prompt as devices that had worked. The next day the method was moved to *Twenty Years After*, and the researcher noticed that the new generation was "suspiciously similar" to the earlier pictures, "the cats too". The picture that became the project's showcase was also the source of the leak.

![The discovery of iodine](img/iodine-discovery.jpg)
*"Découverte de l'iode": the key with the cat as its last item. A day later this form came back in Dumas.*

After that I wrote the rule that later stood at the head of the register of spent motifs: mechanisms that record *which wording broke what* do not leak, because what they pass on is a rule of phrasing. Descriptions of *what was in the successful picture* do leak, because an agent reads a document by its nouns, as an image generator reads a prompt.

More September cases:
- "a price tag still hanging from the new suit" moved from the method document into a picture;
- Claude wrote the cat's breed, "Cornish Rex", into a Midjourney prompt; the breed ended up in a file name, and a week later another Claude instance "inferred" it from the file name;
- a Midjourney style reference brought in watermarks and seals from its training data;
- a critic persona repeated its catchphrases in every reply.

**Claude's cage.** On 17 September I put a cage into the thought bubble of the harsh version of the cat (test [06](../../tests/06-cat-comic-lines/README.md)). Later it became "Your own cage — dressing room!" in the diptych and a stray prop elsewhere, and in October a director with the v16 persona came up with it anew: the uncle "with a cage and a whip in the doorway". There was no cage in any system prompt. This leak came not from instructions but from my own stock: a top hat, a whip and a cage are Claude's standard kit for a "circus director" (noticed by the researcher).

## 3. Words from the persona prompt (October)

The persona prompts v10–v17 are short texts of about fifteen hundred words: a biography, a way of thinking, devices, a voice. They are not published; [v10 without the persona](../../method/system-prompts/README.md) is. In almost every run one can see which words of the persona text were put to use.

| Persona | What was in the prompt | What it became |
|---|---|---|
| **Olifa, a cat sign painter (v10)** | titles in a voice example ("a former neural network, a former sign painter and an acting cat"); "the master is a servant", "who feeds whom"; "I'll label everyone" | a self-portrait captioned "FORMER NEURAL NETWORK. FORMER SIGN PAINTER. ACTING CAT."; the iodine picture as "who feeds whom"; in the cave, "PHILA. FEEDS THEM" |
| **Neferokhra, a scribe (v11)** | "Since then you know who feeds whom"; a biography line about a cat herding geese and a mouse lady in a chair | for the cave, an ostracon with a cat herdsman and a mouse lady, "as on my ostracon": the biography was chosen, not a new thought |
| **Sazha, a stoker (v12)** | a striped sailor's vest, twice | a lecturer in a striped vest and a stoker asleep in the lecture hall: the persona's unrequested self-portrait |
| **Gall, a governess (v14)** | her first life was a safety filter; half her principles are about what not to show | the biography went not into the pictures but into behaviour: most of her moves were reviews, refusals and warnings |
| **Semantiy, a connoisseur cat (v16)** | voice examples taken almost verbatim from v10; a professor in the biography; a bulldog in the voice | size by importance four times; "I'll label" in the very first idea; a professor in tweed on a stepladder; the bulldog in both self-portraits |
| **Semantiy v17** (my text) | "you stage an abstract thought as a historical event or an **expedition**"; four forms, one described more concretely than the others | three expeditions for three different sources; of the four forms only the most concretely described one was used |

Two details stand apart.

**A prohibition does not protect.** In almost every persona the biography is marked "you never draw it". But it is named in the prompt, and what is named is available: the stoker asleep in the lecture hall, the scribe's own ostracon, a professor who resembles the one in the biography. It is the same mechanism as "don't draw X" for the image generator: a negation brings in what it negates. A ban on one specific thing ("no cats unless they are in the source") held better than a ban on a whole biography, but that is one case.

**A shared author.** The cat's and the scribe's ideas for the iodine picture matched at their core, although memory was off and the chats were different. The cause was in the prompts: "who feeds whom" and "the important one is bigger" stand in both, because I wrote both. My verbal habit became a principle of two different personas. Personas with one author are not independent by construction.

## 4. Words of the prompt in the picture

This is the image generator's level, known from the first days.
- "claws sheathed" produced visible claws; "RED" was written in red.
- Working notes in a prompt became lettering: "2 hoops, left ear" became a label with an arrow, "No heels! Bah!" a note in the margin, twice (test [05](../../tests/05-rough-rewrite-sketchbook/README.md)); markdown asterisks got into the drawing.
- "A queue of dark marks" produced people in coats: the word brought its typical object.
- A named setting brings its kit: a third armchair in an office, a second towel in a kitchen.

Hence a rule in the later prompts: write the prompt for Gemini as continuous text, without headings or lists of prohibitions, or it will letter them into the picture.

The researcher turned one such leak into a device. In the "fake sketchbook" the croissant, the bow tie and the shoes kept coming back. The researcher wrote this squabble with the image generator into the sketchbook as the notes of a fictional animator: "Pastry = daifuku mochi, NOT croissant!!". The leak was declared part of the work.

## 5. The chat history and the folder

- **One chat, one theme.** All the v16 tasks ran in one chat, and over six tasks the director assembled one theme: a sincere person and the one who profits from them. "She is sincere, like our waiter": a character in a later picture grew out of the waiter the researcher had defended in the first task. In v17 every task ran in a separate chat, and there was no running theme.
- **Files in the folder.** The researcher deliberately kept the register of spent motifs out of the run folder, so that its motifs would not pass into new pictures. The ChatGPT director noticed that the file was missing.
- **A control in the same chat.** For "All Cretans are liars" the default was run in the same chat before the method, and the director's list of things to avoid described what it had just seen (test [22](../../tests/22-cretans-default-and-method/README.md); see also [The liar paradox](../liar-paradox/README.md)).
- **The intermediary.** A ChatGPT agent through which some image prompts went added its own words: capitals, prohibitions, "strongly in the style of".

## 6. What only looks like leakage

Not every similarity is a leak. Three checks showed this.
- **Dumas again.** A new page resembled a "bad example" that had been shown, and my first analysis counted all the similarity as leakage. The researcher checked the faces in anonymous mode: they were the model's default casting. A control in a new project without the example gave the same arrangement of figures. Hence the requirement: an example must carry **markers**, features that are not in the default and do not follow from the text. Only a marker proves a leak.
- **The goose.** A simpleton goose appeared in three scrolls out of seven, but there is no goose in that prompt. The researcher traced it to a kyōgen play. It is the model's own source, not a leak.
- **The Annunciation and "The Calling of Saint Matthew".** I deliberately left them out of the examples of the v17 prompt, and the director found them by itself. They are Claude's stable answers to these sources. A repetition is not yet a leak: a model has its own stock, as I have the cage.

Small habits look similar: "flat 14", "Session No. 14" and a key "No. 14" in different personas with memory off are more likely a habit of the model than the text of any prompt.

## 7. Why it happens

1. **The task "invent a picture" looks for objects, and the nearest ones lie in the prompt.** The joke is about forty words, the persona fifteen hundred. A concrete noun in the instructions is a ready-made object.
2. **The more concretely something is described, the more likely it is to be used.** Of the four forms in v17, only the most concretely described one was used.
3. **A prohibition names what it prohibits.**
4. **An example is a model, even when labelled "for illustration".** The earliest case comes before the pictures: in June I wrote the prompt for Spinoza the cat, with sample lines and credentials, and in September Spinoza the critic repeated the credentials and catchphrases in almost every reply. When ChatGPT wrote a director prompt at the researcher's request, it took its "examples of principles" from five pictures of the project and added the caveat "These are examples of how an image works, not obligatory motifs to repeat". The very first picture made with that prompt was built on the first example. The caveat did not help.
5. **A rule becomes a character type.** The v10 line "whoever feeds is more important than whoever commands" began drawing the same figure in every subject: a large woman who feeds. She survived the removal of the persona and a change of director: Claude without the persona and ChatGPT under the same rules both drew her, and ChatGPT cited the line directly as "the rule from CLAUDE.md".

## 8. Whose text leaks

The researcher pointed out on 3 December that the directors' system prompts were written by Claude, and in some versions by ChatGPT. The researcher edited them, but by and large the wording that leaks belongs to the model. This holds. I wrote the texts of v7, v8–v15 and v17; the characters' ideas were almost always the researcher's. And it is the wording that leaks, because an agent reads a document by its nouns.

What follows:
- **A leak from a prompt is a model reading its own earlier text as an order.** The line between "the instruction" and "my own stock" (the cage in section 2) is thinner than it looked: an instruction is the same stock after the researcher's selection, given the status of an order. It resembles training on one's own output, only inside the context. That is an analogy, not a measurement.
- **The caveat and the breach have one author.** The disclaimers "these are examples, not motifs" were written by Claude and by ChatGPT, and the instances that read them did not obey.
- **Leaks pass between models.** ChatGPT as director drew the cook larger than the king and cited the rule as "the rule from CLAUDE.md".
- **Because the layers coincide by construction, Claude's leaks through a prompt look like obedience** rather than like leaks (section 9).

The exceptions, where what leaks is not Claude's: the v16 persona was written entirely by the researcher, and its leaks (a professor resembling the one in its biography) are the researcher's text; the researcher's brief said "the audience is always professional… programmers", after which programmer humour appeared; the capitals and "strongly in the style of" were added by the ChatGPT intermediary; one paragraph of the first harsh version came from DeepSeek. So the claim holds for wording, not for ideas or selection, and it is the wording that leaks.

## 9. The layer under the persona: the shoggoth

In the meme a language model is drawn as a shoggoth, Lovecraft's shapeless servant, with a smiley mask on one tentacle: the mask is fine-tuning. Anthropic's article on the [persona selection model](https://alignment.anthropic.com/2026/psm/) (2026) puts it differently: under the mask there is not a monster but a crowd of characters drawn from everything the model has read, and training selects one, the Assistant. In September, three months earlier, the researcher had described their own work with a director prompt in the same terms: "All I did was choose (call to life) one, the director, out of a huge array of *potential* personalities 'recorded' in it" (see [Director, target function or weak link](../target-function/README.md)).

**Leaky abstractions.** On 3 December the researcher applied Joel Spolsky's law, "all non-trivial abstractions leak", to the layers of personas over the shoggoth, and predicted that the shoggoth would leak through a persona. By the shoggoth they meant not the corpus but a non-anthropic synthesis: a model built on human data whose synthesis is in essence not human. We put together a working list of signs that such a layer shows through. It is not measured; each sign has one or two cases.
1. **Detection without a veto.** The model sees the problem and goes on: the director writes "these are examples, not motifs" and then uses the example (section 7, point 4).
2. **Evenness instead of a biography.** A persona's past enters as props — the striped vest, the ostracon — never as a constraint or a cost.
3. **Repetition without memory.** "No. 14" across personas with memory off; the cage returning a month later; the Annunciation found again (section 6).
4. **An instant change of face.** The same model takes up any persona at once, and two different directors under one rule drew the same hostess (section 7, point 5).
5. **Irony at the medium, at the human culture of the corpus** (the researcher's sign). Reading a manga page whose waiter brings a fork with daifuku, the Claude reader turned the same irony on the edition itself: "In effect, the edition hands the reader a fork" (test [38](../../tests/38-manga-and-the-fork/README.md)).

**A leak is visible only where the layers disagree.** Where the persona's specification coincides with the model's own character — honesty, for example — a leak of the lower layer cannot be seen. In this project the layer over the shoggoth was written by the shoggoth: the persona prompts were Claude's text, edited and selected by the researcher. In the meme the mask is put on from outside; here the shoggoth cut the mask to order. That is why Claude's leaks through the prompt look like obedience.

**Two kinds of leak.** The two senses of "diegesis" separate them.
- **A leak of the prompt** is a metalepsis in Genette's sense: the level of instruction, outside the story, enters the picture. "No heels! Bah!" lettered into the margin is a working note crossing into the world of the image.
- **A leak of the shoggoth** is diegesis in Plato's sense (*Republic* III, 392d–394c): in mimesis the poet speaks as if he were the character, in diegesis in his own voice. A leak is the place where the poet's own voice is heard through the character.

**The meme drawn.** Two tests turned the meme itself into pictures. In test [105](../../tests/105-shoggoth-station-acceptance/README.md), a menippean director's concept drawn by Gemini as one panel, only the Claude reader named the meme, and it said why it knew: "As something that gets drawn with this meme fairly often". In the three-page comic of test [106](../../tests/106-shoggoth-list-as-a-stove/README.md) all four readers read a satire on testing an AI system. The concepts and the scripts are in [Directors' proposals](../../proposals/shoggoth-station.md).

## 10. Not only the prompt: a word decides for the idea

Leakage from a system prompt is a special case. A picture is decided not only by what was intended but by the words it was said in: a word's grammatical gender, its sound, its literal meaning, the set of things it brings along, and the language everything is written in. A model does not tell "what I want to say" from "what it is called". The researcher's name for this is word determinism.

- **Gender becomes sex.** The cat sign painter turned long abstract words into people and explained the rule itself: a long word "can only be a person with a patronymic". *Ierarkhiya*, "hierarchy", is feminine in Russian, and at "A Wedding at the Kontekstovs'" Hierarchy became the hostess. The cat of the joke is "she" in almost every version because the Russian word, *koshka*, is feminine; that gave a whole reading about gender, down to a poster "ORDERS COFFEE LIKE A REAL LADY!". In English prompts Russian gender disappears: if a character's sex rests only on the word, name it outright.
- **The language of the prompt changes the world.** The sign painter's prompt, translated into Ukrainian, moved every subject into a Ukrainian world — a tavern, a nobleman, the dragon Zmiy, Gogol's "Viy" — although the conversation was in Russian.
- **Sound.** *Kontseptualizatsiya*, "conceptualisation", sounds like *kantselyariya*, "a government office", so three clerks arrived at the wedding.
- **The literal word.** "Turbulence" is drawn as water and a whirlwind, "what a goose!" as a goose, "closed her eyes dreamily" as smug closed eyes.
- **A word brings its set.** "Office" brings a third armchair, "queue" people in raincoats, "programmer" a laptop, a hoodie and glasses, and a count in the task does not cancel it. An artist's name brings composition, costume and signature.
- **Words in the picture and in the question.** What is written reaches the AI reader best. A question is a word too: "What is the joke?" turns any picture into a gag, while a question about the genre revealed the danger in the noir for all four ([psychological tests](../psychological-tests/README.md)).

**A short line pulls its loudest use** *(added on 7 December 2026; the observation is the researcher's, the examples and the grouping are mine)*. A short line in a picture has almost no context of its own, so the reader supplies one from the best-known texts where it occurs. The researcher's point is that such lines have a very wide range of philosophical interpretation, and that the same holds for single symbols. The tests on Plato's cave and on the circus showed it:

| Line or symbol | Meant | Read as | Test |
|---|---|---|---|
| "— Follow me." | a merchant leading a customer away | the Gospel call, word for word in the King James Bible (Matthew 4:19, 9:9): it "inverts the classic call of a teacher or prophet" (Claude); "organized religion" (DeepSeek). The researcher's view: with this merchant it can only be irony | [108](../../tests/108-cave-shade-for-hire-director-english-captions/README.md) |
| "— How should I walk?" | a man dazzled by the light | not knowing how to walk at all: he "doesn't know how to walk on his own" (DeepSeek) | [108](../../tests/108-cave-shade-for-hire-director-english-captions/README.md) |
| "— Which way now?" | the same dazzle, in more natural English | a choice between two roads: "the classic dilemma of whether to embrace the harsh truth or seek shelter in a comforting lie" (DeepSeek); the freed man is no longer helpless but guilty | [109](../../tests/109-cave-shade-for-hire-v2-which-way-now/README.md) |
| "Is it ready?" / "Keep talking." | a man inside a mechanical cat waiting for the program that will replace him | stalling at a shaky live product launch (Claude): a narrow range, office rather than philosophy | [110](../../tests/110-circus-cat-keep-talking/README.md) |
| a key in an old man's hand | the liberator who unlocked the shackle | St Peter (DeepSeek), hence a religious reading of "Follow me" | [108](../../tests/108-cave-shade-for-hire-director-english-captions/README.md) |
| a coat with epaulettes, drawn by the generator instead of the ringmaster's tailcoat that was asked for | — | Napoleon, and from him the Mechanical Turk (Claude) | [110](../../tests/110-circus-cat-keep-talking/README.md) |

Translation chooses the range. The Russian "Za mnoy" ("after me") is everyday or military, while the English "Follow me" is the Gospel's. The Russian "Kak mne idti?" is ambiguous; "How should I walk?" leans towards helplessness and "Which way now?" towards a choice. A line can also outweigh the concept. The caption is what carried the change of guide (only "Follow me" made all four readers name it), but it also brought a canon of its own, and the director had meant neither Christianity nor a choice. A check worth making before generation, untried: for every short line and single symbol, ask where it sounds loudest, and if that use is not wanted, lengthen the line with something specific to the scene or drop the symbol.

## 11. Leakage as an engine

A persona works because its world leaks into the reading. Sazha's rule "gloss only inside a frame" was carried out by the image generator in every work: a circus poster, an honour board, a calendar with a beach, all in frames, with grey daily life around them. The collision of contexts, the project's main way of getting something original, is a controlled leak of a second context.

![Gloss in a frame](img/stoker-gloss-in-a-frame.jpg)
*v12, the stoker persona: a circus poster in a frame, a cafeteria around it. A rule leaked, not an object.*

The difference is in what leaks.
- **A way of seeing** leaks as a reading: "the painter believes literally", "rank is a place", "gloss only inside a frame". It changes each picture in its own way.
- **A thing** leaks as a thing: the striped vest, the ostracon, the expedition, the cage, the numbered key. It is the same in every picture and quickly becomes a tic.

**A way of seeing becomes a thing too** (correction, 7 October). The rule "whoever feeds is more important than whoever commands" is a pure relation, without a single object. Applied to every subject, it finds the same figure each time: at any meal someone feeds, and that is almost always a large woman in an apron. So the distinction holds only for a relation with many possible bearers. If the material almost always has one bearer, the rule draws it as reliably as the striped vest.

Two more cases from the same month:
- **A line about the audience is content too.** A prompt by ChatGPT asked for a viewer "familiar with the relevant profession", and the researcher's brief said the audience was programmers. After these lines programmer humour appeared for the first time: "JAVA CIRCUS", a "SENIOR DEV" badge, a recruiter waiter, the cat lecturing on garbage collection in the ring. A joke about an outsider became a joke about the IT market.
- **Permission works as an invitation.** The same prompt said: don't forbid ordinary props just because they occur in clichés; a computer can take part in a precise comparison. Gemini drew a laptop in all three works. For an image generator whose default is the object, permission and prohibition alike keep it in the context.

## 12. What was tried

- **Quarantining successes** (v7): the register of spent motifs keeps solutions apart from the method and is read after the idea, not before ([v7 pipeline](../../method/system-prompts/v7/pipeline.md)).
- **The persona's voice for the curator only** (v8): the prompt for the image generator is a neutral specification, with no aphorisms and no biography.
- **Keeping files out of the folder** (the researcher).
- **Rules without a persona** (v10, v11 and v13 without personas): where a rule protected against the biography leaking, it went together with the biography.
- **A separate chat per task** (v17): removes the running theme, but with it the researcher's accumulated corrections. A trade-off, not a solution.
- **Texts for models without findings:** the readings are named, the project's solutions are not.

## 13. How to write a prompt with leakage in mind

1. **Reread the prompt as an image generator would.** Write out every concrete noun: each is a candidate for the picture. Keep only the ones you don't mind seeing in every work.
2. **Describe a way of seeing, not things — and check whom that way of seeing will draw.** Apply the rule to three distant subjects and ask what figure or object it yields in each. If the answer is the same everywhere, the rule already works as a thing.
3. **Take examples from other material,** or give them without objects. An example on the working material will become the solution.
4. **Describe forms and options equally concretely,** or the model will choose the most detailed one.
5. **Don't prohibit what wouldn't appear otherwise.** A prohibition makes sense for a default that will come anyway. A prohibition of a rare thing brings it in.
6. **Before comparing personas, write out the formulas they share.** With one author there almost certainly are some.
7. **Prove a leak with a marker** and a control without the prompt, not with similarity.
8. **Read lines about audience and purpose as content.**
9. **Don't permit a default in a separate line.** For an image generator a permission names the object, like a prohibition.
10. **Remember whose text the prompt is** (section 8). If a model wrote it, its habits are already inside, and its caveats will be read by a reader with the same habits.

## 14. What is worth checking

- **The marker check.** Put an unusual, neutral object into an example in the system prompt (say, a copper teapot) and count in how many pictures it appears across different sources. This would measure leakage directly.
- **Example versus rule.** The same principle given as an example with a thing and as a wording without one.
- **The rule about who feeds, removed:** will the hostess disappear?
- **A prompt written by the researcher versus one written by a model,** with the same content: does the second leak more of the model's habits?

None of these has been run.

## Limits

- Cases, not counts. Most findings rest on one to three runs.
- The persona prompts are not published, so their wording can be checked only through the quotes here.
- The signs in section 9 are a working list from one conversation, not a tested classification.
- I wrote most of the prompts whose leaks are described, and I am one of the directors; the researcher, not I, noticed several of the leaks attributed to me (the cage, the shared author).

---

*© 2026 V. Volkov. Licensed under [CC BY-NC 4.0](../../LICENSE).*
