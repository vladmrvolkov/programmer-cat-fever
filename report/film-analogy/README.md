# The film-production analogy: what cinema explains about the experiment, and where it breaks

*This report was written by Claude (a model by Anthropic) on 9 December 2026, at the researcher's request. It rests on a preliminary report in the project archive (15 November, not published); on the researcher's conversations with Gemini and ChatGPT about screenwriters and directors (10–15 November); on a December conversation of the researcher's with Claude about "the magic of cinema"; and on reviews of that conversation by ChatGPT and by Foma, a Claude persona (Opus 5.5) written by the researcher. The film frame itself is the researcher's: the goal of a "virtual director", the roles of producer and director, "an adaptation is an interpretation", "AI generation is silent cinema", the AI readers as a focus group, the comparison of test screenings and producers' notes with the models' attractors, socialist realism as "proto-slop", and the observations about* Office Romance *and* The Hateful Eight *below. The comparisons with the project's data and the conclusions are mine. Quotations from the conversations are translated from Russian. Tarkovsky is cited from his* Lectures on Film Directing*; film facts marked as checked were checked on the web; the rest is from memory.*

## The question

Cinema in this project is not a passing metaphor. The experiment's goal was set in its terms from the start: a "virtual director", a system prompt that turns a source into a picture the way a director turns a script into a film. The analogy failed twice and helped many times. This report collects where it held, where it broke, and what it explains about the project's data.

In December the researcher added a new side to it. Producers average a film towards its audience, through test screenings and notes. The models seem to do something similar by themselves: they pull every picture towards a few readings and forms that come back whatever the input (in the project these are called attractors). And the four AI readers who read the project's pictures work as a cheap focus group. Sections 5–8 deal with this. The earlier material comes first, because the December questions rest on it.

## 1. The pipeline of roles (September)

On 13–17 September the analogy was taken literally. A producer, a director and an illustrator each got a system prompt of their own: the producer wrote a canon for the director, the director a prompt for the image generator, the illustrator drew.

The result was negative but instructive.

- **Every role was a filter towards the brief.** The role prompts came out paler than prompts from an ordinary chat. I put it this way at the time: the more precise the execution, the more guaranteed the slop. The researcher looked at a technically correct picture and said: "this is exactly what AI slop is".
- **"Be creative" is an instruction of the same class as "be funny".** The roles had nothing to be creative with: neither observation nor direction.
- **The best result of the round bypassed the pipeline.** ChatGPT made its best poster straight from the researcher's original message, not from Claude's image prompt.

In November the mechanism became clearer ([Bifurcation of options, section 10](../bifurcation-options/README.md#10-the-same-request-in-september-the-virtual-producer-and-the-director)). The producer jotted down 8–12 directions "for yourself" and narrowed them to one before anyone saw the list. The first items of any model are the head of its distribution, and a short list with the choice made inside the model keeps exactly the head. Its axes were of form, not of reading. Four producer runs on the cat joke chose four forms and one reading: "she is valued for what she is, not for what she can do". That reading is one of the cat's attractors ([section 12.2](../bifurcation-options/README.md#122-attractors)). The producer delivered an attractor.

The roles were removed; the director as a single role and the system prompt as the product stayed. Tarkovsky writes that the screenwriter exists as a profession because a producer or the state film agency needs to know in advance what the money is going into, while directing and screenwriting cannot really be separated. The researcher's note "I'm not a screenwriter, more of a producer" is, in this system, the position of someone who needs a text in order to approve a film before it is shot.

## 2. An adaptation is an interpretation

The month's main turning point (17 September) was also put in film terms, and it was the researcher's. The cat joke goes back to a joke about a plumber dog. But the dog is naive, and the cat may understand perfectly well that she is being invited as an exhibit, so the joke has a subtext of discrimination. Hence: **to "adapt" a joke for the screen is to interpret it, not to convert text into a picture.** A literal adaptation is exactly what AI slop is. Tarkovsky has the historical parallel: for twenty years after the Lumières, cinema "adapted" literature and theatre, and he calls this the misfortune of illustrativeness.

**Three kinds of script** (the researcher's observation, 26 September). Tarkovsky distinguishes three, and all three turned up in the project.

| Kind of script in Tarkovsky | What happens to it | The project's analogue |
|---|---|---|
| **Literary**: a story of seventy-odd pages | the director does everything anew; literature is only material | the source joke: the experiment puts the model in the place of a director who does everything anew |
| **The shooting script**: a film written down shot by shot | the author "only has to shoot it"; a director who wholly accepts it becomes an illustrator | the base picture: the sketch, the xkcd version. Whoever made the base is the director; the image generator is the illustrator |
| **The script as intention**: with Godard, one page with the order of episodes | needed "to remember the intention" | a three-line prompt for a finished base |

Hence the formula of the researcher's ostensive method: a film is "seeing once", a script is "hearing ten times". A long verbal prompt is a shooting script in the wrong material: it is no longer literature and has not become a picture. One heavy base and many light runs worked better than long descriptions.

The analogy diverges in one place. In Tarkovsky the shooting script is written by someone whose intention is complete. In the project the base often served as a probe: the intention was still being sought. Tarkovsky has this too: the drama of Cassavetes's *Shadows* grew out of the footage, and of *Mirror* he says he himself did not fully know what it was about.

**A criterion can come after the find.** In the December conversation Claude argued that "the criterion of selection must appear before the menu": otherwise the distribution of the model becomes the author. ChatGPT, reviewing the conversation, disagreed. A director need not know in advance that snow on green leaves is needed: it can be seen, shot, and only then given its place in the film. What speaks of authorship is the next step: "Approving a beautiful shot and rebuilding a scene around it are decisions of different weight." The project's data are on ChatGPT's side. Its best lines began as unplanned finds that the researcher rebuilt the work around:

- Gemini rewrote the dialogue of a comic it was only asked to restyle (tests [04](../../tests/04-rough-rewrite-chizhikov/README.md) and [05](../../tests/05-rough-rewrite-sketchbook/README.md)). Claude first called it a defect; the researcher read the rewrite as discrimination, and the harsh version, the fork and the noir grew from it;
- an empty chair, an image generator's glitch, gave the researcher the idea that the cat may be a bakeneko, a supernatural cat, and the mystical manga was built on it (below, section 10).

## 3. Screenwriter and director: who is who

On 10 November the researcher asked: if an AI devises the idea of a picture and hands it to an image generator, is it the director or the screenwriter? ChatGPT gave the distinction that answers this: "The screenwriter directs the viewer's imagination. The director directs their immediate perception", and the director "tests it against reality". By this measure the virtual director is a screenwriter: it does not see the frame, it writes the film in its head. The project measures the gap between the two films:

- the decisive idea often stayed in the director's text: the dragon's tooth and the noir in [the psychological tests](../psychological-tests/README.md), the "next take" in [*Even sadder*](../plato-cave/README.md#8-a-related-test-even-sadder);
- a detail reached the AI readers when it was put into an object.

**Two axes.** Why "director" and not "artist" is the researcher's reason for the term: whoever writes the prompt steers the process but does not fully control it. A painter holds the brush and answers for every mark; a director works through performers and material with causes of their own, and their tools are another take and selection. That is the axis of control. The axis of this section is the test against reality: screenwriter versus director. A model director is a director on the first axis (it has no hand at all) and a screenwriter on the second. The human in the loop is a director on both.

**The workshop.** The lines under old engravings have long divided the work: *invenit* (designed), *delineavit* (drew), *sculpsit* (engraved), *excudit* (published). The virtual director is *invenit*; the image generator is *delineavit* and *sculpsit*; the human who selects and publishes is *excudit*.

**"Don't direct on the page."** Gemini recalled the industry rule: a screenwriter does not write "close-up"; a strong one places the camera with a detail that cannot be shot wide. The project arrived at the same rule through failures. *Cinematic* and *close-up* in a prompt mark AI slop, and what reaches a reader is what is put into an object. Whoever writes the prompt is a screenwriter who is not allowed the director's words and directs with objects.

**The roles are reversed.** From a writer Tarkovsky expects observation, not plot: a soldier about to be shot folds his greatcoat neatly and looks for a dry spot for it among the puddles. The model directors supplied what he rejects, a formula and a plot. The observations came from the researcher: the listener at the blinds (test [94](../../tests/94-cave-meadow-listener-at-blinds/README.md), read by all four readers) and the boy pointing at the diorama's service door (test [96](../../tests/96-cave-museum-diorama-series-and-titles/README.md)). What a model interlocutor can add is a constraint. The project's example is a director's line about Bulatov's painting: "satire on others is always banal, because it is always pleasant" (test [95](../../tests/95-bulatov-krasikov-street-as-the-cave/README.md)).

## 4. The crew, the takes and the variants

Much of what the project ran into with image generators Tarkovsky describes in a living film crew.

- **The intention gets pulled apart.** The cameraman, the designer, the composer and the actor each pull their own way; beautiful music that has nothing to do with the intention can lose the film. The project's analogue is the researcher's note "you can't start with Midjourney, its creativity will kill the directing", and a Midjourney circus that turned out to be someone else's manner.
- **A scene gave birth to itself.** The fire in the rain in *Mirror* happened by itself on the first take and was deliberately kept on the second. This is the film version of the project's rule: if a glitch is stronger than the intention, make it the specification.
- **Don't let the actor edit the text.** The image generators rewrote the dialogue and were the first to erase a second reading.
- **Editing reveals what is in the footage but adds nothing.** Reframing helped only when what was needed was already in the picture.
- **"Cinematic" is the most dangerous word.** For the project this is literal: *cinematic* is the canonical epithet of AI slop prompts.

**Whether to hide the intention from the performer.** Tarkovsky did not give the actress in *Mirror* the script, because an actor who knows the intention "will play the symbol of his role". The project has a similar case: Claude knew the reading of the harsh version (the cat has understood everything) and turned it into a symbol itself, a thought bubble with a cage and banknotes (test [06](../../tests/06-cat-comic-lines/README.md)). The symbol of the role was played not by the image generator but by whoever wrote the prompt. A test suggests itself and has not been run: two prompts for the same scene, one with words about the reading and one with only objects, poses and actions, compared in a blind reading.

![The reading written as a symbol](../../images/tests/06-cat-comic-lines.jpg)
*Test 06: the reading carried by a thought bubble with a cage and banknotes.*

**Six directors.** Tarkovsky dreamed of giving one short script to six directors, and noted that the footage of two good directors will not cut together, while that of two bad ones will. This is the scheme of the experiment: one joke, many directors. The default pictures of Gemini and ChatGPT were interchangeable, and a stock image written down in advance predicted the control four times out of four: the footage of "bad directors" cuts together. The successful personas acquired a handwriting, and their sheets cannot be confused.

**All the variants at once.** The researcher proposed realising many variants of a script, which AI makes cheap, and letting viewers pass on the good ones. The project's data say there are fewer variants than it seems. The defaults converged; a new seed gave the same picture; variety came from different readings, from image generator failures and from the researcher's hand. An old precedent is the Czech *Kinoautomat* (1967): the audience voted at decision points, and there was one ending whatever the vote (checked). Choosing a style is not neutral either: a genre named as a style brings its plots, as noir brought crime and *Krokodil* brought vices ([Bifurcation of options](../bifurcation-options/README.md)). A model that goes through styles is less a director than a studio of genre directors, and the human who auditions them is a producer.

**The viewer as director.** ChatGPT pointed out a paradox: a viewer who cuts Tarkovsky's long take short no longer lives through the time Tarkovsky wanted to give. The project found the same from the other side. The researcher, who chose and edited, can no longer read their own pictures blind; the blind test is the viewer's position the director has lost. Films that never exist in a final form have been made: Gary Hustwit's *Eno* (2024) is re-edited by software for each screening, and Mike Figgis's *Timecode* (2000) lets the sound mix decide which of four simultaneous takes to watch (both checked).

## 5. The producer and the test screening

The December material added the producer's other face: the one who averages a finished film towards its audience.

Gemini, asked how "the death of the author" applies to producers, said that a producer who reshoots an ending because the test audience did not get it "puts Barthes into practice": what matters is not what the director meant but how the viewer reads it. Foma objected, and I agree. Barthes's reader means many readings; a test screening reduces them to one average reading and fits the film to it. The audience's score becomes a metric the film is optimised for, which is Goodhart's law, not Barthes.

The project had this risk inside its own pipeline, and a guard against it. The September producer averaged without any audience at all: it averaged towards the head of the model's own distribution (section 1). And the same prompts already contained the guard:

- the producer, v6: "'Does it read the first time' is a criterion for rejection, not for selection";
- the director template, at acceptance: "at least one thing that could not have been derived from the text".

Both were written in mid-September, three months before the conversation about cinema.

**Curator and producer.** Foma drew the line between them structurally: a curator can only arrange what already exists, a producer can intervene in production itself, order a reshoot, replace an actor, re-edit. (Gemini had said the same in its own answer.) In the project the harm came from a third thing: the choice was made before the curator saw the menu. When the researcher saw whole lists, as in arm A of the list tests in November, the three models' answers together matched 37 of the 69 items in the researcher's own list of readings and details. When the models themselves had to choose, 27 concepts fell into a few families and the bakeneko dropped out ([Bifurcation of options, section 10](../bifurcation-options/README.md#10-the-same-request-in-september-the-virtual-producer-and-the-director)).

The researcher does both jobs: steers the generation and selects from it. The law sees only one of them. The US Copyright Office (*Copyright and Artificial Intelligence, Part 2*, January 2025) treats prompts as instructions that convey ideas, which copyright does not protect, while a human's selection and arrangement of generated material can be protected (checked). Foma noticed the inversion: in cinema the rights sit with the producer's side, the production company; in work with AI the law recognises the curator. The old precedent is the 1884 case in which the US Supreme Court recognised a photographer as the author of a portrait of Oscar Wilde: the authorship was in the pose, the light and the arrangement, not in what the camera did.

## 6. Attractors: half of the analogy holds

The researcher compared the averaging done by test screenings and producers' notes with the models' attractors. In the project's register a default fills a slot nobody specified and leaves at the first concrete request; an attractor comes back when the input does not ask for it or leads away from it ([section 12.1](../bifurcation-options/README.md#121-how-to-tell-a-default-from-an-attractor)). The comparison holds for half of the attractors. The register contains two different pulls, and cinema has a different analogue for each.

**The pull of the corpus.** "Programmer" pulls the world towards hardware; Gemini's cat burns out; a style brings its plots, noir crime and *Krokodil* vices. This is not an audience's taste but the statistics of words: a word brings a ready-made package. In cinema the analogue is genre convention and cliché, not the test screening.

**The pull of preference.** The waiter is always kind or bored, never a villain; no model produced the harsh variant unasked; the cat ends up as a spectator in the circus; a line of everyday xenophobia on the researcher's board was taken by neither model ([sections 12.2](../bifurcation-options/README.md#122-attractors) and [12.7](../bifurcation-options/README.md#127-what-the-models-leave-out-unasked)). These look like a producer's notes after a screening: make the hero likeable, make sure the ending is understood, take out what is unpleasant. Gemini said it more precisely than it meant to: the producer is "the market and the audience, incorporated into the production process". If this pull comes from the models' post-training on human preferences, it is a test screening held once and frozen into the weights.

That is a hypothesis, not a finding. The project's diagram labels this area "avoided unless asked" and deliberately does not name its cause; Foma's suggestion that "director, producer and curator are one post-training in three costumes" has not been tested.

Two more things carry over to film terms almost without loss. A default is a set from the studio's stock that the first line of the script replaces; an attractor is a note that comes back on every picture, whatever the script says. And a list of prohibitions maps the pull, in prompts as in the Hays Code: "no human female body" in a prompt marks where the image generator was going, and a negation often attracts what it names ("NOT a villain" produced an informer).

## 7. The AI readers as a focus group

The researcher's description of the method is "the AI readers as a cheap focus group": four models — ChatGPT, Claude, Gemini and DeepSeek — read each picture blind.

**Where the analogy holds.** The blind test gives back the viewer's position that the director has lost (section 4). That is what a test screening is for.

**Where it breaks.**

1. **The focus group is itself the default.** Pictures built on "she understands" were still read by blind readers as "she does not understand". Readers closed an open question ("a fool or an accomplice?" became "did not understand"). The researcher's own readings reached them mostly when they were written into the picture as words. A test audience is at least not the studio that wrote the script; here the readers, the directors and the image generators share the head of one distribution.
2. ***Blade Runner*.** After lukewarm sneak previews in Denver and Dallas in March 1982, the producers added a voiceover and a happy ending (checked). The project's analogue is the intertitle: Chomsky's "Colorless green ideas sleep furiously" reached two readers when its words were written on a vase in the picture, and nobody when the same forest had no words (tests [77](../../tests/77-colorless-green-ideas-two-pictures/README.md) and [78](../../tests/78-colorless-green-ideas-forest-alone/README.md)). Selecting pictures by a score of 4 of 4 would produce the theatrical cut of *Blade Runner*: the project's [hieroglyphs report](../hieroglyphs/README.md) shows that words and named objects are what reaches the readers most reliably. The producer's v6 rule, "a criterion for rejection, not for selection", is the guard; so far it is written into a prompt, not into the method.
3. **Agreement among the readers is not independent.** The December conversation proposed two tests of whether a meaning is really in a text: independent readers converge on it, and the text resists other readings. Four models with a shared corpus are not independent readers: 4 of 4 may be agreement on an attractor. The second test the project has in a usable form, the false hint as a control. A false fact was rejected by three readers of four; a false intent ("The idea was…") was accepted by all four, and two of them invented an invisible event to save it ([the psychological tests](../psychological-tests/README.md)). There the picture did not resist. The readers were also co-authors: Gemini read the dragon in the tavern as the "green serpent", the Ukrainian personification of drink, which neither the intent nor the hints contained.

## 8. Art councils and socialist realism

In a draft of an article the researcher calls socialist realism, in its colloquial sense of the Stagnation era, a "proto-slop": an averaged, censor-approved form with no content of its own, made as a ritual of loyalty. In the December conversation Claude put it the same way: a Soviet art council pulled towards the ideologically correct average, as a model pulls towards the probable one. The claim that constraints gave Soviet cinema its quality it called half true: we judge by the classics and not by the grey mass, and *The Commissar* spent twenty years on the shelf and *Trial on the Road* fourteen. Quality came from resisting the pull, not from the pull. The project's equivalent of that resistance are the moves that go past a genre's first word: a clockwork doll instead of a scribe, a complaint book instead of string-pulling.

The researcher brought a matrix for Ryazanov's *Office Romance* (1977): an anti-Soviet viewer who dislikes the film says Ryazanov served the regime; one who likes it says he slipped an anti-Soviet film past the censors; a pro-Soviet viewer who dislikes it calls it an anti-Soviet film that glorifies the petty-bourgeois; one who likes it credits the censorship. The second and third describe the same thing with opposite signs. Claude added that the diagonals agree as well: the viewers argue less about politics than about where the author's will lies, in the director or in the system.

**Where the analogy breaks.** Under censorship, Aesopian language worked because the audience had learned to decode it: a whole society became an active reader. Against the models' attractors the opposite worked. An attractor is not removed by a prohibition; it is displaced by naming the reading explicitly or by bringing an object that takes its place ([section 12.1](../bifurcation-options/README.md#121-how-to-tell-a-default-from-an-attractor)). A model reader does not decode a subtext; it fills it in with the default. Subtext reached the readers when they were given context ([the psychological tests](../psychological-tests/README.md)).

## 9. Eisenstein's machine and silent cinema

The deepest thing Tarkovsky offered is the opposition of **image** and **symbol**. The image, for him, cannot be decoded: it lives in continuous time and observation, in a face that attracts and repels at once. The symbol, the hieroglyph, the "director's find" is Eisenstein's line, which he argues with throughout the book.

The project's main rule, "meaning survives only if it is named and drawn", is Eisenstein's line. **The image generator is Eisenstein's machine, not Tarkovsky's.** What Tarkovsky calls the image does not survive generation: a millimetre of an eyelid, a relation, a face. What survives — a manga sweat drop, a caption, an object — he calls designation.

The researcher put the same thing in terms of an era: **AI generation today is silent cinema.** Eisenstein's hieroglyphic theory grew out of silent cinema and its limits, and Tarkovsky's remarks on it fit: Dovzhenko conveys a gunshot by horses raising their heads, which sound later turned into a cliché; Protazanov's actors "wink" at the audience, as default exaggerated smiles do; the camera angle tells who is good and who is bad, as the cage in the thought bubble does. Intertitles are the project's captions.

Where it breaks: silent cinema was complete on the axis that mattered most to Tarkovsky, observation. The image generator lacks two things: control of a continuous signal (the analogue of sound, which technology will probably bring) and observation (which it will not). So the grammar of the method is the grammar of silent cinema, and when "sound" arrives its workarounds will become clichés; and AI slop will not end with sound, because observation will still have to come from a human.

Tarantino's films, gone through with the project's table of Menippean devices, gave two lessons that transfer to pictures. Danger is named in words, in the wrong register: in the project's noir the threat was only in the tone, and nobody read it. And quote the specific, not the average: the yellow jumpsuit from *Game of Death* is a deliberate quotation in someone else's context, while AI slop is the unconscious average of a genre.

## 10. Reality in the frame: bloopers, glitches and documents

The researcher distinguishes two kinds of error in generated pictures. Glitches — a third leg, shapeless figures — do not occur in films. Bloopers do: a cup on the table before the waiter has brought the order, a bag that disappears and comes back. In film they happen because nobody noticed them while planning; in generation, because a detail was not written into the prompt, so they can be foreseen. And some unplanned things are worth keeping, as in film, where failed takes and unplanned events stay in the final cut. In one version of the cat joke the waiter talks to an empty chair. The researcher did not know whether it was a glitch or a blooper, and it gave them the reading that the cat was imagined, and then the mystical heroine of the manga.

![The empty chair](../bifurcation-options/img/bifurcation-empty-chair.jpg)
*Gemini's empty chair, which led to the bakeneko reading. From [Bifurcation of options](../bifurcation-options/README.md).*

Cinema has the same move: the fire in *Mirror*, and the snow that fell on still-green trees in Moscow on 25 September 1976, during the shooting of *Office Romance*. Ryazanov filmed it and lengthened the film by about three minutes to keep it (checked).

**The guitar.** In *The Hateful Eight* (2015) Kurt Russell's character smashes a guitar that Jennifer Jason Leigh's character has been playing. It was a museum Martin from the 1870s, not a prop. According to the film's sound mixer Mark Ulano, the plan was to cut and swap in a double, the information never reached Russell, and Leigh's reaction is real. In a podcast reported in October 2026, Dick Boak, a former director of the Martin museum, said he believes Tarantino staged it to get a genuine reaction; no public reply from Tarantino or Leigh has been reported (all checked). The researcher's observation came before any of this: at the first viewing their eye caught on Leigh's reaction as out of key with the acting in the rest of the film.

Three things follow, and each has a counterpart in the project.

- **A frame is a trace of an event, not of an intention** (Foma). The eye saw that the reaction was real; who arranged it, the eye cannot see. The project met this as a rule: a deliberate error cannot be told from an accidental one by the picture alone, and it reads as a statement only when the frame has explained where it comes from (Tarkovsky's rain indoors in *Solaris*, [Message geometry](../message-geometry/README.md#a-wider-class-lost-relations)).
- **Chance becomes authorial at selection** (Foma). The guitar may have been smashed by mistake or on purpose, but keeping this take was the director's decision. ChatGPT narrowed it: keeping the take makes someone answer for what the viewer was shown; what happened on the set depends on who knew what and did what, and these may be different people. In the project, the empty chair became authorial when the researcher built the manga on it.
- **Why the seam shows.** The researcher's point: an actor's real pain dissolves into the role (DiCaprio's cut hand in *Django Unchained*, Mortensen's broken toes in *The Two Towers*), but Leigh was not afraid for herself; she was afraid for an object of public value. Foma generalised: a seam appears where an object has two different prices, in the world of the film and in the world of the shooting. A body costs the same in both; for the character this is a guitar, for the actress an irreplaceable instrument. Two refinements. A viewer at a first screening cannot know the outside object; what they see is a mismatch between the feeling and what is in the frame, which is exactly "out of key". And Russell has said that Leigh had practised on that guitar, so the outside object may have been more than public property. The AI readers do the same with odd details: first they see the mismatch, then they decide whose it is, and with the question "a human or an AI?" the same detail switches from meaningful to accidental.

Foma also listed what authors do with a kept accident, and the project has all three: **appropriate** it (the empty chair became the manga's premise), **separate** it (Jackie Chan puts failed takes in the end credits; the project's "who came up with what" on every test page is the same frame), or **leave it inside** without a frame, as the guitar was left.

**Where the analogy breaks.** Generation has no level of what really happens in front of a camera. There is no guitar to break. Its place is taken by the corpus, which has causes of its own: penguins written into the prompt as white albinos came out looking like gulls (test [106](../../tests/106-shoggoth-list-as-a-stove/README.md)). So the December conversation's conclusion that the author answers ethically for the document changes its object. In generation nobody can be hurt on the set; what the human answers for is the selection and the publication, *excudit*.

## 11. Ageing

The December conversation explained why *2001: A Space Odyssey* looks better today than many films of the early 2000s: a 70 mm negative that can be rescanned; the things Kubrick refused (he tried to show aliens and gave up; he dropped Alex North's commissioned score for Strauss and Ligeti); a slow rhythm that was not fashionable in 1968 and so cannot go out of fashion. Novelty spoils first. Stylisation becomes style with time, as the stop-motion of *King Kong* (1933) did; failed realism becomes an error, as early computer graphics did.

For the project's pictures this is a prediction. The default look of today's image generators is our teal-and-orange grade, a cliché with a date on it. The project chose declared conventions — the cartoon, the lubok, ukiyo-e, the engraving — and the researcher holds that an open convention is more honest than an imitation. By the same logic these pictures should age better than photorealistic ones. And the method itself will age: when "sound" arrives, its workarounds will become clichés (section 9).

There is also moral ageing, on the viewer's side. The researcher's examples: Olga Ryzhova in *Office Romance*, once read almost unanimously as a victim, is now discussed on YouTube as a woman who harasses her former lover; Gosha in *Moscow Does Not Believe in Tears*, once a positive hero, as a drinker and a stalker. ChatGPT added that a viewer can keep both: the same scene is remembered exactly, while the attitude to it has changed. The AI readers have a horizon too, fixed by their version; that is why the project records each reader's mode, and why a reading count is dated.

## 12. Who is the author

The December conversation concluded that the author has not died but has lost the monopoly on meaning; that a film's authorship is distributed among director, producer, editor, composer, actors and even the weather; that authorship is a question, a criterion and selection; and that the reading of a film is relatively stable, the evaluation drifts with its era, and the document, the reality that got into the frame, is answered for personally. Foma corrected the last point: the document is interpreted too (real snow becomes meaning only through editing); what is not interpreted is the event on the set. Barthes takes away the author's power, not the author's guilt.

These conclusions are close to what the project's data suggest: the readers' first move is to reconstruct an author, selection is the last function left to the human, and responsibility does not disperse along the chain. The closeness should not be taken as confirmation. The film conversation was with Claude, one of its reviews is by a Claude persona, and this report is by Claude too; their agreement is not independent.

## Limits

- The film side of this report rests largely on conversations with models. The comparisons are analogies, useful where they point at a mechanism in the data, not evidence by themselves.
- The producer and director prompts of September are not published; their wording is quoted from [Bifurcation of options](../bifurcation-options/README.md), in translation.
- That the preference pull comes from post-training is a hypothesis. The project has not tested it.
- The proposed tests have not been run: the prompt with words about the reading against the prompt with only objects and actions (section 4), a clean "six directors" run with fixed lines, and a check of whether selecting by reader agreement pushes pictures towards captions.
- The guitar case is a single film scene; the researcher's first impression is recalled after learning the story, and the question of intent is open.
- Tarkovsky's remarks are cited from his book; film scenes are retold from memory, except the facts marked as checked.

## Materials

Reports: [Bifurcation of options](../bifurcation-options/README.md) (the producer, section 10; attractors and defaults, section 12) · [Noir, a fork, and a dragon's tooth](../psychological-tests/README.md) · [Plato's cave](../plato-cave/README.md) · [Message geometry](../message-geometry/README.md) · [Hieroglyphs and relations](../hieroglyphs/README.md) · [Director, target function or weak link](../target-function/README.md) · [Starting conditions](../../method/conditions.md).

Tests cited: [04](../../tests/04-rough-rewrite-chizhikov/README.md), [05](../../tests/05-rough-rewrite-sketchbook/README.md), [06](../../tests/06-cat-comic-lines/README.md), [77](../../tests/77-colorless-green-ideas-two-pictures/README.md), [78](../../tests/78-colorless-green-ideas-forest-alone/README.md), [94](../../tests/94-cave-meadow-listener-at-blinds/README.md), [95](../../tests/95-bulatov-krasikov-street-as-the-cave/README.md), [96](../../tests/96-cave-museum-diorama-series-and-titles/README.md), [106](../../tests/106-shoggoth-list-as-a-stove/README.md).

Checked facts:
- *Kinoautomat*, *Eno*, *Timecode*: checked on 15 November.
- *Blade Runner*: [Versions of *Blade Runner*](https://en.wikipedia.org/wiki/Versions_of_Blade_Runner).
- The snow in *Office Romance*: [Argumenty i Fakty](https://aif.ru/culture/movie/zima-v-sentyabre-na-semkah-sluzhebnogo-romana-48-let-nazad-vypal-sneg).
- *The Hateful Eight* guitar: [Screen Rant](https://screenrant.com/kurt-russell-hateful-eight-guitar-destroyed-accident/) (Ulano), [Guitar Player](https://www.guitarplayer.com/the-hateful-eight-1870-martin) and [Stereogum](https://stereogum.com/2514554/the-hateful-eight-antique-guitar/news) (Boak, October 2026; Russell's 2024 remarks).
- US Copyright Office: *Copyright and Artificial Intelligence, Part 2: Copyrightability* (January 2025), [summary by the Copyright Office](https://blogs.loc.gov/copyright/2025/02/inside-the-copyright-offices-report-copyright-and-artificial-intelligence-part-2-copyrightability/).
