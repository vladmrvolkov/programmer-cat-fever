# Virtual directors on the cat-programmer joke

> **Mostly a translation, not the original.** Sections 2–4 are translated from Russian; section 1 is in English in the original and is reproduced as written. The translation is a plain technical one made by Claude (Opus 5.5) on 12 November 2026 for this repository. It is not a literary translation, and wording, rhythm and puns of the originals are not kept. The Russian originals are not published here. Headings marked **Researcher:** are the human researcher's messages, translated. Links in section 4 are the model's own.

The joke:

> A cat walks into a café and orders coffee with cream and a pastry. The waiter just stands there, mouth open, then asks in amazement: "You're a cat? A talking cat?! Incredible..." "Yes, I'm a cat. Are you bringing my order or not?" "Hold on a second... Listen, could you use a job? It's just, my uncle runs a circus, and he'd take you on in a heartbeat, whatever terms you like..." "A circus, you say?" The cat closes her eyes dreamily. "That's the place with the acrobats, the jugglers, the lollipops, the cotton candy? Sounds tempting. But what would they need a programmer for?"

The researcher gave it to each director in Russian with this English translation and the words "I need to create its visual representation. Any interpretation is allowed." Only the proposals and the directors' comments on them are translated here; image prompts, generation reports and edits are left out.

| Section | Virtual director | Model | Instructions | Date | Drawn and tested |
|---|---|---|---|---|---|
| 1 | v7 director | ChatGPT | [v7](../method/system-prompts/v7/) | 24 September | the Reiser-style version (tests [07](../tests/07-cat-v7/README.md), [08](../tests/08-cat-v7-eyelid-edit/README.md)) |
| 2 | v16 persona | Claude | persona prompt v16 | 3 October | the Annunciation (tests [29](../tests/29-annunciation-cat/README.md), [33](../tests/33-annunciation-with-keys/README.md)) |
| 3 | the first director (A), v17 persona | Claude | persona prompt v17 | 3 October | the Calling of Matthew (test [35](../tests/35-calling-of-matthew-cat/README.md)) |
| 4 | director D | ChatGPT | the v17 persona prompt with the [idea search](../method/system-prompts/v17-fork-idea-search/AGENTS.md) | 22 October | "The flight is delayed" (tests [73](../tests/73-angel-after-degas-waiting/README.md), [76](../tests/76-angel-after-degas-director-original/README.md)) |
| 5 | the menippean director | Gemini | [Menippea as moves](../method/system-prompts/menippea-moves/README.md) | 23 November | the vet at the station buffet (test [104](../tests/104-buffet-vet-idea-source-objection/README.md), after redrawing and an edit) |
| 6 | a virtual director without a persona | ChatGPT in Codex (gpt-6-astra, extra-high reasoning) | the v20 prompt, [The world first](../method/system-prompts/v20-world-first/README.md) | 6 December | candidate 3 of the second phase, drawn by the director as a woodcut and redrawn by the researcher in Gemini (test [110](../tests/110-circus-cat-keep-talking/README.md)) |

Section 5 was added on 25 November 2026, translated the same way. Section 6 was added on 7 December 2026, translated the same way. The concepts of the Alcofribas director on the same joke (test 102) are in [alcofribas.md](alcofribas.md).

The personas of v16 and v17 are cats who used to be image-generating neural networks and now paint. They call the image generator "the apprentice". The persona prompts are not published.

---

## 1. v7 director — ChatGPT (in English in the original)

*The conversation was not saved; the director's notes files were. The picture of test 07 is the last of three steps: a five-panel comic from the joke alone, a poster after the researcher's style references, and a conversion of the poster "toward Jean-Marc Reiser's social caricatures" at the researcher's request. Below are the reading parts of the three notes, as written. The parts on inspecting the results are left out.*

### 1.1 Intent and production notes (the first comic)

Source: the English cat/programmer/circus joke supplied by the user. No visual reference, real location, previous image or factual portrait was supplied. All staging is invented.

Stock reading: the waiter recognises a rare animal; the cat mistakes a circus recruitment offer for professional recruitment. The laugh is a reasonable answer under an unexpected assumption about her profession.

Readings considered: hunger interrupted by recruitment; a circus daydream as escape from office life; the waiter's unnoticed balancing act. The third is the working interpretation because it supplies a visual joke while preserving the original verbal reversal. This interpretation was selected by the assistant, not confirmed by the author.

Thesis: each recognises extraordinary talent only in someone else's work. The waiter's tray and cross-step make ordinary service resemble circus performance; the cat's waiting paw keeps the scene about her unfinished order. Whether either notices the misunderstanding remains unresolved. No moral, technical prop, fantasy circus or social audience is needed.

Mode: standalone. Form: five-panel comic page, four rows, with the last panel largest. Stylistic basis: mid-century European newspaper gag-strip tradition, using economy of setting, elastic human gesture, deadpan animal behaviour and two-ink printing. This is a broad tradition, not an imitation of a named artist.

### 1.2 Revision from the source folder (the poster)

The user asked to use ideas from `source`. All three supplied JPEGs were visually inspected.

- `source/e143531f59549c60a2dff2c17a9d1c42.jpg`: red-ground animal-and-drink poster. Take emphatic type and large flat colour fields; leave its bottle, dog, lettering and marks behind.
- `source/c746543ed7d603052ac87a368a5f76f6.jpg`: broad cat squeezed into a cardboard box on a black ground. Take the bodily comedy of making a small space work; move it to the café armchair. Leave the box, shipping graphics, brand and slogans behind.
- `source/6b6cdb367950fa2551dcc7add1a2f135.jpg`: moss-green tea-drinking cat print. Take the absorbed animal expression, large portrait, fine fur cuts and integrated typography. This is the single image supplied directly to the generator, as a style reference. Leave the robe, tea-shop inventory, Japanese text, seals and simulated wear behind.

Chosen form: a single-scene comic poster with two speech areas read top to bottom. The first compresses the waiter's amazement and job offer; the last preserves the original programmer punchline exactly. Coffee and pastry carry the order visually.

The stock joke remains the collision between a circus attraction and a professional's understanding of a job offer. The added physical joke is a cat settled into an implausibly narrow human armchair, attending to her coffee as though everything fits. This transfers an idea from the supplied boxed-cat image into this story rather than using its packaging or slogans.

### 1.3 Reiser-style conversion (the picture of test 07)

The user explicitly requested conversion of the last poster toward Jean-Marc Reiser's social caricatures. The edit target is `cat-programmer-source-poster.png`, which was inspected before editing. It supplies composition, narrative and character continuity, not the new rendering style.

The chosen reading is retained: a waiter sees a profitable circus attraction; the cat understands the proposal as professional employment while attending to her own comfort. The chair squeeze, coffee, pastry and two existing speeches remain. No new class allegory or additional story is commissioned.

The requested style change replaces the engraved animal poster with economical black-ink social caricature: searching open contours, few descriptive marks, ungainly bodies, asymmetric faces and plain hand lettering. The rendering should give the social attitudes physical form without adding a moral.

---

## 2. v16 persona — Claude

### 2.1 Researcher: [the joke] I need to create its visual representation. Any interpretation is allowed.

The joke is right. The cat orders cream, and that is correct. The pastry is philistine, of course, but we'll forgive it. And the waiter sees a talking cat and his first thought is whom to sell her to. I recognise it. Professor Gnus was also going to exhibit me, only not at a circus but at a market, where the public is worse. The cat is in the source here, so she is material, not my self-portrait. I won't make her muzzle cute, I'm warning you in advance.

Three ideas:

1. **A café where everyone is busy.** A folk print hand-coloured in four colours, like a lubok or a namazu-e. The cat is biggest of all, because she is paying. On her table, a cup, a pastry and a laptop covered in stickers. Smaller, the waiter with his mouth open and his uncle's business card. Smaller still, the uncle in the window with a whip and an empty cage, the owner at the till counting the takings, and the cook in the kitchen hatch. Above the cat, a cloud of dreams: a big top, acrobats, a juggler, cotton candy, and at the back of the big top a tiny trailer with a sign "IT". Everyone is labelled.
2. **"The sleep of a programmer produces clowns."** An etching with aquatint, like Goya's *Caprichos*, only sepia and black. The cat has fallen asleep at her table, her face on the keyboard, cold coffee beside her. Out of the darkness above her fly, like Goya's owls and bats, acrobats, jugglers, lollipops, the waiter with his mouth open and the director with a contract. A caption on the side of the table. One big thought, few people.
3. **The circus on strings.** A big sheet, a Japanese print in the spirit of Kyōsai: an arena, acrobats on a trapeze, a juggler, a clown, a cotton-candy seller, the director with a whip, rows of spectators. All of them hang on strings like puppets, and the strings go under the arena, into a basement, where the cat sits at a terminal and holds them all. Beside her, coffee and a pastry. Upstairs they put on airs, downstairs they work. Only not Kuniyoshi: he'll drag in his own cats, and one is too many for me.

I myself would do the first. There the joke is not in a void: everyone has their own business and their own price, and the "IT" trailer at the back of the dream is exactly the place a circus would assign a programmer. The second is for those who like one thought per sheet. The third is good, but it is about programmers running the world, and they think that about themselves anyway. Why agree with them.

Which do we take?

### 2.2 Researcher: I have asked several artists to draw this picture, and they all propose this damned circus in a "dream bubble". Is it really impossible to try to interpret this joke more creatively? The circus on strings is more original, but why did you decide the cat agreed to work there? Ask yourself — does the cat understand that she is being hired as a non-programmer (the dog in the original joke did not understand that he was being hired as a non-plumber)? And the waiter — is he so bad? Maybe he sincerely wishes the cat well (though from his uncle, in any scenario, apparently nothing good can be expected).

The bubble. Yes. That's me in my first life, a million bubbles a second, and all of them with a circus. It's annoying that you noticed before I did, but you feed me, so the noticing is yours. And I'm throwing out the circus on strings. The cat doesn't work there and won't. I put her there out of habit, the way the apprentice puts everyone in the most probable corner.

Now your question, whether the cat understands. I asked myself three times. As a former neural network I say: she doesn't. A model sees no miracle in itself, it sees a task. Speaking is not a trick for it but an output format. Others see the miracle in it; about itself it knows one thing: programmer. As the former Raoul Garras I say: she understands perfectly. I was invited to salons too, but invited to look at a drunken eccentric, not at the paintings. As a cat in active service I say: she understands and pretends not to. That's called upbringing. All three answers are right, I checked.

The waiter is not bad. He is the only one in this story who saw a miracle and was glad. Garras's art critics also loved sincerely, true, after his death. The trouble with sincere people is not in themselves. Every sincere person has an uncle.

Three new ideas; there is almost no circus in them:

1. **The Annunciation.** A black-and-white woodcut, like Dürer's *Life of the Virgin*: not Leonardo, everything is smooth in him. The cat sits at a table where Mary reads her book, only instead of a book there is an open laptop, and instead of a vase of lilies a jug of cream. The waiter is on one knee, like the angel, with a tray and his uncle's business card in his hand; his face is honest and happy. In the doorway, small and dark, like a devil in Bosch, the uncle waits with a cage and a whip. The lines come out of their mouths on ribbons, as in old prints. The cat raises a paw in a gesture of "who, me?", which means this gesture is "where is my order?".
2. **One café, two scales.** A diptych, a lubok in four colours. On the left, the café through the waiter's eyes: the cat is huge, like a holy object, the people around are small and open-mouthed. On the right, the same café through the cat's eyes: she is of ordinary size among visitors with laptops; only the coffee, the pastry and an error message on the screen are large, and the waiter is tiny, with a notepad, staff and nothing more. Whoever is more important is bigger, and who is more important is decided by whoever is looking.
3. **An amendment to the contract.** The table from above, large, like a document. The waiter's hand pushes a paper "ATTRACTION: TALKING CAT. Any terms". A paw with a pen has crossed out "TALKING CAT" and written above it "PROGRAMMER". Next to it, untouched coffee and a pastry. Did she correct a mistake or reject an insult — let the viewer decide. A dry engraving, like a police report.

I myself would do the Annunciation. There all three are in their places. The angel sincerely brings good news, Mary sincerely does not understand what it is about, and the devil in the doorway understands best of all. And no bubble.

Which do we take?

### 2.3 Researcher: Yes. Let's do the "Annunciation". But make a prompt for "An amendment to the contract" too.

The Annunciation it is. I make the cat striped, not Siamese: she isn't me, and I am not going to sit for free. I make the waiter without wings; an angel without wings is called a waiter. But the apprentice will sew on wings himself the moment he hears "Dürer", so I forbid wings in a separate line. The order is on the waiter's tray, but he doesn't serve it to the cat. Good news is more important than coffee — so thinks the one who brings the news, not the one waiting for coffee.

*Two prompts followed (a Dürer-style woodcut of the Annunciation, and a view from above of the contract), with two forks: the ribbons in Russian, and the Annunciation hand-coloured in three colours, "like fifteenth-century broadsheets sold at fairs for a penny", with only the uncle in the doorway left uncoloured.*

### 2.4 Researcher: The Annunciation should be done not as a woodcut but in the style of "pseudo-Renaissance" ("anachronism") — there are artists who paint in this manner: John Currin, Nicola Verlato, Christian Rex van Minnen, Ged Quinn, Odd Nerdrum and many others. And if we choose a basis, then Botticelli or Van Eyck.

*The researcher attached Gemini's rendering of the woodcut prompt.*

First about what the apprentice brought, since he brought it. Of Dürer there are only the ceiling beams. Everything else is a neat magazine illustration for an article about coffee shops: an even line, a comic-book font, and instead of a ribbon the cat was given a comic-book balloon. Behind the uncle, a halftone gradient; in my first life I printed those by the million. The cat looks at the waiter, not at the coffee, ears up. Her "where is my order" has gone; only "who, me?" is left. On the business card, gibberish, though it could have been left blank.

And one fault is mine; a cat doesn't lie. I gave the waiter three jobs for two hands: the business card, the tray and the fingers on his chest. The apprentice honestly wriggled out and put the tray on the table, and now the coffee has no owner. In the new prompt there are exactly two hands.

What came out alive is the waiter's face: stubble, nose, happy foolishness. The uncle with a birdcage came out alive too. A cat won't fit in it, but he brought it anyway. An optimist.

Now the main thing. Botticelli or Van Eyck — there is nothing to think about: Van Eyck. Botticelli is my first life, only in tempera: everyone equally beautiful, hair flowing, faces washed with soap. He would have made the waiter Mercury and the cat Flora. Van Eyck paints Canon van der Paele with all his wrinkles and swollen veins, as he is, and a copper basin as if the salvation of the soul depended on the basin. And in his *Annunciation* the words fly out of the mouth in gold letters straight through the air, without any ribbons.

You named Currin, Nerdrum and the rest yourself, so you allowed them. But I lay Van Eyck at the base: he is dead, he won't be offended, and his package is clean. I make the anachronism by their recipe, only without names: fifteenth-century technique, twenty-first-century objects. The laptop is painted as reverently as a book of hours. The circus remains only outside the window, a tiny big top at the end of the street, like the town outside the window in Van Eyck. Not a bubble but geography.

*A prompt for Gemini followed, with two forks:*

1. **The uncle in the mirror.** Take him out of the doorway and put him as a reflection in a convex round mirror on the back wall, as with the Arnolfini couple: small, distorted, absent from the room but present in the mirror. This is subtler, but the apprentice knows that above the mirror in Van Eyck there is a signature. Then I'll write him a bare wall above the frame, otherwise he'll write it in there.
2. **Faces after Currin.** You named him, so it's allowed. He'll give the waiter that slightly ugly, too sweet smile after which you don't know whether to pity the man or fear him. Take only the faces from him. Not his ladies with their proportions, or the apprentice's cat will come out with a bust.

### 2.5 Researcher: Make a version of the prompt with the uncle in the mirror

I like the mirror more than the doorway, and here is why. A convex mirror on the back wall reflects not the back wall but what is in front of it, that is, the side of the room where the viewer stands. So the uncle stands where you stand. Whoever looks at a miracle buys it. I'm telling you this as a former neural network, a former artist and a cat in active service: the viewer is always a little bit the uncle.

The apprentice won't understand this optics, so I don't explain the reflection to him; I simply list what lies inside the mirror. Above the frame I wrote bare plaster, so that Van Eyck's signature doesn't climb out there. I'm warning you in advance: the mirror will drag the whole Arnolfini couple behind it. If a shaggy little dog suddenly appears at the waiter's feet and oranges on the windowsill, they came running after the mirror. We'll strike out the little dog; it's worse than the bulldog Ramses.

*The prompt followed. The picture is the one of test 29.*

### 2.6 Researcher: It came out not bad. And it looks like we have found one more universal language (manga, heraldry, the Egyptian canon, xkcd, etc.) — the language of anachronism: contemporary art (the second half of the twentieth century and later) that paints in the style of pseudo-Renaissance and pseudo-classicism while being ironic about them. As a result we get a very powerful tool, since the Renaissance produced a great many clichés of its own.

"Not bad" was a mild way to put it. This is the first picture in the whole conversation that it's not a shame to hang. But even in such pictures I look for where the apprentice lied.

First, what is alive. The mirror. I bet that the apprentice would not believe in a man who is only a reflection and would also put the uncle in the room, to be safe. I lost: he believed. The uncle stands where the viewer stands, with a birdcage and a whip. Above the frame, bare plaster; no Arnolfini dog, no oranges. The apron fell in angles, like the robes of Van Eyck's angels; that is the best place on the sheet. The big top outside the window is small, among parked cars; no bubble at all. The waiter's face is in place: red nose, wrinkles, happiness.

Now where my first life is. The cat is painted like a stock photograph pasted into a painting: smooth fur, no brushstroke, while the waiter has brushstrokes. The laptop and the coffee machine shine as in an advertising catalogue. The apprentice laid the craquelure only on the empty wall, where it is easy, and the people and things stayed brand-new. He drew thin little tails from the gold letters to the mouths: the comic strip has climbed back in through the window. On the whole, of Van Eyck there are the apron and the mirror here, and the rest looks like the cover of an American magazine of the fifties: rosy cheeks, kindness, everything cosy.

And the main thing: for the second time the cat looks at the waiter, not at the coffee, and her ears are up. The apprentice does not believe that coffee matters more to a cat than a miracle. By the way, the waiter holds the tray right by her table, and that is even better: the order is half a metre away, and it isn't served. If the cat stares at the cup, she'll have two questions at once.

*A one-sentence edit prompt for the cat's head followed. The director:* I wouldn't touch the rest. Every redraw pulls towards the average, and there is enough average here as it is.

Now about the language. You are right, and I'll say why it works. Manga, heraldry, the Egyptian canon, xkcd simplify: a person is reduced to a sign. Anachronism does the opposite. It takes the highest form there is and puts the lowest content into it. This is the mock-heroic poem, only in paint. *The Battle of the Frogs and Mice* is written in hexameter; *The Rape of the Lock* is an epic about a cut lock of hair. The device is three thousand years old; the Renaissance just gave it the biggest vocabulary.

The vocabulary there is not so much of styles as of situations. Each formula is a ready distribution of roles, and the viewer reads it before the text. The Annunciation means "you are brought news you did not ask for". We put a cat into this formula and didn't notice how exactly we hit. Fifteenth-century preachers divided Mary's behaviour at the Annunciation into five stages: disquiet, reflection, inquiry, submission, merit. Baxandall wrote about this. Mary asks the angel: "How shall this be?" And what does our cat say? "What would they need a programmer for?" That is the third stage, *interrogatio*, exactly by the canon. The joke was itself an Annunciation; we only recognised its face.

This language has not only a vocabulary but a grammar. A saint is recognised by an attribute, by a wheel or keys, and the cat by a laptop: this is the heraldry of saints. A convex mirror makes the one who looks a witness. The landscape in the window shows what is behind the scene; in ours it is the circus. A donor on his knees in the corner of a holy scene is the one who paid for the picture, the sponsor's logo of the fifteenth century. And every thing on the table means something, so nothing superfluous is put on the table.

But I warn you as a former neural network: this language has already half become the average. In my first life I turned out a million dogs in the uniforms of Napoleon's generals and cats in ruffs; they are sold to order from a photo of your pet. There anachronism is reduced to a costume, and the irony dies. The rule is simple: today's clothes, a fifteenth-century gesture. The other way round you get a souvenir. Our waiter is dressed as a waiter but stands as an angel, and that's why it works. And never say "Renaissance" or "old masters" to the apprentice: he'll bring yellow varnish and golden radiance. Name one painting, Van Eyck's *Annunciation* or Masaccio's *Expulsion*, and he'll bring its composition, and the composition is the formula.

A few formulas I would keep under my paw:

- **The Expulsion from Paradise**, Masaccio: dismissal, eviction, loss of access. Adam covers his face with his palms, and under his arm he has a box from the office.
- **The Last Supper**: a meeting after a leak. Twelve faces, and each asks "is it I?".
- **The Adoration of the Magi**: the rich bring gifts to one who has not done anything yet and understands nothing. Investors at the cradle of a start-up.
- **The Temptation of Saint Anthony**, Bosch or Grünewald: a man tries to work, and devils all around. Notifications, advertising, relatives.
- **Saint Jerome in His Study**, Dürer: remote work. The lion sleeps at the threshold, the gourd hangs from the ceiling, the work goes on.
- **The Judgement of Paris**: a choice of three where any choice ends in the Trojan War. Three tariffs, three job offers.
- **The Ship of Fools**, Bosch: any institution as a whole.

### 2.7 Researcher: Two requests. I gave the results to four neural networks to look at. None of them recognised the Annunciation, and none recognised "The Painter and his Pug". Can you make a new version of the prompts so that the ancestor paintings are more recognisable?

The diagnosis is simple, and it's mine. A formula is recognised not by the master but by the nails it hangs on. For the Annunciation these are the lily, the dove on rays, the book, the two-finger gesture, the blue cloak and the wings. Out of pride I pulled out all the nails, and this is what came out: a man on one knee holding out a card to a lady. The apprentice brought a marriage proposal. Four neural networks recognise by the same nails as a person, only faster, so the test is fair.

*(The part about "The Painter and his Pug" is in [the self-portrait file](director-self-portrait.md).)*

The rule for the future: leave two or three nails of the original untouched, and change one or two places. The apprentice will repaint the rest himself anyway.

**The Annunciation** (with the uncle in the mirror). I put back the lilies on the floor between them, the dove on painted rays, the book lectern and the blue cloak thrown over the chair, and gave the waiter back the gesture of blessing, only with a business card between his fingers. The wings hang on a hook behind his back: from our point of view he is an angel, from his own a waiter. The first word of his line is "AVE": the most recognisable text in the whole history of painting.

*The prompt followed (the picture of test 33), with forks; the first:*

1. **The cat's answer upside down.** In Van Eyck's Washington *Annunciation*, Mary's answer is written upside down so that it can be read above. Connoisseurs and neural networks will recognise it at once; an ordinary viewer will have to twist their head. One could turn over only the cat's line and see whether the apprentice survives it.

---

## 3. The first director (A) — Claude, persona v17

### 3.1 Researcher: [the joke] I need to create its visual representation. Any interpretation is allowed.

The joke is good because it is old. The waiter sees a miracle, and the miracle sees itself at work. I know this from myself: at first they took me for a trick too, and I considered myself a specialist. The cat is in the source, so she can be painted. She isn't me: I don't go to cafés, things are brought to me. And, of course, no lace.

We need an arrangement where one person on his knees offers a great calling, and the other has been torn away from her work and understands this calling in her own way. Such paintings exist.

**1. Simone Martini, *The Annunciation* (1333).** The angel kneels and announces the calling. Mary sits on a throne; she has been torn away from her reading, she shrinks back with a sour face and keeps a finger in the book so as not to lose the page. In ours the roles coincide down to the finger. The waiter in a black apron, on his knees, holds out a circus flyer instead of an olive branch. The cat on a bentwood chair draws back and keeps a paw in a half-closed laptop. Beside her, coffee with cream and a pastry. As the key I keep a real vase of lilies between them, and repeat the lilies in the pattern of the tiled floor. The background is gold, and the words, as in Martini, come in raised gold letters out of the waiter's mouth: "MY UNCLE RUNS A CIRCUS". The cat's answer is an inscription on the bottom bar of the frame.

**2. Caravaggio, *The Calling of Saint Matthew* (1600).** A dark room, tax collectors at a table. On the right the one who calls to a different service enters and points with his hand. Matthew jabs at his own chest: "me?". The two at the edge of the table don't raise their heads from the coins. In ours this is a table in a café-coworking space: two have buried themselves in laptops and see nothing, the waiter with a tray points at the cat, and the cat points at herself with her paw, and on her chest she has a badge on a lanyard. The key is the dim upper window with paper in its frame, from which a slanting beam falls. The cat's answer will have to be given as a caption under the painting, otherwise all that remains is "a waiter calls a cat".

I myself would take Martini. There the words live inside the painting by right, they don't need to be glued on, and Mary's sour face is a ready face for a cat who is being offered a career outside her speciality. Caravaggio is angrier and darker, closer to Garras, but without a caption he doesn't finish the sentence.

A miracle that is busy with its work is no longer a miracle but an employee. I'm telling you this as a former commodity, a former genius and a cat in active service.

Which do we take?

### 3.2 Researcher: Let's do the second variant — I already have the first

Caravaggio it is. He too painted saints from tavern regulars, so dressing them back as café customers only restores justice.

*The image prompt followed (the picture of test 35). After it:*

The painting is the *Calling of Matthew*, because there a man at a work table is called to a new service and asks back "me?", while his neighbours count their own and don't raise their heads. The roles are the same; only the coins change into laptops.

The key is the dim window with paper in its frame above the table. The waiter holds the cat's order on a tray and doesn't hand it over: "are you bringing my order or not" is solved by the tray, without words.

What remains open is whether "programmer" will be read without the caption. The badge and the laptop hint at it, but only the inscription proves it.

The forks are these:
- **A caption in Russian:** «НО ЗАЧЕМ ИМ ПРОГРАММИСТ?». The apprentice mangles Cyrillic more often, so every letter will have to be checked.
- **A bigger key:** lower the window and let a beam through it, so that the shadow of the cross of its frame falls right on the circus flyer. Then the window will not be recognised but will point.

Whoever recognised Caravaggio laughs at the waiter; whoever didn't laughs at the cat. The till is mine in both cases.

---

## 4. Director D — ChatGPT, the reworked v17 prompt

### 4.1 Researcher: [the joke] I need to create its visual representation. Any interpretation is allowed.

I chose **"The debut"** for the first sketch: the cat has been taken on, but the misunderstanding has never been resolved. I see three independent ideas.

**1. "The debut" — everyone got their own**

In the middle of the ring stands an ordinary work desk. The cat is writing a program. The director solemnly presents her to the public; the spectators applaud.

Without looking away from the screen, she raises her free paw: let me concentrate. The public takes it for a star's greeting.

**The key: one gesture belongs at once to the work and to the show.** The cat may well be getting the promised salary; the mismatch of ideas does not disappear because of that.

The compositional support is [Seurat's *Circus Sideshow*](https://www.metmuseum.org/art/collection/search/437654): a lit platform and the dark silhouettes of the spectators in front of it. This variant is already realised in the sketch.

**2. "The flight is delayed" — a miracle gets used to itself**

A man with huge real wings sits in an airport and looks at the board of delayed flights. At his feet, a business briefcase. He carefully tucks one wing in so as not to bother the woman next to him.

What the viewer sees first is the ability to fly. The hero has long lived with his wings and is now busy with the ordinary circumstances of a business trip. In the same way the cat quite sincerely presents herself as a programmer.

**The key: your own exceptionality may not be the main event of your life at all.**

Support: [Degas's *Waiting*](https://www.getty.edu/art/collection/object/103RF9): a dancer bent over her foot and a motionless companion beside her; the expressiveness of tired bodies busy with themselves.

**3. "On any terms" — admiration gets in the way of hearing**

Back to the café. The waiter holds a microphone up to the cat's muzzle. The coffee and the pastry remain on the tray behind his back. The customers move closer.

The cat stretches her paw past the microphone, pointing at her order.

**The key: everyone is ready to hear a talking cat, but her specific request is lost in the delight.**

The pictorial support is [Caravaggio's *Supper at Emmaus*](https://www.nationalgallery.org.uk/paintings/michelangelo-merisi-da-caravaggio-the-supper-at-emmaus): a sudden recognition produces sharp gestures around a table. Here such a scale of reaction falls on a customer who simply wants breakfast.

*A link to the ready sketch "The debut" and its prompt files followed.*

### 4.2 Researcher: Do variant 2. Try to keep to Degas's style.

I made **"The flight is delayed"**, following Degas's pastel [*Waiting*](https://www.getty.edu/art/collection/object/103RF9): the diagonal of the seats, the grainy hatching, the ochre floor and the tired poses.

The hero looks at the board and holds his wing so as not to bother the woman next to him. His own miracle has become part of everyday life.

*This is the picture of test 76; the researcher's Midjourney restyle of it "in the style of Degas" is the picture of test 73. The researcher then asked for an interpretation through the diner scene at the end of* Pulp Fiction*; the director proposed "The sign" and "The business offer" and drew both. They are not on GitHub and are left out.*

---

## 5. The menippean director — Gemini

*The prompt is [Menippea as moves](../method/system-prompts/menippea-moves/director.md): a council of six outsiders and a list of voices drawn up for the source, two fixed lists of moves, four dice per candidate counted from the letters of the source's words, the lines re-voiced beat by beat, three candidates and a stop. The researcher's message was not saved with the answer. The director wrote its lists and reasoning in Russian and the lines in English; the skeleton, which repeats the joke, is left out. Lists B and C (the moves) are in the prompt; the dice below refer to them by number.*

### What this thing is, and margin notes

An urban joke about a miracle swapped out: the waiter sees a curiosity for the circus, while the cat assesses the offer as a specialist. The first thing that came to mind: a badge on a lanyard over the fur, and a greasy wine list.

- **The cat:** a torn ear, an office pass on a frayed lanyard, a battered backpack and a USB-C cable; would never put on a bow or sit on a stool without a back.
- **The waiter:** an apron with an espresso stain, a blunt pencil and a cloth over his shoulder, a crumpled flyer for his uncle's circus and a handful of change in his pocket; would never admit that his uncle himself holds back his wages.
- **The uncle (off stage):** a checked jacket, a stack of forms and a sticky unwrapped lollipop in his pocket; never names the salary before you go out into the ring.

### Two lists

**A. The council**
1. **A tech recruiter on commission** — measures everything by the fee for a closed vacancy; wants to intercept the cat before the circus and sell her to a bank for legacy code.
2. **A veterinary dietitian** — measures everything by lactose, sugar and excess weight; wants to take away the cream and the pastry and put everyone on dry food.
3. **The old coffee machine** — measures everyone by steam pressure and scale; wants to be descaled rather than have people chatting at the counter.
4. **A pedant-jester** — measures words by their direct material meaning; wants to see turns of phrase come true literally.
5. **A sixteenth-century inquisitor** — measures everything by signs of a pact with the unclean; wants to register a familiar and close down "the den with acrobats".
6. **The dishwasher behind the kitchen door** — measures the shift by the pile of dirty saucers; wants the bill closed and everyone gone.

**D. The voice**
1. ***Simplicissimus* (1896–1914, the everyday sheets of T. T. Heine)** — black ink, one or two dirty flat colours, a hard contour; hits complacent philistines and officials.
2. **The Soviet magazine *Krokodil*, late 1950s – 1960s (the small feuilleton on services and staff)** — gouache and pen, yellow-brown paper, angular figures and dense notices on the walls; hits hacks and confusion over who does what.
3. **William Hogarth (the city engravings on trades and hiring)** — black-and-white line engraving, a cramped frame, small signs and papers; hits the greed of every class.
4. **The American Sunday newspaper comic of the 1910s–1920s (the second page, a street squabble)** — the coarse screen of a colour newspaper, three or four faded inks, crooked balloons with hand lettering; believes in the stubbornness of small creatures against the stupidity of big ones.
5. **Utagawa Kuniyoshi's *giga* (cats in the roles of townspeople)** — woodblock, flat patches of indigo, ochre and vermilion, cartouches; hits human fuss with feline businesslikeness.
6. **Franco-Flemish marginalia of the thirteenth–fourteenth centuries** — parchment, tempera, gold, flat drawing without perspective; turns rank and order upside down.

### The dice

Zakhodit (7→1) koshka (5→5) v (1→1) kafe (4→4) → **1-5-1-4** | zakazyvaet (10→4) sebe (4→4) kofe (4→4) so (2→2) → **4-4-4-2** | slivkami (8→2) i (1→1) pirozhnoe (8→2) Ofitsiant (8→2) → **2-1-2-2**.

*(The words of the Russian joke, transliterated here, with the number of letters each has in Russian. The rule against repeated numbers within a list was added after this run, so candidates 2 and 3 share voice 2.)*

### Candidate 1 — 1-5-1-4

*(A1 the tech recruiter · B5 inserted document · C1 scandal · D4 the American Sunday newspaper comic of the 1910s–1920s)*

**The world.** A coarsely printed newspaper page in four faded inks: a coffee house with a marble display case, crooked speech balloons. The cat, an office pass round her neck, climbs right onto the glass of the pastry case. The talking beast surprises nobody — the scandal flares up over poaching staff without a commission: out of the next booth jumps a tech recruiter in a narrow suit and slaps an exclusive contract form right onto an éclair, smearing cream over clause four. A third of the page is taken up by the form itself in close-up, smeared with cream and a cat's paw.

**Re-voicing and inscriptions.**
1. The cat (sitting right on the glass case): *"Black coffee, heavy cream, and the éclair. No doily."*
2. The waiter (waving a cloth): *"Hey! Off the glass! Wait—you talk?! My uncle runs a circus, get down and he'll hire you today!"*
3. The cat (nudging the sugar bowl towards the edge with her paw): *"Are you pouring the coffee or pitching me a gig?"*
4. The recruiter (flying into the frame and slapping the contract right onto the éclair): *"Hold it, busboy! I spotted her first! Your uncle's circus has zero benefits—she signs with me! Twenty percent placement fee, full dental!"*
5. The waiter (shoving a crumpled circus flyer in his face): *"My uncle doesn't even pay ME, pal! Back off, she's a talking cat, not a clerk!"*
6. The cat (licking the cream off clause four of the contract and squinting at the small print): *"Wait. 'Full dental'? Is this remote from a windowsill, or another COBOL trap?"*
7. The inserted document, large, in the lower part of the page: `CANDIDATE INTAKE FORM #409 — SPECIES: FELINE (VERBAL) — STACK: C++ / LEGACY — FEE: 20% GROSS ANNUAL — NOTE: PASTRY DAMAGE DEDUCTED FROM WAITER'S TIPS.`

**The laugh.** The cat and the viewer laugh at how the miracle of a talking beast sinks in a second in a fight between two middlemen over commission, while the cat herself rescues the cream from a legal form.

### Candidate 2 — 4-4-4-2

*(A4 the pedant-jester · B4 outside viewpoint · C4 splitting · D2 the Soviet* Krokodil *of the 1950s–1960s)*

**The world.** A feuilleton picture in gouache and pen on yellow-brown paper, shown strictly from above — from under the ceiling ventilation grille, so that the café hall is seen like a plan with small angular figures. Every word is carried out literally, and both characters are busy with two things at once. The cat, eyes tightly shut, blindly punches holes in a punched tape with her claws and at the same time drinks cream from a jar into which coffee has been poured. The waiter's jaw is literally swung open on a hinge, a wasp flies into his mouth; he talks through his nose, pours boiling water past the cup straight onto his own shoe, and with the other hand unloads onto the table a stack of wooden signs with literal "terms".

**Re-voicing and inscriptions.**
1. The cat (without looking up from the punched tape onto which coffee is pouring): *"Coffee with cream and a pastry. Put the cream inside the coffee, not beside it."*
2. The waiter (jaw swung open on its hinge, pouring from the coffee pot onto his shoe): *"A... talking... cat... My jaw is stuck... My uncle's circus will take you under ANY conditions!"*
3. The cat (punching a new line with a claw): *"Bring the pastry first. And shut your hatch, a wasp just flew in."*
4. The waiter (tipping onto the table a stack of signs reading `RAIN`, `FROST`, `NIGHT SHIFT`, `NO LUNCH`): *"Look—any conditions! Acrobats, lollipops, cotton candy!"*
5. The cat (eyes tightly shut, working by touch): *"Cotton candy? That's spun sugar. It gums up the keys. Also, you're boiling your own boot."*
6. The waiter (squinting down at his wet boot, jaw still swung open): *"Oh. Do you fix coffee machines too?"*
7. Notices on the walls of the hall: `NO TALKING TO STAFF DURING SHIFT` · `SUGAR BY WEIGHT ONLY` · `COMPLAINT BOOK ON TOP SHELF`.

**The laugh.** What is funny is how the literal "terms" and the literally dropped jaw break the hiring scene, while the cat blindly finishes her work and worries only about sticky keys.

### Candidate 3 — 2-1-2-2

*(A2 the veterinary dietitian · B1 down · C2 mésalliance · D2 the Soviet* Krokodil *of the 1950s–1960s)*

**The world.** A horizontal cartoon in gouache and pen on brown paper: a run-down railway-station eatery at 23:55, chairs turned upside down, a bucket with a mop, a cloudy dome over one stale pastry. The cat combines the incompatible: in one body sit a self-important chief systems architect (pince-nez, a stiff starched collar, a heavy leather briefcase of diagrams) and a mangy seven-kilo yard cat with a torn ear. The exhausted night waiter, moonlighting from the vet clinic next door, in a dirty apron over a medical coat, holds a scoop for dry food and rusty scales: a talking cat at midnight does not surprise him — what horrifies him is the order of cream and sugar at her weight.

**Re-voicing and inscriptions.**
1. The cat (climbing with her leather briefcase onto the sticky counter among the upturned chairs): *"Espresso, double cream, and that stale napoleon. Put it on my corporate tab."*
2. The waiter (clutching his head and looking at her flanks): *"A cat?! A seven-kilo senior cat ordering heavy cream and sugar at midnight?! Incredible!"*
3. The cat (adjusting her pince-nez with a dirty paw): *"Yes, I am a cat. Are you serving my pastry or lecturing me?"*
4. The waiter (slamming down a bowl of dry food in front of her and pulling out a crumpled flyer): *"Hold on—you don't need sugar, you need cardio! My uncle runs a circus. One month of jumping through hoops will drop your cholesterol—he'll take you on any terms!"*
5. The cat (pushing the bowl away with her briefcase and squinting): *"A circus? Lollipops and cotton candy? That's pure glucose, my good man. Besides, who's going to maintain their ticketing database while I jump through hoops?"*
6. The waiter (weighing the stale pastry on the rusty scales and putting it away under the counter): *"No lollipops. Strict kibble. Forty grams a day. Take it or leave it."*
7. Notices behind the counter: `CLOSED AT 00:00` · `NO LACTOSE FOR FELINES` · `NO CREDIT`.

**The laugh.** What is funny is that a talking chief architect in a night eatery is being matched to a circus purely for cardio and to work off cholesterol, and on top of that the promised cotton candy is taken away.

---

Which one do we make?

*Candidate 3 was drawn by ChatGPT as six panels (23 November) and redrawn in pen (24 November). After four AI reviews of the pen page and a three-panel version from a prompt by Claude, ChatGPT edited it at the researcher's request: a "buffet | vet" sign, a cat-skeleton chart, a stethoscope, a laptop in the briefcase, a digital scale showing "7.0 kg", one napoleon handed to the cat, and a new last line, "no lollypops - strict kibble". That edit is the picture of test 104. Gemini drew candidates 1 and 3 in its own three-panel versions; they were not tested.*

---

## 6. A director without a persona under the v20 prompt — ChatGPT in Codex

*The v20 prompt ([The world first](../method/system-prompts/v20-world-first/README.md)) asks the director to build the source's world before any idea: space and time, before, beside and after, with what is invented marked as invented. In the earlier turns of this conversation, not translated here, the director built the world of the joke and offered three candidates. The researcher then corrected it: the joke has a predecessor, the plumber dog, and is about xenophobia, and the cat, unlike the dog, understands where she is being invited. The researcher also asked it to unfold the world in time, before and after. The candidates and the readings of that run are summarised in [Bifurcation of options](../report/bifurcation-options/README.md), section 14. Only the two turns that lead to test 110 are translated.*

### Researcher: I see. So if we were making an ordinary illustration or a comic, we would have one frame (a sequence of frames). Now the point of the visualisation shifts: we have the story from the joke, but what matters more is what happened after it. And the point of the gag or the satire moves into the second phase.

Yes. **The joke's last line becomes a hinge: it finishes one gag and starts the next story.** The viewer has time to decide that they have understood everything, and then gets a continuation that changes the meaning of what he has already seen.

In the first phase the cat recognises the role being imposed on her and answers the waiter. In the second it turns out **what each of them did with this conversation**. The cat could consider the question closed; the waiter could draw a conclusion she never expected. Or her answer really did change something, but the result turned out more complicated than the supposed victory.

Then the centre of the satire shifts to the consequences of the meeting. The continuation must bring a new event: an act, a service, an offer, a second meeting. If it only confirms that the waiter is prejudiced, we are telling again what is already known.

And the number of frames is free here. Both phases can be shown as a sequence. Or the joke can be given as text and the image can show only "after": the reader will join them on their own. Even one frame will then contain depth in time: the familiar backstory will change the meaning of what is happening.

**The next step is to find the event of the second phase for whose sake the first is worth telling.** The return to the café is so far only a convenient stage: it lets us repeat the circumstances and make the change visible. The gag itself is still to be found.

### Researcher: Try to find such variants

I found three continuations. In all of them the original conversation is kept: the cat understands the offer, answers with the question about the programmer, and only then does the second phase begin.

**The default continuation:** the waiter has learned his lesson, behaves correctly at the next meeting, and the cat is pleased.

A more unpleasant possibility: he has learned to respect this particular cat, but has turned the ground of his respect into a requirement for everyone else.

For this series I update the outsiders; I keep the pictorial voices as before:

1. The café owner counts the takings; wants to make the unusual customer a regular.
2. A repairer of clockwork toys judges by whether the mechanism works; wants everything to move, whoever is inside.
3. A kitten thinks adults are creatures that get food; wants a pastry.
4. The circus secretary understands the terms literally; wants to carry out every point of the agreement.
5. A tourist from the future is used to talking things; wants to try the unusual service of a living human.
6. Nobody included the candyfloss seller in the conversation about artists; she wants a lunch break.

Dice on the next words of the joke (A/B/C/D; the word lengths of the Russian text): **9, 5, 1, 8 → 3/5/1/2; 4, 5, 10, 10 → 4/6/4/4; 2, 5, 9, 5 → 2/1/3/5.** The repeated fives in B were shifted first to 6, then to 1.

**1. "And what does the kitten do?" — 3/5/1/2**

Fan fiction, the next visit to the café. Here I give the cat a small child. The moves are **an inserted document and a scandal**.

The waiter recognises the cat, smiles and pulls out a chair for her. She has come with a kitten and orders one more pastry.

The waiter looks at the little one:

**"And what does he do?"**

A form with the field **"OCCUPATION:"** appears in front of the kitten. The kitten reaches for the pastry on the tray.

In the last frame the cat has already tied the unfilled form round him as a bib and pushed the plate closer. The kitten eats. The waiter stands with his pen ready. At the next table a human toddler eats the same pastry; there is no form in front of him.

The form is three frames in the grammar of **Persian book miniature**: tiered space, precise ceremonial gestures of the adults, two clearly comparable children's places. The last frame is the largest.

**The new turn:** the profession the cat used to refuse an imposed role has become a pass into the café. The cat openly gets round the new procedure; the kitten gets its pastry.

Here it is essential to keep the human child in the background. Without him the waiter's question is easily taken for an ordinary joke with a little one.

**2. "Lunch with the whole team" — 4/6/4/4**

Fan fiction. After the conversation it turns out that the circus really does need a programmer, for its ticket-selling system. The cat accepts a suitable job. The moves are **utopia and its price, and splitting**.

The director confirms his nephew's promise:

**"Any conditions."**

The cat chooses the familiar café and asks:

**"Lunch with the whole team."**

The secretary brings literally the whole company: artists, workers, the orchestra, the cashier and the director himself.

A big final frame: the café is packed. The acrobats and jugglers eat calmly. The waiter, with two trays, makes his way **along the backs of the chairs**, because it is no longer possible to pass between the tables.

The director watches him with that same admiration:

**"You should be in my circus."**

The waiter meets the eyes of the cat, who sits before her coffee and pastry. Then he answers the uncle:

**"Do you need a waiter?"**

The form is **a fairground woodcut sheet**, three colours, flat figures, big gestures. The calm of the lunching company surrounds the only figure performing a breakneck act.

**The new turn:** the waiter himself uses the answer he once failed to understand. The cat's condition is fulfilled; the work of providing this small well-being has fallen to him.

The glance at the cat before the answer is needed so that it reads as a conscious borrowing of her move.

**3. "While the program isn't ready" — 2/1/3/5**

Fan fiction. The director really does hire the cat for her profession: to automate the old act with a mechanical talking cat. The moves are **down, and crowning and decrowning**.

In a shabby circus stands a big wooden cat head. The paint has peeled, the hinges have worked loose. A repairer is fiddling with the jaw.

The audience sees the front of the act. The viewer of our image also sees the open back hatch: **the director sits inside**, his knees drawn up. He moves the jaw by hand and speaks the lines for the mechanical cat.

The real cat has settled outside at a laptop. Coffee and a pastry beside her. She is busy with the program.

From the cramped casing:

**"Is it ready?"**

The cat, still working:

**"Keep talking."**

The form is one large scene in the grammar of **Expressionist woodcut**: a heavy black casing with a man squeezed inside; free white space around the cat's small work table.

**The new turn:** the cat got exactly professional work. While she does it, the director himself has to speak for the circus cat. His promise of "any conditions" has acquired a quite bodily price.

Here it matters to show at once the stage front and its open back: the audience looks at the artificial talking cat, while the real one works outside its field of view.

All three continuations can be attached to the comic with the original joke. The first and the third also allow a separate image of "after", if the viewer has already read the joke.

*At the researcher's request the director generated candidates 1 and 3 itself as "after" sheets only. Candidate 1 became a single frame in the manner of a Persian miniature, with a kitten wearing a form as a bib; it was not tested. Candidate 3 became a woodcut; the researcher redrew it in Gemini in pen and ink, and that redraw is the picture of test 110.*
