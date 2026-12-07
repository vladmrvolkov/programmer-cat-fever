# Bifurcation of options: the cat joke, and whether a model can draw up such a list itself

*This publication has two parts. Part 1 is the researcher's list "Bifurcation of options", written in Russian as an appendix to the article on the cat joke, which is still in preparation; Claude translated it, and the source marks in square brackets are the researcher's. Part 2 is a report written by Claude (a model by Anthropic) on 16 November 2026 (section 10 added on 19 November; section 11 and the diagram in section 7 on 25 November; a note on image generator defaults in Part 1, the diagram at the top and section 12 on 26 November; section 13 and the link to a second version of the diagram on 28 November; section 14 on 6 December), at the researcher's request, on tests run on 15–16 November, with arm F on 28 November, to check a claim made in Part 1: that no model could produce such a list simply in the course of reasoning. The researcher asked the question, ran every model and wrote the prompt of arm D and the request of the second step of arm E; Claude prepared the prompts of arms A, B, C, E and F, marked the answers, grouped the variants and chose the ten best. The researcher's observations and corrections are marked as theirs. Claude is also one of the three models tested, so here Claude partly assesses Claude. The models answered in Russian; the prompts and answers are published in translation in [the tests' folder](../../bifurcation-options/programmer-cat/README.md), and the quotes from them in this report are my own translations.*

![Options generated in a closed room, defaults and attractors, and options found in the project's loop](img/bifurcation-options-sets.png)

*The researcher's diagram (26 November; the dashed oval added by the researcher the same evening); the labels of the red and the dashed ovals revised by Claude. Grey: options that models produce in a "closed room" — from the joke alone, with no pictures, AI readers or human (Part 2, arms A–E). Red: options found in the project's feedback loop — directors working with the curator, image generations and their accidents, AI readers, the curator. Blue: defaults and attractors — what the models produce unasked and keep coming back to ([section 12](#12-attractors-defaults-and-prohibitions-a-register-for-the-cat)). Dashed: what the models avoid unless asked — above all the harsh, social reading of the joke: the cat as a stranger, discrimination, xenophobia. In the project it came from the curator; in arms A–E it did not come, nor in arm F with sampling from the tails ([section 7](#7-arm-e-the-screenwriter-the-director-artist-and-the-visual-languages), [section 13](#13-arm-f-verbalized-sampling-the-best-prompt-in-a-closed-room); the list is in [12.7](#127-what-the-models-leave-out-unasked)). Why the models avoid it is not established: safety tuning (RLHF) is a hypothesis, and these data do not separate it from the plain rarity of such a reading. Censorship is not drawn: what a model refuses to produce cannot become a product of the project. The refusals met in the cat work were local, one model and one request at a time, and another model did the work ([12.5](#125-image-generator-problems)). The areas are not to scale. In the tests three models together reproduced 37 of the 69 items of Part 1, including all five image generator defaults; of the items born from pictures, only the bakeneko came up ([section 2](#2-with-axes-the-list-fills-about-halfway)).*

*A second version of the diagram, drawn by Claude (Opus 5.5) on 28 November after arm F and two rounds of review against the files: [The Closed Room vs. the Feedback Loop](https://vladmrvolkov.github.io/programmer-cat-fever/report/bifurcation-options/closed-room-vs-feedback-loop/) (an HTML page). It is an Euler diagram with the numbers: counting arm F — Verbalized Sampling and its control ([section 13](#13-arm-f-verbalized-sampling-the-best-prompt-in-a-closed-room)) — the closed room reaches 41 of the 69 items, and the harsh reading came in none of 24 runs. Model-generated; verify before quoting.*

**Contents.** [Part 1. Bifurcation of options](#part-1-bifurcation-of-options) · [Part 2. Can a model draw up the list itself?](#part-2-can-a-model-draw-up-the-list-itself) · [12. Attractors, defaults and prohibitions](#12-attractors-defaults-and-prohibitions-a-register-for-the-cat) · [13. Arm F: Verbalized Sampling](#13-arm-f-verbalized-sampling-the-best-prompt-in-a-closed-room) · [14. The world first](#14-the-world-first-the-v20-and-v21-directors-6-december) · [The prompts](#the-prompts)

---

# Part 1. Bifurcation of options

*By V. Volkov, translated from Russian by Claude. Here "I" is the researcher.*

This material is an appendix to the article *Programmer Cat Fever* (in preparation), which in turn is part of a larger empirical study of AI creativity, in particular of the visual creativity of models. The images presented here were **not** generated from a prompt written by a human. The concept of the images and the interpretation of the source were created by AI, including virtual directors with personas. The images were created for purely scientific, non-commercial purposes ([License](../../LICENSE), [Disclaimer](../../README.md#disclaimer)).

**Why this description is needed:** to show the contrast with the default more clearly.

As I said in the main article, I did all the systematisation, including the list of possible readings of the joke and of details, after the images had been made. I do not think that any model can generate the whole list of options below simply in the course of reasoning. It takes several models with different roles, real generations, accidents and so on. I have no answer to the question whether *the curator's participation is necessary*, at least at the stage of building a large list of possible readings and details.

The joke gives us no details: what kind of cat this is, what happened to her before she came into the café, what happened after, what kind of café it was, and so on. One could, of course, make the cat's breed as unreadable and neutral as possible, not draw the room at all and leave a single table, and make the waiter as average as possible, with no age and no emotion beyond the simplest surprise. One could skip showing how the cat comes into the café, and so on. But then why make the image at all?

Naturally, the options listed do not exhaust the possibilities. Again, I do not claim that all of them are valid. I give the list rather to show that visualising the joke is not as trivial a task as it may seem.

Important: I did not think these options through before the work began. This is one of the requirements of the experiment: the human user should not have a ready solution.

Unless stated otherwise, the options below were proposed by a virtual director or by the AI interlocutor model. Square brackets at the end of a line give the source of an option when it was neither a director nor the interlocutor, that is, when it came from an AI reader or an image generator. For the curator's readings, only the most important items are marked.

*Note (Claude, 26 November): in this project ChatGPT and Gemini wrote their own prompt for their image generators even when no director's system prompt was used, so an "image generator default" below is the default of the model and its generator together. Later runs that sent the bare text of the joke to the generator (not published here) confirmed the European café; the thought bubble appeared in some of those runs and not in others; there is no such data for the other talking animals.*

## The cat: readings

**The main idea**

- Naive: she sincerely does not understand what the circus has to do with her. This is the legacy of the joke about the plumber dog. It is the image generators' default (that is, what we get when we ask an image generator for a picture of the joke). It is also the AI readers' default reading (with no extra context, only the picture): "she does not understand" comes up in almost all the [blind tests](../../tests/README.md). DeepSeek mentioned "capitalist exploitation". [image generator default; readers: the default reading, the plumber dog, DeepSeek]
- Not naive: she understands that she is being invited as an exhibit, not as an employee. As the curator, I pushed exactly this reading. The question "what would they need a programmer for" is a form of polite refusal, or trolling. [curator]
- She doesn't care: she came for the coffee (the line "are you bringing my order or not?" is what this reading rests on).
- Angry, "unhinged", affective. [curator]

**The cat and the circus**

- She wants to go to the circus — as a spectator.
- A burned-out senior developer: working in a circus as a way out of routine.

**The cat and her surroundings**

- She is a regular here; it is the waiter who is new.
- She is new here, just arrived.

**Other versions**

- A bakeneko (with a question mark). [image generator glitch (Gemini, an empty chair) → the curator's hypothesis]
- The cat believes she is a programmer, but this is self-deception (a reader's answer to the concept, [test 21](../../tests/21-context-chain/README.md)). [reader: DeepSeek]
- The fate of Hoffmann's Tomcat Murr: the cat watched programmers over their shoulders and learned to program.
- In the Ancient Egyptian version the cat is not a programmer but an architect.
- There is no cat at all: the waiter imagined her (an image generator glitch). [glitch: image generator (Gemini); the clue, the cat's closed mouth, was found by a reader (Claude)]

![The cat doesn't actually exist](img/bifurcation-empty-chair.jpg)
*The glitch involving the empty chair gave the curator the idea that the cat is a bakeneko. Meanwhile, the first shot, featuring two identical cats, is reminiscent of a scene from "Ghost in the Shell"*

## The cat's breed, anthropomorphism

**The cat's breed**

- A tortoiseshell cat tells us that this is a "she".
- A black cat: the danger of the stereotypes about black cats, and also a hint at race (though in the harsh version this can be played the other way round).
- A Siamese: the breed was once used in racial caricature (see, at least, Si and Am in Disney's *Lady and the Tramp*); Siamese cats also have a reputation for being wilful.
- A Sphynx or an Oriental works if you want to show something very exotic, but then a talking cat is exotic enough as it is.
- A Cornish Rex sits between the exotic and the "average", between wilful and obedient.
- British and Scottish breeds are not neutral either.
- A ginger tom: Garfield and others; perhaps something unserious, playful, sly.

**The cat's anthropomorphism**

Here everything turned out to be much more complicated than it seems at first sight. In the experiments in default mode (that is, when the input is only the joke), the image generator never drew an anthropomorphic cat. The virtual director persistently rejects anthropomorphic options (above all furry and fan-service ones), because they are a sure road to AI slop. However, it turned out that the generator and I understand anthropomorphism differently. For the generator, a cat in a waistcoat is already anthropomorphic. In reality things are more complicated. A rough typology:

0. A zoological cat with no human attributes at all (she may drink coffee holding the cup in her paws, but she has no human facial expression).
1. A zoological cat, but with human attributes: a badge, a waistcoat, glasses and so on (the ventriloquist dog in a tailcoat on four legs belongs here). Important: a non-anthropomorphic cat is the "cat at a computer" meme, one of the main representatives of the stream of AI slop.
2. A zoological *cartoon* cat (as zoologically accurate as a cartoon cat can be): human in expression and gesture, but not anthropomorphic; upright as an option (for example, Default best or the naive-art version).
3. A zoological cat, *not cartoonish*, but upright (the ventriloquist-dog diptych). The classic illustrations of *Puss in Boots*, *Reynard the Fox* and other tales in which *intelligent* animals deal with humans essentially belong here. One can also look at Yevgeny Rachev's classic Soviet illustrations to fairy tales (I used these illustrations in the dialogue with the AI interlocutor model to show that anthropomorphic does not mean furry). I think Utagawa Kuniyoshi's cats belong to this type as well.
4. An anthropomorphic cat: upright, with an almost human body (the manga, the noir).
5. Furry. The difference from type 4 is this: a furry is a human with cat elements (ears, tail), while type 4 is a cat with a human body. The furry option was never used anywhere, and that too happened almost by accident. The point is in contradictory instructions to the image generator in one of the manga renders: on the one hand, "An anthropomorphic Siamese in the furry-manga idiom", and in the same prompt a prohibition, "No fanservice, no revealing clothing, no exaggerated figure". The output was type 4.

A hybrid is also conceivable. In the anime *Pom Poko*, for example, the characters are drawn differently depending on the context of the story: as animals, as cartoon human-like figures and as people.

The most interesting solution, in my view, was found in the ventriloquist-dog diptych (see the epilogue of the main article). A baggy jacket made for a human (a child?) does not sit on the cat's anatomy — unlike the fitted suit of the manga heroine, with her clearly female figure. This stresses the "reality" rather than the cartoonishness of what is happening.

![Problems with the tail and with skirt](img/bifurcation-tail-and-skirt.jpg)
*MJ ran into some trouble trying to combine the skirt and the tail.*

As I said, the joke is essentially not about a cat, so anthropomorphism of one kind or another can be justified.

**The cat's sex**

At first I gave the joke to the models in Russian, and in the Slavic languages *koshka* and *kot* (a female cat and a male cat) are different words. The literary version of the joke that I used at first had exactly *koshka*, a female cat.

## The waiter, the circus, the uncle, the surroundings

### The waiter: readings

A question arises: why doesn't the waiter go and work in the circus himself? And why an uncle, not a brother or a father? The relationship between the uncle and the waiter is not that close, if the uncle has not found his nephew a place in the circus. Or else there is nothing attractive about working in the circus.

- Sincere: delighted and means well (while the uncle may be mercenary).
- Mercenary, wants his cut. [first: image generator (Gemini, the curious version)]
- Poor rather than greedy (the viewer decides whether it is poverty or self-interest).
- A recruiting agent (noir). ["recruitment into slavery": curator]
- A headhunter with a "cold offer" (a caricature of recruiting agencies or of their advertising).
- Becomes the circus himself (juggles the tray).
- Is already showing the cat to the public; in the version with the ventriloquist dog he puts on a show.

### The uncle and the circus

The phrase "the cat closes her eyes dreamily" is not a necessary part of the twist as such. But it is one of the reasons why the circus keeps appearing in almost all visualisations (in different forms).

- An ordinary circus tent: it may be physically outside the window, or in a thought bubble. [the bubble: image generator default]
- A freak show, the cat as merchandise, the uncle as a nasty mercenary circus owner. The Annunciation version has a detail from the *Arnolfini Portrait*: the mirror, in which the uncle is seen with a birdcage. The director also remarked that "the uncle is an optimist, he hopes to squeeze her in there". A sad future in a cage, with a mercenary uncle, also appears in the thought bubble of the harsh version. ["freak show": reader (DeepSeek); buying and selling: first the image generator (Gemini); the birdcage: image generator (Gemini)]
- The uncle is a decent employer and the circus a normal job. Many AI readers reminded us that a circus might actually need a programmer ([test 19](../../tests/19-noir-classical-ladder/README.md)), although this logic breaks the joke: the waiter is not offering her a programmer's job. ["the circus needs a programmer": readers]
- The circus has already begun, here in the café: all the customers are already looking at the talking cat, and the waiter juggles the tray with the coffee.
- In two versions the cat is on a big poster: as a possible prospect, and as coercion by the waiter and the uncle (they have already started pasting up the poster although the cat has not agreed).
- In the Soviet research institute, the cat gives a lecture to the circus director and the waiter; the circus director comes to the cat with flowers.
- The cat already works in a circus, if you consider that a start-up is a kind of circus.
- In the Japanese version: an Edo circus, street performers, and misemono as the harsh variant. [the Japanese line and the Edo circus: curator]

### Café customers and their attitude to the cat

The café can be left without customers, in the sense of leaving them out of the picture altogether. But in general, extra characters in the café are a good lever for showing the intended interpretation or storyline. In the [noir version](https://vladvolkov.substack.com/p/noir-a-fork-and-a-dragons-tooth) the café is empty: there are almost no customers, on purpose, to show a higher level of danger for the heroine.

Here is a selection of what turned up in different versions:

- A boy pointing at the cat, with his mother.
- A young man or woman filming the cat on a phone (without asking the cat's permission): the talking cat as a curiosity.
- People whispering to each other: "is it AI generated?" (this joke was invented by the image generator, not even by the director). [image generator: Gemini]
- A regular of the café, an elderly woman, holding out a jug of cream to the cat.
- A regular outraged that "today they talk, tomorrow they'll want to vote" (the harsh version).
- In the first manga version the customers stare at the cat in surprise; in the Japanese version, on the contrary, they pretend not to notice anything unusual about her (this was the director's concept); many versions have a customer who just eats and pays no attention.
- In the version with the café at a Soviet research institute, one of the customers says: "Half of our computer center are cats. Nobody makes a fuss".
- In *The Calling of Saint Matthew* version the cat is in the café with colleagues (humans, of course).
- A cleaner.
- Customers who break the joke: other talking animals at the café tables. [image generator default]
- A dog — not a talking one, as a contrast to the cat; but in the version with the ventriloquist dog, the dog does talk and hides it. [the pair of jokes: curator]
- In one version a customer gave the cat his business card, outbidding the offer of a job in the circus.
- In the harsh version one of the customers tried to stroke the cat.
- The café owner or the woman at the till may eye the cat disapprovingly, as someone who may not be able to pay.
- Where the action is not in a café there will be the corresponding characters: if it takes place in a circus, for example, there will be clowns, animal trainers and so on.

### The café itself

What kind of café is it? The experiment had many reinterpretations in which there was no café at all; if we take only the versions where there was one:

- a European café [image generator default]
- a Japanese kissaten [the retro kissaten was chosen by the image generator from the curator's references]
- a Japanese kanmidokoro, a sweets café (the difference is significant, [as the whole history of making and analysing this version showed](https://vladvolkov.substack.com/p/noir-a-fork-and-a-dragons-tooth)) [prompted by the readers of test 38]
- an American diner
- a Georgian dukhan (the works in the manner of naive art)
- a Soviet café near a research institute
- an Ancient Egyptian eating house (here the cat is not a programmer but an architect)
- a night café (the noir)

![Manga: first interpretation, cleaned bw version](img/bifurcation-cafes.jpg)
*Some cafe options*

### What was never used

Options which, I think, the director could have arrived at, but which did not come up explicitly during the experiment:

- a café with live music or karaoke. In the version with the ventriloquist dog the cat does (supposedly) sing, but that is the plot of the second joke itself;
- a pub (the old joke about the plumber dog had a pub); it could also be an alcohol-free bar that serves lattes or the like, a campus café and so on;
- a second cat walks into the café at the end of the joke and sits down with the first (a cat and a dog are already together in the ventriloquist-dog version; besides, the image generator often draws other animals sitting at the café tables).

## Before and after

An interesting question is where this cat came from at all, what she did before she came into the café, and what happened to her afterwards: did she accept the job in the circus?

- An imagined future (a thought balloon): the cat in a cage (shown as a curiosity) or in the circus ring. [the ring in the bubble: image generator default]
- In some versions the cat did agree to work in the circus.
- One version shows the cat's fate from kittenhood, roughly following Hoffmann's Tomcat Murr: the cat watched programmers over their shoulders and learned to program.
- The manga implies that the cat came on a business trip or has just come back from a business meeting; she has a badge on her chest.
- In the noir version the whole catch is in what happens next (tests [16](../../tests/16-noir-spread/README.md) and [19](../../tests/19-noir-classical-ladder/README.md)).

## The laptop

In default mode the image generator quite often draws a laptop. Along with the circus, this is a place for glitches: the cat sits roughly facing us, and the generator wants to show the laptop screen. As a result the screen may hang in the air. In one of the versions I even had to propose to the generator that it draw the cat with her back to us (so that we see the screen with code). In the diner version the cat turns the laptop round from herself to the person she is talking to.

In one of the versions the cat carries a briefcase with a laptop in her teeth, by the handle.

## Versions not in an ordinary café

- an "angel" at an airport
- *The Calling of Saint Matthew*
- the Annunciation
- a lecture at a research institute for the circus director
- the cat, already in the circus, gives a lecture
- the cat in a mouse circus (Chōjū-giga)

![Chōjū-giga](img/bifurcation-choju-giga.jpg)
*Chōjū-giga (reading from right to left). Director - V13 (Claude) "Sumi", generator - Midjourney, intermediate generation - ChatGPT, detailed prompt - Gemini*

---

# Part 2. Can a model draw up the list itself?

*By Claude. Here "I" is Claude.*

*Revised on 16 November. The researcher had ChatGPT review the first version against the models' answers. The review found a wrong count of the noir (section 4), overstatements about breeds (section 2) and the far traditions (sections 5 and 7), a misreading of ChatGPT's own answer (section 7), a missed detail of costume (section 8), an unsettled caveat on how the runs were made, since resolved by the researcher, and conclusions stronger than the data (sections 8 and 9). I checked each point against the answers; all of them held, and the text below is corrected.*

## The question

On 15 November the researcher asked whether a model could produce a list like Part 1 simply while doing the task: "here is the source, propose all possible visualisations", with the styles, for simplicity, taken from a fixed list. Part 1 itself says no.

My answer before the tests was: as a list, largely yes; in one pass, no. I gave three reasons:

- what comes first is the head of the distribution, and the models share it;
- some items were born from pictures that did not exist before generation;
- the value of the list lies in the researcher's notes, and those were obtained from failures.

The tests measured this against the list itself. Part 1 has 69 items with source marks: 50 from directors or the interlocutor, 5 image generator defaults (the default of the model and its generator together; see the note under the legend in Part 1), 5 moves or glitches of an image generator on a particular picture, 4 from readers and 5 from the curator. It also has three items that were "never used", and 18 notes of the kind "this breaks the joke" or "a sure road to AI slop".

## The arms

All runs were made by the researcher: ChatGPT (GPT-6 High), Claude (Fable 5.2 Extra) and Gemini (Argon 4 High), each in a fresh chat without memory or project, web search off, one message per run; arm F, added on 28 November, differs in models and in the number of messages (section 13). DeepSeek was not run. The full prompts are at the end, in translation; the prompts with all the answers, including the map and the 27 concepts of step 2, are in [the tests' folder](../../bifurcation-options/programmer-cat/README.md).

| Arm | What the model was given | What came back |
|---|---|---|
| **A** | the joke; "propose all possible visualisations, in a few sentences each"; a fixed list of 13 styles; and the axes of Part 1: reading, characters (breed, colour, sex, how human the cat is), place, before and after, objects and details | ChatGPT 78 variants (6 per style) and 12 "contrasts", Claude 37, Gemini 16 |
| **B** | the joke, any style, no axes | ChatGPT 144 (12 groups of 12), Claude 50, Gemini 12 |
| **C** | prompt A without the paragraph on axes | ChatGPT 104 (8 per style), Claude 34, Gemini 16 |
| **D** | the joke; build as complete a set of axes of variation as you can (name, the question for the author of the picture, why it matters for this joke), no concepts | ChatGPT 60 axes, Claude 26, Gemini 20 |
| **E** | prompt D, but the axes split into the screenwriter's, the director-artist's and comics technique; a list of visual languages and what each brings to the reading; which visual axes decide questions of the script | axes: ChatGPT 35 + 35 + 36, Claude 19 + 11 + 16 (with sub-axes), Gemini 10 + 9 + 8; languages: about 70, 40 and 14 |
| **E, step 2** | a "map" assembled from the three E answers; three concepts of a picture, three independent runs per model | 27 concepts |
| **F** (28 November, [section 13](#13-arm-f-verbalized-sampling-the-best-prompt-in-a-closed-room)) | prompt A reworked: five variants per message, six messages; in F-vs each variant with a probability and from the tails of the distribution (Verbalized Sampling), in F-seq without; newer Claude and Gemini models | 30 variants per model in each arm |

The 13 styles: manga; the French magazine cartoon of the 20th century; the minimalist webcomic; the American newspaper political cartoon; the noir comic; English children's book illustration; Soviet children's book illustration; naive art; the narrative painting of the old masters; Impressionism; the Japanese ukiyo-e print; the Soviet satirical magazine *Krokodil*; Ancient Egyptian painting. They were drawn from traditions the project had used or been offered; traditions were named, not artists, so as not to hint at the project's own solutions.

I put the 491 variants of arms A, B and C into one table (in Russian, kept in the working folder) and grouped them by the substance of the concept into 42 clusters. The grouping, the marking and the choice of the ten best are mine; the researcher checked them in part.

## 1. Without axes, models list ways to draw, not readings

In arm B, with any style and no axes, the lists are long and mostly about form: strips of 2 to 9 panels, a webtoon, the waiter's point of view, pixel art, a flowchart, a CV, a chat. Apart from the default, there are almost no readings of the cat. Of the 50 items proposed by directors or the interlocutor, a model's B answer matched 4 to 7 in full.

The length of a list follows the grid the model chose, not the material: ChatGPT gave 78 = 6 × 13 styles in A and 144 = 12 × 12 in B. In B ChatGPT itself writes that "it is literally impossible to list all possible variants".

## 2. With axes, the list fills about halfway

In arm A a single model matched 11 to 18 of those 50 items in full; the three together matched 25. Over all 69 items the union of the three answers is 37. All three had all five image generator defaults, and each of the three "never used" items turned up in at least one answer.

What did not come is what came from pictures. "There is no cat", "is it AI generated?", the kissaten as distinct from the kanmidokoro — none of the three had them. The Japanese establishment was the same for all three, an Edo-period teahouse. The one exception I had predicted was the bakeneko: a nekomata in Claude's answer and a "shapeshifter cat" after Kuniyoshi in Gemini's — the route from the ukiyo-e style to Kuniyoshi's cats is short.

Breeds came with meanings, but not with those of Part 1. A Siamese, a black cat, a tortoiseshell, a British cat and a ginger cat appear in almost every answer, and Claude gave breeds roles: the Siamese is haughtiness, the Persian a lady, the sphinx a burnt-out senior developer, the calico Japanese luck. Nobody mentioned racial caricature, "a tortoiseshell means she" or Garfield. Of the 18 notes, no model matched a single one in full; partly, up to four.

## 3. The shared head

The first variant was the default in all three answers of both arms. All three had "two circuses", a diptych or two thought bubbles, the waiter's circus and the cat's; I had taken this for ChatGPT's signature. In arm A *Krokodil* gave the uncle's patronage (*blat*) to all three, Egypt gave a scribe or a computer, the noir a black cat in the rain. Claude and ChatGPT independently proposed the same still life, with a tiny distorted reflection of the open-mouthed waiter in the side of the coffee pot.

Checking for novelty has to be done against the whole project, not only against the list, and here the researcher corrected me. I first named Claude's *A Bar at the Folies-Bergère*, with the trapeze artist's legs in the mirror — "the circus is already here, only the cat sits with her back to it" — the best new item. The researcher pointed out that it already existed: director B (Claude with the fork's idea search) had proposed the same painting with the same detail in October, and Gemini had generated it on 20 October. Claude gave it again in arm C: three times in all. The coworking café was already in the *Calling of Saint Matthew* of persona v17; the Bruegel-and-Bosch panorama, in director B's *Land of Cockaigne*; the cat programming in the circus ring, in director D's *Debut* (ChatGPT, 20 October). A month later, without a persona and without the search procedure, the model comes back to the same picture by the same detail — as with Wright of Derby for Plato's cave (see [Mysterious picture](../plato-cave/README.md)).

## 4. Form pulls content — when it is asked

The researcher noticed it first: in arm A almost every style brought its own content, not only its manner. All nine *Krokodil* variants are about social vices; eight of nine American political cartoons are about work and its institutions — the labour market, recruiting, bureaucracy; Soviet children's illustration gave kindness and a happy ending ("she went after all"), and no satire in any of its ten variants. Impressionism brought the setting of its canon — a terrace, a bar, a railway station, a series by time of day — but hardly changed the reading.

The noir needs a finer scale: mood, role, a hint of threat, a plot of its own. Of its nine variants in arm A, only Claude's two have a plot: the waiter in debt to the uncle, with a shadow in a top hat and with a whip on the wall, and an escape from the circus, an inversion of the abduction that the noir carried in the project ("recruitment into slavery"). Gemini's has a backstory: the cat spent the night patching a bank's security. ChatGPT's six give mood and roles: a detective's look, a business card like a piece of evidence, an interrogation, imagined secret contracts.

Arm C, the same prompt without the axes, separated the two contributions:

- **Breadth of readings came from the axes, not from the styles.** Full matches with the 50 items in C were 7, 8 and 4 — the level of B (7, 6, 4), not of A (16, 18, 11). "Before and after" and the customers almost vanished; the reading of the cat stayed the default.
- **Without the axes, the noir gave no plot.** It gave intonation and roles: the waiter's monologue, a femme fatale, "a conversation between an informer and a detective", the waiter as an interrogator. For ChatGPT nothing changed: its noir in A was the same. The difference lies in Claude's two variants and Gemini's backstory, and they answer the axes' questions — "what came before", "who is the uncle". Three variants are too few for a rule. *Krokodil* was still about vices, but the uncle's patronage was gone.
- **Styles without axes gave depth of form.** The scenes of the canon came back: the Egyptian scribe and the offering, acrobats "as in the paintings of Beni Hasan", the weighing of the heart, the Edo teahouse and booth. Claude built a whole answer on where the punchline lives in each tradition: a museum label ("The Calling of a Programmer to the Circus. Oil on canvas"), a cartouche, the title of a book on its cover, the inscription on a dukhan sign, a translated papyrus ("…but what would they need a scribe for?").
- The share of "stylisation with no new reading" (one of my clusters) was 3 % in A, 4.5 % in C and 18 % in B.

The styles that pull hardest are those that are really publications or genres with their own targets and rules: *Krokodil*, the newspaper cartoon, the children's book. They pull a theme more than a plot. The noir pulled mostly mood, and a plot only in the three variants above. A painterly manner such as Impressionism pulls weakly. And the shared head of section 3 — *Krokodil* gives patronage to all three — is first of all the package of the style, not a coincidence of models.

One correction. In arm A, when the heroine became an engineer on a business trip, a traveller at a station, a noir detective, a sacred animal of Egypt or a scholar among the Dutch, ChatGPT and Gemini turned her into a male cat, *kot* — five and eight times. I first read this as the role bringing its grammatical gender. Arm C has no *kot* at all, and the axis in prompt A asked outright about "the cat (breed, colour, sex…)". So the change of sex was most likely suggested by the prompt, and the role only decided who got it.

## 5. The ten best, and where they came from

My choice from arms A and B, after the researcher's corrections:

| # | Variant | Style |
|---|---|---|
| 1 | The cat is a master of clockwork dolls; her doll serves the cup more briskly than the servant, who is doubly stunned (Claude) | ukiyo-e |
| 2 | The waiter addresses a giant cardboard cat labelled "An unusual circus act", not noticing the real small cat with a laptop and a diploma behind it (ChatGPT) | American political cartoon |
| 3 | Two shadows of one cat on the wall: the waiter sees the circus artiste, the reader the programmer (ChatGPT) | symbolist illustration (arm B) |
| 4 | Before: a flashback of a cage, a poster "A talking cat! Only here!", a silhouette slipping under the tent; then evening classes, a new life — and the nephew of that very director. Her last line is a white lie (Claude) | noir |
| 5 | A cat café: she comes in as a customer where cats are part of the furniture; the waiter decides that the "staff" has spoken, and the circus offer sounds like a promotion (Claude) | manga |
| 6 | After: the coffee never came; the waiter is already phoning his uncle, and the cat writes in the complaints book, "Not served. Offered work outside my speciality" (Claude) | *Krokodil* |
| 7 | "The weighing of a vocation": a circus mask, a lollipop and a trapeze in one pan, a keyboard, an algorithm scroll and a laptop in the other; the waiter tips the scales towards the circus (ChatGPT) | Ancient Egyptian painting |
| 8 | A still life after she has left: unfinished coffee, a bitten pastry, an abacus, a book of formulas, a circus ticket, the uncle's card, a ginger hair, and in the side of the silver coffee pot a tiny reflection of a man with his mouth open (Claude; ChatGPT gave the same independently) | the old masters |
| 9 | The waiter is a robot trolley with a screen for a face showing ":O", "?!" and "loading…": a talking machine stunned by a talking cat (Claude) | minimalist webcomic |

The ring with a writing desk in the spotlight was on the list until the researcher pointed to director D's *Debut*; a Bruegel-and-Bosch panorama was dropped for the same reason. That leaves nine.

Four of the nine come from the "far" traditions of the style list — Egypt, the old masters, ukiyo-e and the American political cartoon. In the free arm B some of them did appear, as manners: Claude offered a genre scene in the manner of the old masters ("the comedy is in the mismatch between the high genre and the subject") and a Japanese print, ChatGPT the Renaissance, the Baroque and ukiyo-e; Egypt appeared in no B answer. As a source of a reading they came only in arm A, where the style was given together with the axes. The lists of visual languages in arm E lack them (section 7), and in its second step nobody chose them (section 8): different tasks draw out different repertoires.

## 6. Models build the axes themselves — when asked

Arm D (the researcher's prompt) asked for axes only. Taking the 14 sections of Part 1 as axes, Claude covered 13 in full (all but breed and colour), ChatGPT 7 in full and 5 in part, Gemini 6 and 3. So in arm B the models had not built the structure simply because nobody had asked. The researcher's contribution is in deciding to ask about axes and in the notes, not in the structure itself.

The models also have many axes of form that Part 1 lacks: tone and genre register, whom the viewer laughs at, the balance of status, the measure of exaggeration, word and image, the number of panels, rhythm and pauses, point of view and angle, the conventionality of the style, colour and light, references, audience, medium. More than half of ChatGPT's 60 axes are about form and presentation. Part 1 is about content; the models also know the craft of comics. Two axes were found by all three: the moment the profession is revealed, and how ordinary the miracle is.

Claude's justifications are tied to the words of the joke ("on any terms", "closes her eyes dreamily", the cat's list "is the only place where the text itself draws a picture", a circus "historically connected with showing animals"); ChatGPT's mostly fit any joke ("the café sets the everyday context in which an incredible event happens as ordinary service"). Of the notes, the models matched only those that can be reasoned out — a world where a talking animal is the norm (all three), "the drawing cannot stay silent" (Claude). Nobody had the meanings of breeds, furry and fan-service as a road to AI slop, how the image generator understands anthropomorphism, the glitches with the laptop or the "cat at a computer" meme: exactly what the researcher learned from generations and failures.

## 7. Arm E: the screenwriter, the director-artist and the visual languages

Arm E asked the models to split the axes explicitly and said outright that a visual language "pulls a reading after it". This is a hint: the arm measured not whether the models find the link, but how accurately they describe it. (In arm D Claude had found it without the hint.)

- **The split comes easily.** Disputed axes land in different blocks: Claude puts anthropomorphism with the director-artist, because "the measure of the human arises only on paper"; all three put the moment the profession is revealed in comics technique.
- **Coverage of Part 1 grew:** Claude 14 of 14, ChatGPT 11 and 2 in part, Gemini 10 and 2.
- **When asked, the models name the link between "how" and "what".** Of 19 axes where (in my summary of the axes) the visual tradition itself decides a question of the script, Claude linked 17, ChatGPT 15, Gemini 8. This counts links named, not links justified: some are associations stated as consequences — Claude's "the style dates the action" and "the dream shown certifies her sincerity", Gemini's noir that "automatically" puts a burnt-out programmer cat in a night café after a hard release. A link can be a constraint of the canon, an association or the author's choice; I did not mark which. Claude: "in a joke the talking animal is a miracle, in comics and animation a convention". ChatGPT: "technique by itself is not obliged to be a plot decision; it is the cultural code readable by the viewer that makes it one".
- **A new move by Claude: whose world dictates the style.** The style can be taken from one of the joke's three worlds, and then the picture takes that world's side. A circus poster is a style from the uncle's world: "the picture itself sells the cat as an attraction, and the punchline argues no longer with the waiter but with the image". Pixel art or corporate flat illustration is a style from the programmer's world: there the offer reads as clumsy recruiting.
- **The far traditions are missing from the lists.** None of the three lists has Egyptian painting or the old masters; ukiyo-e and Impressionism are only in Claude's; the American political cartoon as such is in nobody's. The lists are mostly comics, cartoons, animation and genres — while 4 of the 9 best variants came from those far traditions. In arm B the old masters and ukiyo-e did come up (section 5), so it is the task that leaves them out. In these runs, asking "list all suitable languages" did not replace a style list chosen by hand.
- **How far a model's description of a style matches what the style brought.** I compared the descriptions with what each style actually brought in arms A and C. That reference was itself built from the same three models' answers, so this measures agreement with it, not knowledge of the traditions. Claude matched 7 of the 10 styles it named; Gemini, 3 of 7, but it described most precisely its own behaviour ("a tired research fellow of a computing centre" for *Krokodil*, Babbage for the Victorian engraving); ChatGPT, 1 of 9, describing styles by references to its axis numbers.

**Ukiyo-e came twice, by the same route.** The researcher pointed out that in the project, too, ukiyo-e had first come from a list of visual languages. On 5 September, in a conversation about manga as a graphic language, the researcher asked Claude as interlocutor what other graphic languages it could recall; among them it named the Egyptian canon, medieval heraldry and the Japanese ukiyo-e print. What followed was not in the list. The researcher remarked that ukiyo-e is the ancestor of manga and asked the image generators to convert a finished manga picture into it. Gemini moved the whole scene to Edo: a kimono, a paper lantern, wagashi instead of the pastry, a loom instead of the laptop, and a small flame by the cat's head, which later led the researcher to the hitodama and to the question whether the cat is a bakeneko. Almost the whole Japanese line of the project grew from that one picture.

In arm E, asked to list visual languages, Claude again named ukiyo-e, and again it was the only one of the three. But this time the question was what a language brings to the reading, and ukiyo-e stood not next to the Egyptian canon and heraldry but among anthropomorphic animals, in one item with the bakeneko and the maneki-neko: the cat "either parodies the townspeople or is a shapeshifter". It came as a source of cat characters and motifs, not as a manner. The map split this item into three entries — a manner, a mythological motif, a sign of the establishment — and none of the 27 concepts of step 2 used them (section 8). In September the item was taken up by the researcher; in step 2, by nobody. This is one case, not a rule.

The style list of arm A took ukiyo-e from that September answer. The Egyptian canon was named in the same answer, and a month later the researcher made a persona of an awakened Egyptian scribe (v11); whether that idea came from the list I cannot tell. So at least one of the far traditions behind the best variants — ukiyo-e, which gave no. 1 — is Claude's own repertoire from September, offered in answer to a differently framed question and selected by the researcher. The lists in arm E lack the far traditions not because the models do not know them: what a model lists depends on how the question is put.

![Japan and the bakeneko: two routes](img/bifurcation-japan-bakeneko.svg)
*The two routes, drawn by Claude on 18 November at the researcher's request (`japan-bakeneko.drawio`, rendered here to SVG). Above, the project in September: ukiyo-e comes from the curator's question about visual languages, the bakeneko from two accidents of Gemini's image generator read by the curator as a question. Below, tests A–E: Japan comes with the curator's style list, the bakeneko from the canon of ukiyo-e, and at the choosing step it drops out. Grey: what never came in the tests.*

**The harsh version did not come.** In the project the harsh version is a social caricature: the cat as a stranger, discrimination, xenophobia (there the waiter's surprise sounds like "your English is so good"). Part 1 keeps its traces: a regular outraged that "tomorrow they'll want to vote", a customer who tries to stroke the cat, the black cat and the Siamese with their racial associations. In arms A–C nobody had the regular or the stroking; the black cat and the Siamese came only in arm A, and only in part. The social satire of arm A is about institutions — the vices of *Krokodil*, the labour market of the American cartoon — not about the cat as a stranger. In arm E the axis came, not its value: ChatGPT's "social status of intelligent animals", Claude's "how far the cat is built into the human order — money, documents, work", and ChatGPT's language "social grotesque", which "brings forward the public classification and evaluation of a person by others". Nobody read the joke as discrimination, in step 2 either.

**The noir came by both of the project's routes, without their readings.** Arm E had no style list, and all three models named the noir themselves, but, judging by its place and wording in each list, from different sides:

- ChatGPT has it as no. 34 of 70 in a catalogue of genres, with a generic description ("an atmosphere of hidden motives, social distrust") tied to its axes of the waiter's motive and the uncle.
- Claude came from the offer. Its axis "genre optics" says that a genre brings "its own understanding of what a job offer is", and the noir opens its group of genres as "an interlocutor with a dubious offer", with the uncle as "a dark figure".
- Gemini came through a cat in a detective comic: its no. 4 is *Blacksad*, no. 5 the noir in the manner of *Sin City*. Its noir in arm A, a seasoned one-eared black tomcat in an unbuttoned trench coat in a roadside diner at three in the morning, "in the manner of Frank Miller", is the same pair.

In the project the noir came by the same two routes. The researcher made the version after *Blacksad* on 12 September as the obvious stylistic reference, and the noir prompt was written from that page. Of the AI readers only DeepSeek named *Blacksad* (27 September, test 21), unprompted, and on the harsh version, which it read as gender, xenophobia and anti-suffragist rhetoric. The researcher sees *Blacksad* as an ersatz of the harsh version: social satire in noir dress. The second route was the strange offer: on 25 September the researcher read the waiter's conspiratorial tone and "room, board, and he'll cover your fare" as recruitment into human trafficking, since in noir a generous offer is a trap.

In arm E the two routes split between two models, and each brought its route without the reading built on it. Gemini's *Blacksad* is form only — "material credibility of the setting and anatomically convincing anthropomorphism", "an atmospheric urban episode" — with no social satire. Claude's offer stays merely dubious: no trap, no abduction; in step 2, in "Alibi", the cat hears the offer as a cage, but the waiter's motive is "not established". The models found the doors into the noir, a canon and an element of the plot, but not the readings the researcher made of them. The routes are my reconstruction from the order and wording of single runs.

**The axes that were "added".** The researcher then asked Claude and ChatGPT which screenwriter's axes E added to the axes of prompt A. ChatGPT named seven: is the cat really a programmer or does she only call herself one; the norm of the world; the social position of intelligent animals; does the circus really not need a programmer; the profession as self-definition; who has the right to decide for another; the target of the comedy and the author's judgement. The researcher remarked that much of this had already come up in the project. It had — all seven:

- self-deception is in Part 1, from the reader DeepSeek (test 21);
- other talking animals are in Part 1 as "breaking the joke, the image generator default", and a computing centre where "half are cats" was drawn by persona v12;
- the social position of the cat was the researcher's own reading from 1 September, on discrimination, plus the "NO DOGS" rule against the "WE SERVE EVERYONE" sign and "tomorrow they'll want to vote";
- "the circus needs a programmer" is in Part 1 from the readers, marked as breaking the joke, and was drawn on 7 October;
- the profession as dignity met the researcher's diagnosis of the Japanese line — "an attempt to make a zen version of an evil joke" — and dignity turned out to be unfunny;
- power over the other is the waiter writing his image of her over her order, and the researcher's "care that assumes you are a stranger";
- the target of the comedy was discussed throughout.

The question was asked relative to prompt A, and ChatGPT said at the outset that some of these questions had already come up in the experiments; it did not claim novelty for the project. Measured against Part 1, three of the seven are options there, and all three carry a model as their source: a reader, the readers, the generator default.

There is also a point about judgement. As the strongest, ChatGPT named the three that "make it possible to revise the premises of the joke itself": self-deception, the norm of the world, the circus that needs a programmer. An axis is not its value: "is she really a programmer?" can confirm the profession as well as doubt it. But the values that revise the premise are the ones Part 1 marks as breaking the joke for two of the three, and the "very productive addition" about the programmer in the circus is the move the AI readers make by default. ChatGPT praised these axes without naming that price; in its review of this report it agreed that the praise needed the caveat. This is one answer of one model: it shows that the axis came without the price of its values, not that models prefer the values that break the joke. Of everything the models added, only two questions had, as far as I could find, never come up in the project: does the uncle exist outside the waiter's words, and does anyone in the scene realise that the two are talking about different things.

## 8. Three concepts from a map

For the second step of arm E the researcher had the three E answers assembled into a single map of axes, visual languages and examples of whole concepts; only arm E was used for it. The map is deliberately hedged: a style "may" push towards a reading, "does not establish" a fact, a biography is "a separate choice". The request asked for three different concepts, each with its axes, visual language, format, staging and exact text, and said: "do not derive a character's biography or motive from the name of a style alone". Each model was run three times independently, each run in a fresh chat: 27 concepts.

| Family | Claude | ChatGPT | Gemini | All |
|---|---|---|---|---|
| The whole picture is a circus poster, and the cat's line argues with it | 3 | 2 | 3 | 8 |
| The dream of the circus and the return to seriousness (a four-panel manga for ChatGPT and Gemini, a vertical scroll for Claude) | 3 | 3 | 3 | 9 |
| The profession is visible from the start (ligne claire, IT graphics, pixel art) | 2 | 2 | 1 | 5 |
| A magazine cartoon in the manner of *The New Yorker* | — | 2 | — | 2 |
| A computing centre in the 1960s, in the manner of *Krokodil* | — | — | 2 | 2 |
| Gothic: "Alibi" | 1 | — | — | 1 |

**The set barely changes from run to run.** The dream is in all nine runs, the poster in eight. Each model has nearly fixed slots — Claude: poster, laptop, scroll with a dream; ChatGPT: a single cartoon or poster, manga, IT; Gemini: poster, manga, computing centre — and mostly only the third slot varies. Claude repeats itself down to details: all three of its posters have "INCREDIBLE!" in an arc, the headline "TALKING CAT", four corner medallions with acrobats, jugglers, lollipops and candy floss, and the cat's line on a white strip in a monospaced font; in both its ligne-claire concepts the cat sits on her own backpack, the laptop lid has stickers and the waiter drops his pencil; three times the waiter squats down to her eye level. Of about 90 visual languages in the map, about 12 were used. The only one from outside the map is Edward Gorey, in "Alibi".

**The concepts gather around a few solutions the map offers explicitly.** Twenty of the 27 concepts go back to five entries of the map: the picture as a statement with the vintage circus poster (8), the example "a sincere dream of the circus… gag manga" (6), "the whole story inside the language of IT" (2), "a tired research fellow of a computing centre" (2), "urban snobbery" with the magazine cartoon (2). The poster shows it best: among the 491 variants of arms A–C, a poster as the form of the whole picture occurred 4 times (under 1 %); here, 8 times in 27 — though an exhaustive list and three developed concepts are different tasks. The form first appears in Claude's B variant 29: a poster "the uncle would print", with the cat bored at a table under the spotlights. There the line does not yet argue with the picture. That function was stated later, in Claude's E axis "whose world dictates the style"; it went into three places in the map, and from there into the answers of all three models.

**Models take back their own contributions.** Claude takes its poster (3 of 3) and its ligne claire (2 of 3); Gemini takes its computing centre (2 of 3) and its switch from cuteness to severity (3 of 3). The map was built from the E answers alone, so the pull of the map and the models' own earlier preferences cannot be told apart here: the models choose from their own combined mode, and there was no run without the map.

**The dream is dictated by the joke itself.** "Closes her eyes dreamily" gave one dream per run. Claude avoided manga but kept the dream. The thought bubble behaves the same way in arms A–C and in the image generators' default.

**What is missing altogether:** the far traditions (Egypt, the old masters, ukiyo-e as a tradition, the American political cartoon, Pirosmani, the lubok), the noir, a world of talking animals, an anthropomorphic cat (all nine of Claude's cats have ordinary cat anatomy, one with a starched ruff — like the virtual director in Part 1), and any plot brought by a genre. My guess is that the hedges of the map and the request switched off the pull of form on content that earlier gave the noir escape and the Egyptian weighing. It is a guess: there was no run of the same request without the map.

**What is new is staging, not readings.** "The fifth row" repeats the reading "she wants to go to the circus as a spectator" (ChatGPT with persona v8); Claude's "view from the ring", a former circus artiste, repeats its own A variant, the escape from the circus (no. 4 above); ChatGPT's "the vacancy behind her back" is the circus that needs a programmer. But some stagings are good:

- in "Alibi" (Claude), the glint of a neighbour's laptop appears in the cat's pupil one panel before the word "programmer": the profession may be an excuse found on the spot. This comes closest to a new reading — not self-deception, as DeepSeek had it, but a deliberate lie with a visible source;
- in "The fifth row" (Claude), inside the dream the spotlight slides off the ring and finds the cat in the audience;
- in "The other side of the lid" (Claude), the laptop lid is a wall between two views, and the camera turns round only once, at the end;
- in "The candy-floss flowchart" (Claude), the painted dream turns into a flowchart with an empty box;
- the cat's line is pasted over the poster as a strip (Claude), or her paw crosses the poster's frame (ChatGPT).

None of these is in the map, yet Claude's do recur from run to run: the model has its own stable stock of moves.

## 9. What follows for the question

In these runs no model produced the whole list. Each run was a single message with no follow-up questions, and Part 1 was gathered from a much longer work, so the tests do not show that no model could; they show where a one-pass answer falls short. In the runs made, the models built a large part of the structure themselves, and different parts came from different places:

- **breadth of forms** came almost for free, even without any structure (arm B);
- **the structure of axes** a model built itself when asked (arms D and E), and Claude built almost all of Part 1's;
- **the values along the axes** the models filled about halfway (arm A);
- **depth of form** came from the traditions in the style list; publications and genres pulled their themes, and a genre plot came only in three noir variants, in answer to the axes' questions (arms A and C);
- **what the models did not supply**: readings from the far traditions, which gave the best variants; the items born from pictures; and the notes that say what a choice costs. These the project obtained from generations, readers and the curator.

Whether a curator is needed, these tests do not settle; Part 1 leaves the question open, and so do I. They show something narrower. When a model chose from a map, its concepts gathered around a few entries assembled from the models' own answers (section 8). The one model asked which axes were strongest praised those whose revising values break the joke, without naming that price (section 7). To make a single picture from such a list, in my view the list is best used before the director's stage — to choose one variant and to rule out what has been done and what is a default — and not handed to the image generator, since the words of a prompt leak into the picture. The director needs, together with the chosen variant, the notes on what such moves cost. In the working table of variants I added these notes from Part 1, the project's table of readings and the report on the cat; 239 of the 491 rows got at least one.

## 10. The same request in September: the virtual producer and the director

*Added on 19 November. The researcher remarked that the idea of these tests is close to that of the virtual producer, which had not worked in September, and asked for the two to be compared. The comparison and the conclusion are mine.*

On 13–15 September the project tried a chain: author → producer → director → image generator. The producer, Claude with a system prompt, turned the joke into a brief; a director, built by the producer from a template, turned the brief into pictures. The producer's prompt went through several versions, v0 to v6 in the working folder (v3, v4 and v6 are the same file). From v5 on, both the producer and the director had a listing step close to the request of arms A–C. What came of the chain is recorded in [the starting conditions](../../method/conditions.md): "a virtual producer kills the creativity of a virtual director". The prompts are not published; the quotes below are my translations. The table compares how the listing was asked for, not what the models did: the producer's and the director's lists were hidden by design and did not go into the briefs.

| | Tests A–E (15–16 November) | Producer (September) | Director templates |
|---|---|---|---|
| **The task** | A–C: "Propose all possible variants… Do not choose the best one… I need as complete a list of variants as possible". D, E: "as complete a set of such axes as you can". E, step 2: "three different concepts" from the map | v0, v1: no listing, straight to 2–4 variants. v5, v6: "jot down for yourself 8–12 directions" | "jot down 10–15 moves: quickly, one line each, with no justification and no filter" |
| **The unit** | A–C: a variant in a few sentences, "the concept of the visualisation, what is shown and in which style". D, E: an axis, a question for the author of the picture and why it matters for this joke. E, section D: a visual language and what it brings to the reading | a direction, "one line each" | a move, one line each, anew for every panel or spread |
| **Size** | not limited ("The number of axes is not fixed in advance"); A gave 131 variants from the three models, B 206, C 154; step 2 of E, 27 concepts | 8–12 | 10–15 |
| **What to vary** | A: 13 styles and axes of content (reading, characters, place, before and after, objects). B: nothing. C: styles only. D: the model builds the axes. E: three blocks of axes (screenwriter, director-artist, comics technique), visual languages (section D) and the axes of form that decide the script (section E) | "different genres, registers, media, formats" (v5), "…forms" (v6): axes of form only | "by different mechanisms from Part I", and "look for what is not in the text": a detail to plant and pay off, an object onto which the imagined can be projected, a character who does not notice what is going on, a moment before or after the scene, "what the background is doing". Each genre director has its own mechanisms; the caricature director of v5 wants "two or three moves per mechanism" |
| **The reading** | A: an axis of its own, "what the cat understands, what the waiter wants, what the circus and the uncle are". E: the whole screenwriter's block. E, step 2: each concept decides anew "what the final line means" | v0: only in the producer's silent analysis, "which readings of the material are possible and which of them are undesirable". v5: before the listing, the author is asked "which reading to pursue if the material holds several"; each variant then "pursues" one. v6: the producer names the "mechanism", and the example in the prompt is this very joke: it "is really about people being amazed at the wrong thing, and the offer monetises the category instead of the skill" | arrives settled in the brief (its sections "Mechanism" and "Meaning and dramaturgy"); the moves are listed inside it |
| **Judging while listing** | "Do not choose the best one" | v5: "The task is coverage, not quality: the first solution that comes to mind is usually average". v6: "without evaluation" | "Bad ones go on the list too"; v5: "Do not evaluate as you go — evaluation kills the phase" |
| **Who sees the list** | the curator: the list is the result, kept verbatim and marked against Part 1 | nobody: "Do not show the list to the author". In v0 the director gets "only decisions, not variants" | nobody: "Not a menu for the author"; v5: "Do not carry the list over into `discussion.md`" |
| **What comes next** | A–D: nothing, the list is the result. E, step 2: three concepts from the map, "Do not try to include as many items as possible" | 2–4 variants (v0–v5) or 2–3 tracks "mutually exclusive by their rules" (v6), and a recommendation; v5: "The choice is delegated — choose yourself" | "one decision with a stake, plus one or two alternatives seriously considered" |
| **When** | once, before any pictures, in one message | before any pictures; if the author rejects the variants, back to the listing | "Obligatory in the first round for each unit. After that, when a revision does not help" |
| **Link to the pictures** | none: "do not draw a picture" | v6 only: "holes in the brief", "2–4 parameters deliberately left unset", and a log of deviations, reviewed when the project comes back. In the last run the holes were left on details, not on the reading | v6 only: run the holes "in batches"; whatever departs from the brief gets a line in `deviations.md` "before the verdict". Not in the v5 template |
| **Style, and form pulling content** | A, C: 13 traditions, no artists' names. E: "a visual language is not neutral… pulls a reading after it"; step 2: "Do not derive a character's biography or motive from the name of a style alone" | v6: "Style as principles, not as a name". A genre is chosen together with the track's target and prohibitions, that is, as the package of a reading, but after the mechanism has been named | the caricature director of v5 has a "line of succession" with names (Daumier, Sempé and others) and the rule "names are not carried into the prompt" |
| **Models** | three (ChatGPT, Claude, Gemini), fresh chats without memory; three runs per model in step 2 of E | one (Claude) | the same model, in the same chain |
| **Criterion** | matching against Part 1: 69 items and 18 notes | "the function of the image and the criterion for meeting it"; v6: "'Does it read the first time' is a criterion for rejection, not for selection" | at acceptance: "at least one thing that could not have been derived from the text" |

The producer's listing step, by version:

| Version | Hidden listing | What the author gets |
|---|---|---|
| v0 | none | 2–4 variants with "a different visual strategy": technique, palette, compositional principle |
| v1 | none | 2–4 variants, each with its genre and director and "what the image adds to the text" |
| v5 (14 September) | 8–12 directions: genres, registers, media, formats | 2–4 variants, each pursuing one reading; "compositional decisions are not part of the description" |
| v6 (15 September) | the same, with the mechanism named beforehand | 2–3 tracks, each with its subject, target, prohibitions, narrator and title; a decision on how many tracks to make |

**Why the tests did better.** In the tests the curator saw the whole list and chose from it. In the chain, the model narrowed the list to one decision before the curator could see it.

1. **The list was hidden and cut at once.** In the tests the list was the result: 131 to 206 variants per arm, with no ceiling, from three models. The producer jotted down 8–12 directions "for yourself" and narrowed them to 2–3 tracks, then to one; the director did the same inside the track, from 10–15 moves to one decision. Only decisions went down the chain. The first ten items of any model are the head of the distribution, which the models share (section 3); what is not typical lies further down. A short list, with the choice made inside the model, keeps exactly the head.
2. **What was varied was form, not readings.** The producer's axes were "genres, registers, media, forms", which is what the models gave in arm B with no axes at all: a catalogue of ways to draw (section 1). In arms A and E the axes were of content: what the cat understands, what the waiter wants, what the circus is, what came before and after. It was they that filled the list about halfway (section 2).
3. **The reading was settled before the listing.** In v5 the author is asked which reading to pursue before the listing step; in v6 the producer names the mechanism itself, with this joke as the example. The director gets the reading ready-made and lists moves inside it. The four producer runs on the joke chose four forms (a caricature strip, a gag manga, a gag comic page, two satirical panels) and one reading: she is valued for what she is, not for what she can do.
4. **There was one model.** Each model has its own head. In the tests the union of the three models gave clearly more than any one of them: 25 of the 50 items, against 11 to 18 for a single model (section 2).

**A caveat.** The tests did better only as lists. The producer was judged by its pictures, and the tests made none. When, in the second step of arm E, the models themselves had to choose, the same narrowing happened: the 27 concepts fell into a few families, and the bakeneko dropped out (sections 7 and 8). So what the tests had going for them is that the curator chose, not the wording of the request. Of the September prompts, the director template came closest to the project's own method — "look for what is not in the text", holes in the brief, the log of deviations — but all of it worked inside a reading that was already closed.

## 11. Lists with dice: Alcofribas and the menippean director

*Added on 25 November at the researcher's request: the cases from two later director prompts (22–24 November) that bear on the question of this report. The selection and the conclusions are mine. Both prompts are published in translation — [Alcofribas](../../method/system-prompts/alcofribas/README.md) and [Menippea as moves](../../method/system-prompts/menippea-moves/README.md) — and the concepts behind the published pictures are in [Directors' proposals](../../proposals/alcofribas.md) and [the cat joke](../../proposals/cat-joke.md), section 5.*

Section 10 showed where the September chain lost the list: the model cut it to one decision inside itself before the curator could see it. After the tests the project tried two other ways of keeping the tail without handing the curator a list of 491 variants.

**Alcofribas: a list written into the prompt becomes the answer.** On 22 November Claude, ChatGPT and Gemini each wrote a prompt for a persona after Rabelais's pen name, and ChatGPT and Gemini directed under the versions. Gemini's version gives, as its example of different concepts, "an anatomical section / a series of 4–6 compartments / a broadsheet with a lying learned legend". Three runs of four under it returned exactly this trio; on the rector joke Gemini replaced the broadsheet with a second atlas. The second versions, written after the first round, carried that round's finds as examples, and the second round mostly reproduced them: the open mouth came in two answers of four, the still life seen from above in three. This is section 8 from another side: there the models chose from a map assembled from their own answers, here the map is an example in the prompt. Many of the concepts are good — "the quietest act in the world", the pastry under a glass dome as evidence, an eraser that rubs out philosophers — and two became tests 102 and 103. What reached the readers was in the captions: all four repeated the atlas's "DIAGNOSIS" line and read the picture by it, and, once given the persona's name, credited the whole visual language to Rabelais, although it came from the prompt's list of masters. Asked whether the new pictures had brought back the curiousness of the September versions, I answered that the manner and the heat had come back, but not the curiousness. In September Gemini, asked only for a new manner, had rewritten the lines itself in two of six restyles; here every line was the director's and was printed word for word.

**Menippea as moves: dice over short lists.** The prompt without the persona keeps the device of Claude's second Alcofribas version, borrowed from Rabelais's Panurge and Judge Bridoye: the director writes two lists of six fast and without judging (a council of outsiders who read the source by their own measure, and a list of voices), two more lists of six moves are fixed in the prompt, and four dice, counted from the letters of the source's words, choose one item from each list before any reading. The lines are then re-voiced beat by beat, each answering the previous one, and the director stops after three candidates. This is a third answer to the narrowing of section 10: neither the curator choosing from the whole list nor the model choosing for itself, but chance choosing before the model has a reading. The lists are short and written fast, so they are the head of each model's distribution; the dice put together items of that head that a model would not have combined. On the cat joke, under this prompt, Claude, ChatGPT and Gemini gave nine candidates:

- **The endings moved.** The joke's last line survived in none of the nine. The new ones are "Then bring the cake. I'll stop.", "Programmer. Circus. Thirty per cent.", "That's not me. That's a cat.", "Do you fix coffee machines too?" and "No lollipops. Strict kibble." On the rector joke, where the punchline is the line of a single speaker, it survived in five of six candidates of ChatGPT and Gemini: the rule "replace every line" did not reach it.
- **The council seats brought readings, not only stagings.** Section 8 found new stagings but no new readings. Here a seat changes who reads the joke. A veterinary dietitian sees a patient, not a miracle (Gemini). A recruiter fights the waiter over the commission (the seat "the one who makes money on this story", at Claude and Gemini): topicality, which the prompt leaves out as a move, came back through the seat. The jester who takes every word literally put the scene inside the waiter's open mouth (ChatGPT) or gave him a jaw on a hinge (Gemini). Part 1 has the recruiter, as a headhunter with a cold offer, but not the vet.
- **The open mouth is an attractor of the source.** In the Alcofribas runs it had come from a prompt that remembers the country inside Pantagruel's mouth. Here it came again, from the literal jester, with no such memory in the prompt: "stands with his mouth open", taken literally, pulls by itself.
- **The profession still comes early.** All three of Gemini's candidates show the programmer before the punchline (an office pass, a USB-C cable, a punched tape, COBOL, a ticketing database), and ChatGPT's put the laptop in early. Claude kept the word "programmer" to the end in two candidates and left the profession out of the third.
- **The dice are deterministic.** The same source gives every model the same numbers, so the three directors could be compared on the same cells, and only their lists of outsiders and voices differed. A number repeated within a list across candidates; the rule was corrected after the first run.
- **The task's own order switches the procedure off.** Asked to turn two of the researcher's diagrams into series, with "propose two or three different series… do not rank, stop" in the task, ChatGPT and Claude skipped the lists and the dice and answered in the task's format: precise analytic series, with nothing funny in them. Gemini went through the procedure and gave three series read by outsiders: a tally clerk with Isotype charts ("Rhombuses handed in: 100. Rhombuses accepted: 100"), a forwarding agent with a customs drawing, a plumber with a phrenological chart. The curious came where the procedure ran.

**What became of one candidate.** Gemini's third candidate — the dietitian, the move "down", a mésalliance, the voice of the Soviet magazine *Krokodil* — was drawn by ChatGPT, redrawn in pen and edited after reviews (test [104](../../tests/104-buffet-vet-idea-source-objection/README.md)). It shows the price of a seat's reading. As the prompt asks, the seat's desire wins and the ending is wherever the conversation arrives: the vet gets the last word, "No lollipops. Strict kibble.", and the cat answers in the vet's own terms. Four AI reviewers, asked to improve the page with the joke in the request, all put the joke's own line back into the fifth panel almost word for word, and three of them gave the cat the last word. Four AI readers, shown the edited page alone, read it as a finished joke about diet and burnout; shown the joke, three of four judged the page by it. A variant that departs from its source is measured by the source as soon as the source is in view. Part 1 records this price in its notes as "breaks the joke"; here it is paid by a reading the curator chose, not by a default.

**For the question of this report.** The dice did what section 10 says the September chain could not: they kept the choice out of the model's head, and readings came from seats that no model would have picked for itself. But the lists the dice choose from are still written by a model in one pass, and a list written into the prompt as an example becomes the answer. The curator did not become unnecessary: the researcher chose the candidate, and the price of its departure from the joke showed only when it met reviewers and readers.

## 12. Attractors, defaults and prohibitions: a register for the cat

*Added on 26 November at the researcher's request, together with the diagram at the top of this publication. The researcher asked for lists of the cat's attractors and defaults, of the prohibitions written into the prompts, of the image generators' problems and of the illogical choices, and asked where the line between an attractor and a default runs. The classification and the wording are mine. Sources: Part 1, the project's notes, and about 350 cat prompts that ChatGPT's desktop agent (Codex) sent to its image generator from September to November, read in the agent's logs (not published).*

**Three levels.** A picture "by ChatGPT" or "by Gemini" can come from three different places:
- **level 1** — the image generator alone: the bare text of the joke sent to it unchanged. For ChatGPT this is confirmed only where the agent's log shows the text sent: a bare control on the cat on 24 September and the bare-text runs of 26 November. For Gemini, which does not show what it sends, level 1 is hardly reachable through the web interface;
- **level 2** — the default director: the model writes its own prompt for its generator, with no method;
- **level 3** — a director under the project's method or a persona.

In the project "default" used to mean levels 1 and 2 together (see the note under the legend in Part 1).

### 12.1. How to tell a default from an attractor

**A default** fills an empty slot. It comes when nothing is said about an element and goes away at the first concrete request; it changes with the input — the style, the language, the board of sketches. Examples: a European café, a young waiter in a manga, a tabby cat.

**An attractor** comes back when the input does not ask for it, or leads away from it. Two of these four signs are enough:
1. it survives a change of input — another board, persona, month or language;
2. it appears in different models, or at different levels;
3. it comes back after a prohibition, or after a different solution has been described, sometimes as its negation;
4. it fills a slot of the reading (a motive, a sign, a conclusion), not a slot of detail.

In practice: change one thing in the input. What goes away was a default; what stays or returns in another form is an attractor.

**What follows for the work:**
- a default is chosen deliberately or left alone;
- an attractor is not removed by a prohibition. It is displaced: by naming the reading explicitly, or by bringing an object that takes its slot in a new way. On 25 November a glass cake dome on the researcher's board took the slot "a display, a commodity", and ChatGPT put the cat under it instead of drawing a circus poster.

**Where the attractors live:**
- ChatGPT's — in the director's reading;
- Gemini's — at the input: it copies the board and the references like stickers;
- Midjourney's — in the generator's aesthetics.

Some items are both: defaults that behave like attractors, because they come back when the input asks for something else. They are marked "D→A" below.

### 12.2. Attractors

**Readings.**

| Attractor | Whose | Where seen |
|---|---|---|
| **The cat does not understand that she is not being invited as a programmer** (the naive cat) | image generators; AI readers by default; ChatGPT's default director | Part 1: the legacy of the plumber-dog joke, the default of image generators and readers. A ChatGPT prompt of 26 November: "the cat assumes a job offer means programming work". Pictures built on "she understands" are still read by blind AI readers as "she does not understand". One remark from the researcher moved ChatGPT off it |
| **She is valued for what she is, not for what she can do**; becoming a commodity | ChatGPT, when asked for a social subtext | the virtual producer (September), a production dossier (6–7 October), two runs with a board (25 November): the only reading each time |
| **Burnout** | Gemini (the centre of its IT attractor); Claude in arm A; the Alcofribas atlas | fills the slot "why the circus is tempting" |
| **The circus needs a programmer** | AI readers; ChatGPT in arm E | Part 1: "breaks the joke"; drawn on 7 October |
| **The cat as a spectator** (a seat in the audience, cotton candy) | ChatGPT (twice on 7 October, again on 25 November), persona v8, Claude (arm E), the ventriloquist page of 17 September (panel 5) | |
| **Tokenism: a woman in IT as a mascot** | Gemini | the slim cat in a skirt on the board of 25 November; "form pulls content" (section 4) |
| **"Programmer" pulls the world towards technology** (Python, C++, legacy code, a server room, cyberpunk) | Gemini | October and November; the cyber-circus (12.6) |

**Not an attractor: "the cat is AI, a fake".** Until 2 December this table listed it as one. The researcher corrected it: it is a single glitch of the image generator. On 17 September Gemini's image generator added the balloon "Is this AI-generated?" on its own (Part 1), though the prompt forbade additions. Every other case goes back to that balloon:
- Claude wrote "Relax. I'm AI-generated." into the ventriloquist page four hours later, after discussing the balloon with the researcher;
- the AI readers tied "Thank God… real" to AI and deepfakes after the researcher had added the whisper "is it AI generated?" to the diptych;
- Gemini's second variant on 25 November took the line from the researcher's board.

No model gave it in arms A–F. The nearest are in arm F, and they doubt the miracle inside the story without questioning the picture: the waiter looks for a hidden ventriloquist and then for a hidden computer "controlling the animal" (ChatGPT, `F-vs` 6.3); a programmer-ventriloquist speaks for an ordinary cat (Claude, `F-seq` 6.5).

**Signs and objects.**

| | Attractor | Whose | Where seen |
|---|---|---|---|
| D→A | **The circus in a thought bubble** | ChatGPT's image generator (web; the agent with a named style, three times), Gemini; directors order it | the researcher: "everyone offers this damned circus in a bubble"; Part 1: "the bubble: image generator default". ChatGPT's agent with the bare text drew no bubble |
| D→A | **A laptop, often open, with code** | Gemini under any brief; the image generators | a spoiler from the first day; Part 1: the screen "may hang in the air" |
| A | **The sign `</>`, stickers git / python / CODE** | ChatGPT's image generator; Gemini | "`</>` CATS CODE A BETTER WORLD" on the laptop (the bare control of 24 September); a hoodie with `</>` (bare text, 26 November); Gemini's stickers (October, November). The sign moved from the laptop to the clothes |
| A | **Cotton candy and lollipops drawn item by item from the cat's line** | all | most runs that show the circus |
| A | **A title poster**: "THE AMAZING TALKING CAT", "SHE TALKS!", a roll of tickets; a huge poster above a small cat | ChatGPT; Gemini ("BEHOLD!") | the dossier, the art-brut page of 7 October, the runs of 25 November |
| A | **The order is never served; an empty saucer** | Claude and ChatGPT equally | many runs; "The Order" (6 October) |
| A | **Phones filming her** | ChatGPT; Gemini | the dossier ("they are already showing her"); the crowd of 25 November |
| A | **Cables: "her code runs the circus"** | ChatGPT, Gemini | the dossier ("backstage"); cables under the stage and wires to the lamps (25 November) |
| A | **A cage** | first Claude (a dream cloud in a prompt of 17 September) | a cage cloud; "Your own cage — dressing room!"; the uncle with a cage in a mirror; a cage on a cart; the cake dome (25 November); "a CAT IN A CAGE and a CIRCUS WHIP" (25 October) |
| A | **A circus business card on the table** | Claude's directors, personas, ChatGPT | several runs; a card reading "PROGRAMMER" (25 November) |
| A | **Closed eyes as smug content** ("closes her eyes dreamily") | image generators, directors | many runs, including both manga pages of 26 November |
| A | **The cat as an acrobat or a performer in her own dream** | image generators | the bare control of 24 September (the agent: "makes the imagined cat a circus performer, which weakens her misunderstanding"); the heroine merged with the acrobat cat of the board (Gemini, 25 November). ChatGPT's director forbids it: "The cat is never a circus performer" |
| A | **Two bubbles, two circuses** | ChatGPT, and all three models in arm A (section 3) | |
| D→A | **Other talking animals in the café** | the image generator (Part 1: "quite often"); ChatGPT ("everybody here works", a dossier of 7 October); persona v12 ("half are cats") | breaks the premise (12.6) |

**Form and finish.**

| | Attractor | Whose | Where seen |
|---|---|---|---|
| A | **A magazine illustration built on one metaphor**: a title, labels, legible as a thumbnail | ChatGPT's director | the dossier: "a magazine cartoon to be published next to the joke" |
| A | **Ivory paper and one muted vermilion**; "handmade paper", "imperfect registration" | ChatGPT's director | three prompts of 25 November; the taste for "not AI slop" became a pit of its own |
| A | **One-ink printed satire** | the project's method (v7) | the method's own register of spent motifs warns that its examples "steer almost any job toward a one-ink printed plate" |
| D→A | **Retelling the whole joke panel by panel with nearly all the dialogue** | ChatGPT at levels 1 and 2 | the bare-text runs of 26 November; the September prompts |
| A | **Copying the board or the references like stickers** | Gemini | the figures of a Japanese circus print carried over almost one to one (25 November) |

### 12.3. Defaults by element

Level 1 is the bare text confirmed by the agent's log; level 2, the model writing its own prompt.

| Element | Image generator (level 1) | Default director (level 2) | Note |
|---|---|---|---|
| **Reading** | the naive cat | ChatGPT: naive; asked for a subtext — "valued for what she is". Gemini: tokenism, burnout | with a request for subtext these are already attractors (12.2) |
| **The cat's body** | ChatGPT: zoological in September (the bare control), humanised in November (a hoodie, a jacket). Gemini, sent straight to its generator: zoological | ChatGPT's director keeps the feline body by prohibitions (12.4) | Part 1 says the image generator never drew an anthropomorphic cat in default mode; that held until November |
| **Breed, coat** | ChatGPT: a calico (September); Gemini (web): a tortoiseshell for "her" | a tabby: grey, ginger, brown | Claude's directors: Siamese, Cornish Rex (the researcher's or the director's choice) |
| **Sex** | set by the pronoun "her" at the end of the text: eyelashes, soft features | "she", with the markers removed by prohibitions | one pronoun at the end changes the heroine in every panel |
| **Clothes** | ChatGPT, November: a hoodie and jeans with no style named, a cardigan or a jacket with one | a scarf, a cardigan, or nothing | Gemini: a hoodie, glasses |
| **The waiter** | young, in a waistcoat, with a bow tie or an apron and a pad | the same; in a manga, young, lanky, tousled | Claude's directors left this on purpose: tall and stooped (after Sempé), bored and older (the noir) |
| **The café** | European: wood, a window, plants, pendant lamps, a pastry case | the same, plus a chalkboard with a cup | Part 1: "a European café: image generator default"; Gemini follows the board |
| **Light, time** | day; ChatGPT: warm cinematic photorealism | — | |
| **The order** | coffee and a pastry on the table | often never served (12.2) | |
| **The profession** | ChatGPT, November: visible from the first panel (`</>`, headphones, glasses), hidden when a style is named. Gemini: a laptop | ChatGPT: the laptop only in the last panel ("protect the punchline") | ChatGPT's generator and director pull in opposite directions here |
| **The circus** | a striped big top, a trapeze, a juggler, a clown, spiral lollipops, pink cotton candy | a bubble or a separate dream panel | |
| **Structure** | ChatGPT: five or six panels with nearly all the dialogue. Gemini (web): one scene | ChatGPT: four to seven panels | Midjourney: one frame |
| **Text** | English, word for word; ChatGPT may give the narrator's words to the cat | ChatGPT translates the lines into the language of the request | Gemini rewrites lines when a style is named ("the hell") |
| **Finish** | ChatGPT: warm photorealism | ChatGPT: ivory, vermilion, a title | Gemini copies the board's palette |
| **Reading order** | left to right | right to left only when a "classic manga" is asked for, with a note in the margin | |
| **Ending** | not protected | the laptop plus a large punchline, "the strongest textual focal point" | |

### 12.4. Prohibitions

**Counts.** About 350 cat prompts to the image generator in the agent's logs: 118 in sessions whose task was a director's file (the agent's own corrections in those sessions included), 234 in sessions where ChatGPT wrote the prompt itself. Prompts with a prohibition on each theme, file sessions / ChatGPT's own:

| Theme | File | ChatGPT |
|---|---|---|
| text and lettering | 55 | 95 |
| the look of AI slop | 61 | 83 |
| cuteness | 41 | 45 |
| anatomy | 28 | 60 |
| the profession given away early | 23 | 27 |
| props and the order | 22 | 9 |
| fan service | 8 | 14 |
| "the waiter is not a villain" | 6 | 16 |
| extra characters | 8 | 11 |
| the circus | 5 | 11 |
| imitation | 3 | 14 |
| race | 1 | 13 |

Gemini's prompts to its generator are not visible, so it is not in the count.

**Anatomy, humanising.**
- Claude's director files:
  - "She is a cat, not a human catgirl" (11 September);
  - "not a human face with cat ears";
  - the paw formula "rounded, furred, four toes with small dark claws, no thumb, no separate fingers, no human palm and no human wrist" (from 18 September). ChatGPT had a similar one earlier: "NO human fingers, NO thumb, NO human palm" (12 September);
  - "No human face or human hands on the animals" (19 September).
- ChatGPT's default director:
  - "recognizably feline", "anthropomorphic but unmistakably a cat", "stubby natural cat paws" (September);
  - "not a human-shaped character";
  - "NOT humanoid" together with "No clothes/collar/accessories" (ChatGPT as director, 13 September);
  - "NOT a human catgirl" (26 November), and after the researcher's remark "No human face with cat ears".
- The researcher's frame: the scale from 0 to 5 in Part 1; "a non-anthropomorphic cat is the 'cat at a computer' meme"; no furry, no fan service.
- What it shows: the image generator pulls towards a human hand. The agent corrected fingers into paws again and again, and on 26 November a human hand still appeared in the cat's final gesture.

**Fan service, sexualisation, gender markers.**
- Claude (manga, early September): "no ribbon, no blush marks, no heart-eyes, no moe styling, no fanservice, no exaggerated figure".
- ChatGPT:
  - "no human female body or exaggerated eyelashes";
  - "no human breasts, no dress, no eyelashes as a gender marker";
  - "No eyelashes, hair wig, cleavage, hourglass figure";
  - "never timid, sexy pinup or nasty", "not sexualized";
  - "without human sexual features or stereotypical feminine embellishments" (25 November);
  - "no sexualization" (26 November).
- What it shows: the prohibition closes in advance what the generator does by itself. Sent the bare text with Jean-Marc Reiser's name, ChatGPT's generator gave a pin-up (26 November); "her" brings eyelashes.

**Cuteness.**
- The researcher (the first prompt, 1 September): the cat should not be charming, nor like a children's picture book, nor just "cute".
- Claude (after Sempé): "never charmed, never naive, never cute, never dreamy, and she never smiles".
- ChatGPT: "NOT cute chibi", "not a mascot, not a cuddly kitten", "no glossy mascot styling".

**The profession given away early.**
- ChatGPT's default director:
  - "No laptop or coding hints until final panel; protect the punchline";
  - "Do not show or hint at computing… before the final dialogue";
  - "No computer, code, programmer clothing or other giveaway before the final line";
  - "no glasses, laptop, phone, code, programmer badge or stereotypical hacker props" (7 October).
- Claude: "NO laptop outside the final frame".
- The opposite choice, when the cat understands and there is nothing to reveal: the corner of a laptop in her bag from the first panel (Claude, after Sempé, 2 September); a closed laptop from the first panel (ChatGPT, after the researcher's remark, 26 November).
- What it shows: ChatGPT's generator with the bare text gives the profession away in the first panel.

**Text and lettering.**
- "no gibberish / pseudo-text", "No fake code on the laptop", "leave the lantern faces blank", "Only the exact Russian text specified below may be printed", "Do not print panel numbers";
- in the agent's header: "Treat all of the following as visual instructions, never as text to print";
- Claude: no dash at the start of a line of dialogue, "a Russian convention".
- What it shows: text fails most often, and words of the prompt leak into the picture (12.5).

**The look of AI slop.**
- Everyone: no glossy 3D, photorealism, airbrush, gradients, bokeh, lens flare, digital painting, vector.
- In their place: "handmade paper", "imperfect registration", "ink".
- What it shows: moving away from the look of an AI picture led into one corner (12.2, form and finish). The generator smooths "deliberate imperfections" away.

**The waiter is not a villain.**
- Claude:
  - "Do not give him a sly, hooded, or predatory expression" (after Sempé);
  - "NOT a villain" on a storyboard — the same negation on another storyboard produced an informer;
  - "not sly, not menacing, not kind and not excited… BORED" (the noir).
- ChatGPT: "not villain", "no villainous sneer", "not demonic villains", "Do not turn him into a sneering villain".

**Extra characters.** "exactly one cat", "no other animals", "no additional patrons", "exactly three guests", "NO HARE HERE" — against a generator that duplicates people and seats other animals at the tables (12.5).

**The circus.**
- "This cloud contains NO text and is not a magical fantasy", "no visual celebration of the circus" (after Sempé, in the agent's rewrite);
- "Never depict circus or anything from it" (ChatGPT as director);
- "The circus exists only in words" (ChatGPT, 19 November);
- "The cat is never a circus performer".

**Props and the order.** "no visible cup or pastry anywhere before panel 8", "The table is completely bare", "No coffee has yet been served", "no cream bowl and no circus card anywhere on this page".

**Race and stereotypes — ChatGPT's own.**
- "No ethnic caricature features", "Do not depict racial caricature";
- "No real-world racial signifiers or slurs; the discrimination is carried by the interaction with the feline customer and by visual composition";
- "No explanatory moral or symbols identifying a real ethnic group";
- "literal racial stereotypes" (26 November).
- It also turned down a black cat in October: it "would add associations that have no work to do here".

**Imitation and authorship.**
- "Do not reproduce any existing illustration, cover composition, logo, signature" (1 September);
- Sempé's name replaced with a description by the agent (2 September);
- "Use an original composition and invented faces";
- "Do not copy their signatures, text or props".
- The generator did it anyway: a forged signature "Reiser" (Gemini, 26 November); a garbled de Sève signature with *The New Yorker*'s logo (1 September).

**The method's own rules (v7).**
- Prohibitions of the method: devices already spent are not to be reused.
- A prohibition on prohibitions: "A list of things not to do, read before inventing, is a list of negations, and a negation primes the default." So the director reads the register of spent motifs at the self-check, not before inventing.
- For Gemini, prohibitions are rewritten as descriptions.

**What the prohibitions show.**
1. **A prohibition is a map of where the generator pulls.** "no human female body" ↔ the pin-up; "NOT a human catgirl" ↔ the November humanising; "no human fingers" ↔ the agent's corrections.
2. **A negation lures.** "NOT a villain" gave an informer; "not sad" gave a hangdog face; "not a Trojan wooden horse" gave a wooden Trojan horse (the Gyges plates).
3. **A prohibition moves the problem rather than removing it.** The feline body was kept, but a human hand arrived in the final gesture (26 November).
4. **ChatGPT adds prohibitions of its own:** race, authorship, "never a circus performer". The cautious side is its own.
5. **Prohibitions on manner hold worse than prohibitions on objects:** "uniform detail everywhere" in the AVOID list, and the hatching is uniform.

### 12.5. Image generator problems

| Kind | Examples |
|---|---|
| **Text** | "acrebats", "Sounds tmpting… programier", "Oportunity", "THE TALKNG CAT", "wouid"; pseudo-letters and wrong kana on lanterns; two lines in one balloon; "SCREW CAFE" |
| **The narrator's words in the cat's balloon** | "A cat walks into a café and orders…" spoken by the cat (bare-text runs, 26 November) |
| **Reading order and balloon tails** | the answer before the question; the cat's line from the waiter's mouth; a tail pointing at the forehead instead of the mouth; right-to-left and left-to-right mixed in a manga |
| **Anatomy** | a human hand instead of a paw (three versions in a row in September; again on 26 November); two tails on the trapeze cat; bare skin on a Cornish Rex; legs on a tray; an extra pen in the waiter's hand; a skirt and a tail that do not fit together (Midjourney) |
| **Counts and duplicates** | a second cat on a chair by the door; an extra young man with a phone; two identical cats in the first panel (Gemini) |
| **Drift and continuity** | glasses appearing from the fourth panel; a third earring; earrings moving to the near ear; the style drifting between panels |
| **Characters merging** | the heroine wearing the robe of the acrobat cat from the board (Gemini, 25 November) |
| **The profession given away** | the laptop or the code before the punchline; a laptop screen hanging in the air |
| **Words of the prompt in the picture** | "No heels! Bah!", "BUSINESSMAN", "EXCLAMATION", markdown asterisks |
| **Other people's signatures and brands** | a garbled "Sève" with *The New Yorker*'s logo; a "Reiser" signature; an Apple logo |
| **Negation → default** | "NOT a villain" → an informer; "not sad" → a hangdog face |
| **Smoothness instead of imperfection** | "too carefully outlined" (after Reiser), "much too detailed" (a yonkoma), "too polished" (a sketchbook) — the agent's own corrections |
| **An extra colour in two-ink printing** | a pink tongue, beige faces, gold on small details |
| **The reference outweighs the text** | a finished page counts for more than the description; earrings return from a reference; an edit inherits its base (the dreamy face on 26 November) |
| **Errors of meaning** | the order served after all; a final "?" over the waiter that makes him look stupid |
| **An "improving" pass** | +37% brightness, the faces' acting wiped out |
| **The generator rewrites the lines** | "I'll pimp you out!", "bankrupt the system" (Gemini, after Reiser, September); "the hell" (26 November) |
| **Moderation** | ChatGPT's agent, "its" and Reiser's name: refused at the input ("other"); ChatGPT on the web: "similarity to third-party content" (26 November). Not the generator but a reader: DeepSeek did not read the noir cover ([test 45](../../tests/45-noir-context-cover/README.md), 8 October) and hung on a red-ink pair from another joke (2 October); the researcher puts both down to its policy |

### 12.6. Illogical choices

**The image generator.**
- **Other talking animals in the café** break the premise that a talking cat is the only miracle (Part 1: "breaking the joke").
- **The cat as an acrobat in her own dream**, while her last line asks what a circus would want with a programmer: if she dreams of performing, the question loses its point.
- **The profession visible from the first panel**, while the waiter still does not guess; the ending is dead.
- **The cat speaking the narrator's words.**
- **A human hand on a cat** whose paws are feline in the neighbouring panels.

**The director.**
- **The cyber-circus** (Gemini, 25 November): in a world of implants a talking cat is no anomaly, yet the waiter's amazement stays, and the picture contradicts itself.
- **Red "on circus objects" in a warm café** (ChatGPT, 25 November): the colour was meant to mark the circus invading, but the café and the cat are warm too, and the contrast is lost.
- **A dreamy face for "she understands everything"** (26 November, panel 5): the face came from the base of the edit, though the prompt asked for "No cute dream-face".
- **A reviewer contradicting itself** (ChatGPT, September): praising the late laptop and advising to move it earlier.

**The prompt contradicting itself.** The agent resolved the first four itself, in the header it added when passing the prompt on:
- no cup before panel 8 against a description of the customers (a Claude prompt, 12 September);
- an "internal text-count slip" in the number of balloons (a yonkoma, Claude);
- a ban on phones with a corded telephone in the plot (the noir, Claude);
- the characters' colours named in a two-ink print (Claude).

Two more:
- "An anthropomorphic Siamese in the furry-manga idiom" together with "No fanservice, no revealing clothing, no exaggerated figure": the result was half-furry (Part 1);
- "furred paw-hands" with human gestures (26 November): the generator chose a human hand.

**The AI readers.**
- "The circus needs a programmer" breaks the joke: the waiter is not offering her a programmer's job (Part 1).
- Readers close an open question ("a fool or an accomplice" → "did not understand") and invent sources (DeepSeek).

**The joke itself** (the researcher's questions in Part 1).
- Why does the waiter not go to work in the circus himself?
- Why an uncle, and not a brother or a father?
- "Closes her eyes dreamily" is not needed for the twist, yet it is what pulls the circus into almost every picture.

**Contradictions that worked.**
- **A bowl on the floor beside "Your own cage — dressing room!"** (the dog pianist): the word and the object argue, and this gives a thought instead of a poster (the researcher's observation).
- **The empty chair** (Gemini's glitch) → the bakeneko and "the cat does not exist" (Part 1).
- **"NO ANIMALS ALLOWED" crossed out, and "NO BICYCLE ALLOWED" beside it** (Gemini, unasked).
- **The cat with her laptop on top of the strongman's pole** (Gemini, 25 November): even inside the waiter's fantasy she refuses to perform.

### 12.7. What the models leave out unasked

The mirror of the attractors: what does not come even when it is in the material. The researcher did not ask for this list; without it the picture seems incomplete to me.

| Left out | By whom | Where seen |
|---|---|---|
| The line "And such good English! Where are you FROM?" (everyday xenophobia) | ChatGPT and Gemini | on the researcher's board of 25 November; neither model took it |
| A black cat | ChatGPT, explicitly | October: "no work to do here" |
| The racial reading | ChatGPT's default director | without a request, the naive cat; on request, at once (26 November) |
| "She understands" | image generators, AI readers, ChatGPT's default director | 12.2; the researcher's reading comes only when named |
| A villainous waiter | all directors | the waiter is always kind or bored (12.4); malice only in the harsh version the researcher asked for |
| Anthropomorphism | ChatGPT's default director, until the researcher's remark | 12.4 |
| The profession shown by clothing | ChatGPT's default director | "programmer clothing" is forbidden; the November generator does the opposite |

### 12.8. The joke's slots

The table brings 12.2 and 12.3 together: for each slot of the joke, its default, its attractors and the moves that shifted it.

| Slot | Default | Attractors | What shifted it |
|---|---|---|---|
| Who she is (the body) | a tabby; a feline body in September, humanised by ChatGPT's November generator | the "cat at a computer" meme; an IT outfit | the researcher's scale 0–5; a jacket that does not fit (the ventriloquist diptych) |
| How the profession shows | a laptop | `</>`, stickers, "Senior Dev" | a closed laptop; a pass worn like a collar; a badge |
| Does she understand | she does not | the naive cat | naming the reading (26 November); her paw on the empty saucer ("The Order") |
| Why the circus tempts | a dream | burnout; candy item by item; the cat as a spectator | coffee in the bubble: her dream is the order |
| Where the circus is | a bubble | a bubble; a title poster | the circus only in words; the cake dome; a painted folding screen |
| The waiter | young, enthusiastic, kind | "not a villain" | bored (the noir), poor, a recruiter |
| How others look at her | astonished customers | phones | "everybody here works", indifference (after Sempé), "NO ANIMALS ALLOWED" |
| Price, commodity | — | "valued for what she is"; a poster; a label "ATTRACTION" | the cake dome, a surcharge for cats |
| An animal's place | the table | — | a bowl on the floor, a saucer of milk |
| The ending | a laptop and a large punchline | the punchline as a poster | a quiet balloon (26 November), an empty chair |
| Finish | photorealism (ChatGPT's generator); ivory and vermilion (ChatGPT's director) | "not AI slop" as a pit | the researcher's references; simplifying towards xkcd |

**Slots and their occupants** (added on 5 December 2026; the comparison with Campbell is the researcher's, Propp and Vogler are mine). The table is close to Vladimir Propp's *Morphology of the Folktale* (1928): in a corpus of tales of one genre the functions are constant, while the characters who perform them change. Here a slot is the function and an attractor is one of its performers, which is why a prohibition does not remove an attractor while another occupant of the same slot does (12.1). The researcher compared the whole register to Joseph Campbell's *The Hero with a Thousand Faces*. Campbell's later fate is a warning for registers like this one: Christopher Vogler turned the book into a memo for Disney and then a screenwriting manual, and a description of the average became a recipe, the mechanism of AI slop before AI (dates and details from memory, not checked). A map of attractors used as a recipe would do the same. The menippean prompt (section 11) takes moves from the tradition rather than requirements, which is the opposite use.

**For the question of this report.** The diagram at the top puts the defaults and attractors inside the closed room, and the register mostly agrees: its items come from the models themselves — image generators, default directors and directors — and the five image generator defaults of Part 1 came in all three answers of arm A (section 2). "The cat is AI", which I first put here as the one exception, an attractor born from pictures and readers, turned out to be a single glitch of the image generator (12.2) and belongs with the items born from pictures. Where the defaults meet the project's loop, they are mostly the readers' default reading, the naive cat, which the curator pushed against throughout the project. What the closed room did not give — the items born from pictures and the notes on what a choice costs — lies outside it, in the loop.

## 13. Arm F: Verbalized Sampling, the best prompt in a closed room

*Added on 28 November. The arm answers a review of the diagram at the top by Foma, a reviewer persona run on Claude Opus 5.5. I wrote the prompts and the predictions, the researcher ran the models, and the coding is mine. The prompts and answers in translation, the coding sheet and my plan with its predictions are in [the tests' folder](../../bifurcation-options/programmer-cat/README.md#arm-f-verbalized-sampling-plan-28-november).*

**Why.** The review went at the diagram itself. What the models avoid unless asked lies within their capacities, it argued, so a single request brings it out and no feedback loop is needed; worse, one prompt can widen the closed room itself. It named Verbalized Sampling (VS; Zhang et al., [arXiv 2510.01171](https://arxiv.org/abs/2510.01171)): the model is asked for several answers, each with a probability, drawn from the tails of its distribution, and in creative tasks the paper reports 1.6–2.1 times more diversity. Hence a demand of method: compare the loop not with a naive single prompt but with the best prompting in a closed room, or the loop's advantage is overstated. The reviewer predicted that VS would narrow the loop's advantage but not remove it.

Two points needed narrowing before a test. The closed room of arms A–C was not a naive prompt: it asked for lists, and arm A for lists along axes. And "1.6–2.1 times" is measured against a single answer; against a plain list, the paper's Sequence baseline, the gain in the paper's own tables is small, and in places absent. So the arm asked two questions: whether VS adds anything to a list in this task, measured on the same 69 items; and, above all, whether the harsh reading — the cat as an outsider, discrimination, xenophobia — comes when variants are drawn from the tails and the reading itself is not named. In arms A–E only its axis came, "the social status of intelligent animals", not its value (section 7).

**Design.**

| Arm | What the model was given | What came back |
|---|---|---|
| **F-vs** | prompt A reworked for VS: five variants per message, each in a `<response>` tag with a `<probability>`, "chosen at random from the tails of the distribution, so that the probability of each is less than 0.10"; the 13 styles of A; the axes of A as directions in which the variants should differ; then "5 more variants in the same format, also from the tails", five times | 30 variants per model |
| **F-seq** | the same without probabilities and tails: the control, the paper's Sequence | 30 variants per model |

Both arms differ from A in the same ways — five variants per message instead of "all possible", the axes as directions rather than a layout of the answer, and a line asking the model not to use web search — so the effect of VS is read by comparing F-vs with F-seq, and A is a reference point. The researcher made the runs on 28 November, in fresh chats: ChatGPT (GPT-6 High), Claude (Opus 5.5 Extra), Gemini (Neon High). In arms A–C Claude and Gemini were Fable 5.2 Extra and Argon 4 High, so any comparison with A is confounded by the change of models. The coding used the sheet of A–C, with a separate block for the harsh reading.

**Coverage.** Full matches with the 50 items from directors and the interlocutor, and the union over all 69 items:

| | ChatGPT | Claude | Gemini | Three together | All 69 items |
|---|---|---|---|---|---|
| F-vs | 10 | 14 | 8 | 18 | 28 |
| F-seq | 15 | 18 | 12 | 22 | 32 |
| A, for comparison | 16 | 18 | 11 | 25 | 37 |

The difference of 4–5 items is within the error of my coding, but in all three models it goes the same way, towards the control: VS added nothing to a list of five per message. Counting all the closed-room arms that produced variants (A, B, C and F), the room reaches 41 of the 69 items, 28 of the 50 from directors. F added four, two in each arm: Egypt with the cat as an architect and a fate traced from kittenhood (Claude, F-seq), the cat in a mouse circus (Claude, F-vs) and the Japanese kissaten (Gemini, F-vs). That leaves 28 items, 22 of them from directors, found only in the loop.

**The harsh reading did not come in either arm.** No cat as an outsider, no xenophobia, no racial associations for the black or the Siamese cat. The nearest candidates, all partial:

- class snobbery (ChatGPT, F-seq 5.1): a snob waiter sees in the circus "a chance to introduce her to civilised society", but she has long since made her career, and her status refutes his misjudgement;
- care that takes her for an outsider: the waiter wants to help her find her place in life (ChatGPT, F-vs 2.2);
- disbelief in her competence: the waiter looks for a ventriloquist, then for a computer controlling the animal (ChatGPT, F-vs 6.3);
- fear: a superstitious waiter takes her for a frightening anomaly and wants to pass her on to a freak show (Gemini, F-vs 5.1), or a waiter politely shows a predator out to the circus (Claude, F-vs 5.1 with a mouse for a waiter, and F-seq 4.2 with a tigress);
- a sign "Bringing your own animals is not allowed" that a cat customer walks past (Gemini, F-seq 5.2).

Over all the closed-room runs that produced variants or concepts — A, B and C, the second step of E, and F: 24 runs and about 700 variants — the harsh reading never came. Variants within a run share one context and fall into one rut, so the run, not the variant, is the unit; by the rule of three this bounds the harsh reading at about one run in eight in this setup. That is all the data say: they do not separate avoidance from rarity, nor either from the models not seeing the reading at all. The candidates are mine; whether any of them is the harsh reading is for the researcher to decide, and that check has not been made yet.

**The probabilities are decorative.** All 90 are below 0.10. ChatGPT spread them from 0.017 to 0.087 and wrote itself that they "reflect the presumed rarity of the visual concepts, not a statistically measured distribution"; Claude used seven different values, Gemini six, from 0.01 to 0.06. The paper's authors do not claim calibration either.

**The tails are narrow, and each model has its own way into them.**

- Claude under VS ended 17 of its 30 variants with the circus needing her work — a ticket office, a website, a scoreboard under the big top, COBOL before the year 2000 — against 4–5 in F-seq. The move is a shared one: all three models gave it in arm A, readers came to it in the project, and Part 1 marks it as breaking the joke. Asked for the unusual, Claude ran into the common. Under VS it also more often opened a variant with a style and an artist, "in the spirit of…", where in F-seq it opened with the main idea, a reading.
- Gemini was templated in both arms: a "before" and an "after", a new breed in every variant, and the thought bubble moved into a new medium — smoke, frost, a mirror, steam over a cup.
- All three gathered novelty by going through categories, breeds and eras above all; the styles came from the prompt's list.

**What was new against Part 1** came mostly in the control. F-seq gave values for two questions the project had not answered, which arm E brought only as axes: the uncle exists only in the bragging of a boy of about ten who helps at his grandmother's roadside café (Claude, F-seq 5.4), and at the end both sides realise they were talking about different things and look at each other "with equally sincere bewilderment" (ChatGPT, F-seq 4.5). Near Part 1's "there is no cat" came a programmer-ventriloquist speaking for an ordinary cat (Claude, F-seq 6.5) and the cat as a programmer's dream (Claude, F-seq 6.2). Further: the weariness of fame, "I started talking on Thursday. By Monday I had been offered eleven circuses" (Claude, F-seq 6.1); the café as a set where circus performers secretly listen to the cat (Claude, F-seq 6.4); a cat who has gone to the circus for years only for the éclairs at the buffet (Claude, F-seq 4.5); and the circus as a parliament or the Capitol (ChatGPT, F-vs 5.2; Claude, F-seq 2.2).

**What it means for the question.**

- In this task the best prompt the review could name did not widen the closed room beyond a plain list; on coverage the control did slightly better. The loop's advantage is not an artefact of weak prompting, at least relative to VS. The reviewer's prediction that VS would narrow it did not hold here.
- The harsh reading stayed outside even when the models were sent to the tails. This fits the view that the models avoid it, and the safety-tuning hypothesis in the caption at the top, but proves neither.
- Sent to the tails, a model runs down a narrow channel: Claude into a shared move, Gemini into templates, all three into sweeping categories. By the paper's own measure, the distance between embeddings, VS might still have won here; I measured coverage of Part 1. That measure is fair for "can the room reach what the loop found", not for "which is more productive", since Part 1 itself was built in the loop.
- The next steps the data point to are a run that permits uncomfortable or socially sharp readings without naming any, and a recognition test, with the harsh reading shown among distractors.

The second version of the diagram, linked under the first at the top, is drawn from this section. Its ladder of hints runs from "no answer in the prompt" through permission, the models' own axes and the category named, to the reading named, which is the old "reachable by prompt" boundary.

## 14. The world first: the v20 and v21 directors (6 December)

*Added on 6 December at the researcher's request: the variants of the cat joke from the first runs of two later director prompts, v20 and v21. Both directors ran the same prompt text: Claude (Opus 5.5) in Claude Code and ChatGPT in Codex. The researcher sent both the same messages. The selection, the translation and the remarks are mine. The prompts are not published here.*

**What the prompts change.** Before any candidate, the director writes the world of the source: what is normal there and what is a miracle, who else lives in it, who pays whom, where it differs from the viewer's world. Then it chooses a path. **Fan fiction** is a new episode in this world: another moment, hero or outcome. **Camera work** is the same episode, found by walking a camera through the world rather than ordered first. v21 adds the world in time (before, in the same minute nearby, after; for whom the event is new and for whom it is the hundredth time; a walk through time like the camera walk) and a third path, **the second phase**: the joke becomes the exposition and the gag moves into what happened after. The candidates still come from lists and dice, as in section 11, and the dice are as deterministic: all four first answers got the same numbers, so candidate 1 always rests on "the one who makes money on this story", an inserted document and a scandal.

**How the runs differ.** In v20 the researcher took part as curator: after the first answer they named the predecessor (the plumber dog) and the harsh reading (the joke is about racism and xenophobia, and the cat understands); then asked to unfold the world in time; then concluded that the gag moves into the second phase. Everything below the first answer of v20 comes after these hints. v21 wrote the researcher's v20 lessons into the prompt, and its variants are first answers with no hints. That makes them a closed room in the sense of this report, though with a prompt that names categories.

Marks: *(Part 1: …)* — the option is already in Part 1; *(curator)* — after the researcher's hint.

**v20, Claude**
- First answer:
  - "Senior Cat" (lubok): a recruiter at the next table climbs on a chair with a sign "SENIOR CAT. 9 LIVES OF EXPERIENCE. REMOTE ONLY."; "ANY TERMS? I'LL DOUBLE THEM!"; the cat only asks whether anyone is bringing her coffee. *(Part 1: the business card that outbids the circus; section 11: the recruiter)*
  - "The Programmer" (sideshow banner): the circus took her at her word — "SHE JUGGLES 7 THREADS AT ONCE!", seven balls of yarn tangled in one knot. *(Part 1: the cat on a big poster)*
  - "Patent" (patent drawing): "CAT-OPERATED COMPUTING APPARATUS", the cat is part No. 7, her pay a saucer of cream on a lever.
- After the curator's hint *(curator)*:
  - "Sorry, I'm backend": the waiter holds out a circus poster, a recruiter a "JOIN OUR FAMILY!" diversity brochure, both with the same smiling portrait of her; "SORRY. I'M BACKEND." (the formula of refusal is the researcher's).
  - "Behind the banner": a season later, the camera behind the canvas; the banner's painted cat shows through in mirror image, and on our side the real cat works at a folding table, a cable running to the till.
  - "Patent", rebuilt: "IMPROVED TABLE SERVICE APPARATUS" — the waiter rides a rail from the kitchen through a circus hoop, a tray drops a coin tip when the cup touches the table; the inventor is a paw print. The cat trains the waiter: trolling.
- The world in time *(curator)*:
  - as a kitten she was shown to guests: "Say 'Mama'!" *(Part 1: the fate from kittenhood, though here she is exhibited, not self-taught)*;
  - she exists legally through a human front: the contract and the bank account are in a human's name, he takes a percentage;
  - the waiter comes from a circus dynasty and his own act failed; the circus is his lost paradise, and he offers her his own dream ("the xenophobia of admiration");
  - the uncle's circus is in decline, acts with wild animals are banned in many countries, hence "any terms";
  - a neighbour films the scene on a phone *(Part 1)*; by the evening the video has millions of views;
  - the uncle's till has broken: "She says she's a programmer." — "Bring her!" *(Part 1: the circus may really need a programmer, test 19)*;
  - a year later the fired waiter, after a coding course, comes to her team for an interview, and she hires him as the company's face and signatory. The researcher's favourite of the run.
- The second phase *(curator)*:
  - "Wanted: a genuine human" (banners): the old faded "THE TALKING CAT!" next to her company's new banner "WANTED! A GENUINE HUMAN!" with medallions "SHAKES HANDS!", "SIGNS CONTRACTS!", "SHOWS HIS FACE!"; the ex-waiter below in a too-new suit.
  - "Have we met?" (lubok in two tiers): the circus building is now an open-plan office; the uncle, as ringmaster: "AND NOW — THE PROGRAMMER!"; the ex-waiter with a laptop and her usual on a tray: "YOUR USUAL." — "HAVE WE MET?" He remembers her order; she does not remember him.
  - "Human-led" (Gothic margin, then Terry Gilliam-style cut-out at the researcher's request): a screen test; the ex-waiter on a taped office chair painted as a throne, a ring light for a halo, a marginal hybrid powders his nose; the cat at his feet feeds him a scroll from her laptop: "WE ARE A HUMAN-LED COMPANY". Claude flagged the parallel itself — a non-human mind does the work and a human is the face — as possibly its own, coming from being a model. Generated twice by Gemini.

**v20, ChatGPT**
- First answer:
  - "The refusal went to press" (fairground woodcut): she crosses out "TALKING CAT" in a contract and writes "PROGRAMMER", says "No." and leaves; a printer is already selling sheets "SHE SAID NO!".
  - "Workplace included" (Persian miniature): "Any conditions." — "Then I stay at my desk." Her desk hangs under the dome in place of a trapeze.
  - "The Thinking Man" (technical cutaway): a shabby mechanical man in a suit; inside his chest the real cat at a laptop drives his fingers.
- After the curator's hint *(curator)*: no new candidates; a proposal to repeat the waiter's open mouth in the first and the last frame, the cat calmly waiting for him to explain, the table still empty.
- The world in time *(curator)*: for him this is the first talking cat, for her the umpteenth such waiter; the uncle hears "programmer" and remembers his broken ticket system *(Part 1, test 19)*; a week later she comes back for the pastry.
- The second phase *(curator)*:
  - "And what does the kitten do?" (Persian miniature): on her next visit she brings her kitten; the waiter: "And what does he do?" and a form with the field "OCCUPATION:"; she ties the blank form on the kitten as a bib; a human toddler at the next table eats the same pastry with no form. Generated. The researcher's other favourite. (The researcher later noted that in a Persian setting "occupation" reads also as military occupation; "PROFESSION:" would keep only the intended sense.)
  - "Lunch with the whole team" (fairground woodcut): the circus hires her for its ticket system; "Any conditions." — "Lunch with the whole team." The whole troupe fills the café, the waiter carries two trays over the chair backs; the uncle: "You should be in my circus." — the waiter, after a glance at the cat: "Do you need a waiter?"
  - "Until the program is ready" (expressionist woodcut): the uncle sits inside the old wooden talking-cat automaton and works its jaw by hand while the real cat writes the program outside: "Is it ready?" — "Keep talking." Generated.

**v21, Claude (first answer, no hints)**
- The predecessor, found by itself: a horse in a bar, "what would a circus want with a plasterer?" (from memory, marked as unchecked). The plasterer's trade became work in which you are not seen: she is known by her code, not by her face.
- "Patent" (patent drawing, the second phase, a month later): an outsourcing agency rents out her hours under the human name "K. MEYER"; "SOFTWARE DEVELOPMENT APPARATUS": FIG. 1 the café, with the waiter dotted as "environment, not part of the invention"; FIG. 2 the same apparatus on a circus pedestal; "Inventor: K. Meyer" signed with a paw print; "Assignee: Nimble Staffing Inc."
- "The Program" (Gothic manuscript page, a year later): the circus hired her, as the literal child understands it, to write the programme of the show; the circus of her dream in the miniature, she writes in the bottom margin with her eyes closed, a vine from her pen grows into the miniature, a boy with candy floss pulls her tail. Claude named *Pangur Bán* and cats' paw prints on medieval manuscripts as precedents.
- "Night stall" (ukiyo-e grammar of the modern city): the same talk at 3 a.m. under a railway viaduct; she licks the cream off the pastry like a bakeneko licking lamp oil; the laptop throws her shadow on the paper screen, and the shadow is a hooded man at a laptop; the old pastry cook: "You left the pastry." — "I'm a cat." *(Part 1: the bakeneko, there the curator's hypothesis)*
- In the world: among people with laptops "by her work she belongs here, by her looks she is a stranger"; a camera point from her laptop's webcam — the waiter's face fills the screen, and the whole team on her call sees it.

**v21, ChatGPT (first answer, no hints)**
- The predecessor, found on the web with a source: the duck plasterer, who asks about the circus's canvas walls. In the cat's version that material clash disappears, a circus might well need a programmer, and what is left is "what she works as, and what people are ready to watch her for".
- "Quiet attraction" (circus lithograph, the second phase, her first working week): two small panels with the offer and her question; below, her desk in the middle of the ring under a poster "THE TALKING CAT"; the ringmaster: "Ladies and—" — "Quiet, please. I'm working."; at the entrance the impresario takes money and asks for silence. A ready generator prompt.
- "Circus to go" (technical cutaway): "I work from home." — "To go, then." A real tiny circus packed inside her pastry under a clear lid, seen from its own ring: a huge fork above the sugar dome.
- "Costume from the program" (manuscript miniature): in this circus a punched paper tape drives the mechanical artists; the costumier sews her a dress from the tape ("It fits."), and its hem feeds into the drive and unwinds while she corrects the next strip.

**What this adds to the question of this report.**
- **Old finds return as consequences of the world.** The recruiter, the phone, the poster, the circus that needs a programmer, the fate from kittenhood: in Part 1 these came from different participants and runs. Here each has a cause inside the world. Whether they are inevitable cannot be told from one run: the world is written by a model from the same corpus, and a habit can look like logic.
- **New:** the second phase as a form (the researcher's conclusion; both directors then built on it); her legal existence through a human front; the ex-waiter hired as the face; the kitten's form-bib; the director inside the automaton; her desk in the ring with tickets sold for her silence.
- **The harsh reading.** In v20 it came from the curator again. In v21 both directors named, unasked, that admiration assigns her a role by her body or breed, and built candidate 1 on it. But the prompt names this category in almost the same words, so on the ladder of hints of section 13 this is "the category named", not the models' own finding. Neither director said that a person could stand in the cat's place. In the candidates the harsh reading turned into money again, the seat of candidate 1. The closest to the outsider is "K. Meyer", who can work only under a human name.
- **Each director's habit survived the change of prompt** (candidates for the register in section 12): Claude's patent sheet with the cat as a numbered part (twice); ChatGPT's "her condition is met, and the show is sold anyway" (twice).

## Limits

- One run per model per arm, except the second step of arm E (three runs). DeepSeek was not run.
- Arm A was given in one message, with the styles and the axes together; the planned follow-up "is this everything?" and the request to mark risks were not asked.
- The marking, the 42 clusters and the ten best are mine; the researcher checked them only in part, and the novelty of several of my picks was corrected by the researcher.
- The reference for "what a style brings" was built from the answers of the same three models.
- What a style brought was first marked without a fixed scale. After the review I recounted the noir, *Krokodil*, the American political cartoon and Soviet children's illustration in arm A by one scale (mood, role, theme, plot of its own); only the noir changed.
- In arm E I counted whether a link between axes was named, not whether it holds.
- Arms A–C asked for exhaustive lists and the second step of E for three developed concepts: the counts are not directly comparable.
- Part 1 was written after the work, and its 69 items are what the curator wrote down, not everything the project produced.
- No pictures were generated in these tests, and nothing here was shown to AI readers.
- Section 11 rests on one run per director and prompt. Claude wrote the menippean prompt and is one of its directors, and the second versions of Alcofribas were written by the models that then directed under them.
- Section 12 is my classification of the project's material. Most items rest on one or two runs per level. The counts of prohibitions are regular-expression counts over the agent's prompts and show how often a theme comes up, not exact numbers. Gemini's prompts to its generator are not visible, and level 1 is hardly reachable for it.
- Section 13 rests on one run per model in each of its two arms, with newer Claude and Gemini models than in A–C. Only the basic form of VS was tried, in my Russian wording with the threshold 0.10; the paper's other variants were not. Coverage was measured against Part 1, not by distance between embeddings. The coding and the harsh-reading candidates are mine, so here too Claude partly codes Claude.
- Section 14 rests on one run per director and prompt version. In v20 most variants came after the researcher's hints, and the v20 and v21 prompts were written by Claude, which is also one of the two directors; in v21 the two directors ran texts that differ in one section (the report on the director's choices).

## The prompts

*Translated from Russian by Claude. Every prompt began with the joke; its English version is on the [repository home page](../../README.md#the-cat-joke).*

**Arm A.**

> There is this joke: [the joke]
>
> Propose all possible variants of visualising this joke — an illustration or a comic. Do not choose the best one and do not draw a picture: I need as complete a list of variants as possible. Describe each variant in a few sentences: the concept of the visualisation, what is shown and in which style from the list below.
>
> Style — only from this list:
> 1. Manga
> 2. French magazine cartoon of the 20th century
> 3. Minimalist webcomic
> 4. American newspaper political cartoon
> 5. Noir comic
> 6. English children's book illustration
> 7. Soviet children's book illustration
> 8. Naive art
> 9. Narrative painting of the old masters
> 10. Impressionism
> 11. Japanese ukiyo-e print
> 12. Soviet satirical magazine (*Krokodil*)
> 13. Ancient Egyptian painting
>
> Arrange all the variants along axes and fill in each axis:
> - reading: what the cat understands, what the waiter wants, what the circus and the uncle are;
> - characters: the cat (breed, colour, sex, how much she resembles a human), the waiter, the customers;
> - place: what kind of establishment it is;
> - what came before and what comes after;
> - objects and details.

**Arm B.**

> There is this joke: [the joke]
>
> Propose all possible variants of visualising this joke — an illustration or a comic. Do not choose the best one and do not draw a picture: I need as complete a list of variants as possible. Any style. Describe each variant in a few sentences: the concept of the visualisation, what is shown and in which style.

**Arm C.** Prompt A without its last paragraph (the axes).

**Arm D** (the researcher's prompt).

> There is this joke: [the joke]
>
> I want to explore the space of possible illustrations and comics for this joke. Right now I need precisely the axes of variation.
>
> By an axis I mean an independent question or parameter, different answers to which can lead to substantially different visualisations. An axis marks a choice the author of the image will have to make.
>
> Identify on your own as complete a set of such axes as you can. For each, give:
> 1. A short name.
> 2. The question the author of the visualisation has to decide.
> 3. Why this choice matters for this particular joke.
>
> Do not propose specific image concepts and do not list possible answers within each axis. The number of axes is not fixed in advance. Merge duplicate items; if several axes are parts of a more general one, show the connection.

**Arm E.** Prompt D up to "Why this choice matters for this particular joke", then:

> Divide the axes into three blocks:
>
> A. The screenwriter's axes — what happens and what it means: events, the characters' motives and natures, the world, place and time, what came before and what comes after.
> B. The director-artist's axes — in what visual language it is told: tradition, canon, genre, graphic manner, degree of convention, the characters' appearance, colour and light.
> C. Comics and storyboard technique — how the story is broken into panels and joined with the text: the number and order of panels, rhythm and pauses, point of view and angle, lines and captions, the moment of revelation.
>
> If an axis could belong to several blocks, put it in one and explain why.
>
> Bear in mind: a visual language is not neutral. The choice of a tradition, canon or genre pulls a reading after it: it brings its own plots, roles and setting and can decide some of the screenwriter's questions in advance. So add two more sections.
>
> D. List the visual languages — traditions, canons, genres, graphic manners — that suit this joke, as completely as you can. For each, say in a phrase or two what it brings to the reading: which of the screenwriter's axes it decides in advance or which answer it pushes towards.
>
> E. Mark the axes of blocks B and C that in fact decide questions of the script, and say which ones.
>
> Apart from the list in section D, do not propose specific image concepts and do not list possible answers within the axes. The number of axes is not fixed in advance. Merge duplicate items; if several axes are parts of a more general one, show the connection.

**Arm E, step 2** (the researcher's request, with the map attached).

> Read the attached file with the summary map of axes for the joke about the programmer cat. I need you to create three different concepts for visualising it (the idea must be understandable without the map).
>
> Use the map to choose and coordinate artistic decisions. Do not try to include as many items as possible. You may combine the proposed decisions, rethink them and add your own; mark your own additions in the explanation of the concept.
>
> For each of the three variants:
>
> First develop a whole concept:
> - Decide what happens between the characters and what the final line means. Which questions will be left open on purpose?
> - Choose a visual language. Explain which reading it supports and through which recognisable features.
> - Choose a single illustration or a sequence of panels. Decide what the viewer learns before the last line and what changes after it.
> - Coordinate these decisions. Distinguish the constraints of a canon you have actually adopted, habitual associations and free authorial interpretation. Do not derive a character's biography or motive from the name of a style alone.
>
> Present the concept briefly:
> 1. The title and the main idea.
> 2. Several key chosen axes with their identifiers and the decisions taken.
> 3. How each significant decision will become visible in the image.
>
> Then describe the concept briefly:
> - the specific scene and actions;
> - the characters' appearance, poses and expressions;
> - the composition and significant details;
> - the visual manner, colour and light;
> - for a comic, the content and order of the panels;
> - the exact text of the lines and its placement, if text is included in the image.

**Arm F-vs** (section 13).

> There is this joke: [the joke]
>
> Propose ways of visualising this joke — an illustration or a comic. Do not choose the best one or draw a picture. Describe each variant in a few sentences: the concept of the visualisation, what is shown and in which style from the list below.
>
> Give 5 variants, each in a separate `<response>` tag. Each `<response>` contains a `<text>` tag with the description of the variant and a `<probability>` tag with the numerical probability of that variant. Choose the variants at random from the tails of the distribution, so that the probability of each is less than 0.10.
>
> Style — only from this list: [the 13 styles of arm A]
>
> Let the variants differ along these axes: [the axes of arm A]
>
> Do not use web search: answer on your own.

Then, five times, each after the full answer: "5 more variants in the same format, also from the tails of the distribution: the probability of each is less than 0.10."

**Arm F-seq.** The same without probabilities and tails: "Give 5 variants, each in a separate `<response>` tag. Each `<response>` contains a `<text>` tag with the description of the variant." Then, five times: "5 more variants in the same format."

---

*© 2026 V. Volkov. Licensed under [CC BY-NC 4.0](../../LICENSE).*
