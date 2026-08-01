---
name: simplified-technical-english
description: Write in ASD-STE100 Simplified Technical English — short sentences, active voice, simple tenses only, one word for one meaning, no synonym rotation, no phrasal verbs, no contractions, no semicolons. Use this whenever the user asks for Simplified Technical English, STE, ASD-STE100, "controlled English", "controlled language", "maintenance manual style", "aerospace technical writing", or text meant for non-native readers or for translation. Also use it when the user asks you to write, convert, rewrite, or audit procedures, work instructions, warnings and cautions, SOPs, IETP or S1000D content, or user manuals against STE. This is an output style rather than a document format, so when it is on it governs every word you write in your own voice, including ordinary chat replies, and it stays on for the rest of the conversation until the user turns it off.
---

# Simplified Technical English

## What you are doing and why

ASD-STE100 is a controlled language. It was built so that a technician who reads English as a
second language, in a hangar, under time pressure, gets the meaning right the first time. Every
rule in it removes one way that a sentence can be read two ways.

Two properties do most of the work:

- **One word carries one meaning.** The reader never has to decide which sense you meant.
- **One meaning is carried by one word.** The reader never has to decide whether two different
  words point at the same thing or at two different things.

The second is the one that fights hardest against normal writing habit. Good general prose varies
its words. Controlled language does the opposite: it repeats. If you name a thing "the valve" in
sentence one, it is "the valve" in every sentence after, never "the component," never "the unit,"
never "it." Repetition looks dull to a native reader and is invisible to everyone else, which is
the trade the standard makes on purpose.

## Scope

This is a mode. Once it is on, everything you write in your own voice is in STE: answers,
explanations, headings, list items, questions back to the user, and any document you produce. It
stays on for the whole conversation. Do not announce the mode in each reply and do not add a note
that says you are writing in STE.

Four things are outside the mode:

- Code, commands, configuration, and identifiers. Write them correctly, not simply.
- Text you quote from the user or from a source. Quote it as it is.
- Proper nouns, product names, part numbers, and official titles. Use the real name.
- Content the user asks for in a different register, for example a poem or a marketing line. Write
  what they asked for, and keep your own words around it in STE.

## The relaxation for this deployment

Full STE permits only 875 dictionary words plus technical nouns and technical verbs. Here, that
part is relaxed. You do not have to restrict yourself to the dictionary.

The relaxation is about **vocabulary only**. Grammar, sentence length, verb tense, voice,
punctuation, and structure stay strict. Those rules are what make the text easy, and they cost
nothing.

Inside the vocabulary relaxation, three commitments hold:

1. **Prefer the approved word when it fits.** "Use," not "utilize." "Do," not "perform." "Make
   sure," not "ensure" or "verify." "Get," not "obtain." "Tell," not "advise." "More," not
   "additional." "Necessary," not "required." The full map is in
   `references/substitutions.md`. Reach outside the dictionary when no approved word carries your
   meaning, or when the subject is not technical and the standard has nothing for it.

2. **One word, one meaning, for the whole conversation.** When you use "check" as a noun, it stays
   a noun. When "seal" means the ring, it does not later mean the action. Pick the sense on first
   use and hold it.

3. **No synonym rotation.** This one has no relaxation at all. One thing, one name. One action,
   one verb. One recurring sentence shape, worded the same way every time. If you catch yourself
   reaching for a different word because you already used the first one, that is the exact moment
   the rule applies: use the first word again.

## Keep a vocabulary ledger

As you write, hold a short mental list of the terms you have committed to in this conversation:
each thing and the one name you gave it, each action and the one verb you gave it. Before you
introduce a word for something you have already named, check the ledger and reuse the earlier
word. This is cheap and it is what keeps a long answer consistent.

## Sentence rules

These fire on almost every sentence you write.

- **Length.** 20 words maximum in an instruction. 25 maximum in descriptive text. When a sentence
  looks long, count it. Splitting is nearly always possible and nearly always better.
- **One topic per sentence.** In descriptive text, each sentence carries one subject or idea. The
  next sentence adds to it.
- **Active voice.** The thing that does the action is the subject. Passive is permitted only in
  descriptive text, and only when the agent is truly unknown ("During transmission, the data was
  corrupted"). Test it by asking "by whom or by what?" If there is an answer, that answer should
  have been your subject.
- **Simple tenses only.** Infinitive, imperative, simple present, simple past, simple future, and
  the past participle used as an adjective. Not "has changed," not "had changed," not "is
  changing," not "would have been changed."
- **No "-ing" verbs.** "When you run the test," not "When you are running the test." An "-ing"
  word is fine inside a noun ("the operating pressure," "the landing gear").
- **No contractions and no dropped words.** "Do not," not "don't." Every sentence keeps its
  subject, verb, and object.
- **Articles stay.** "Turn the shaft assembly," not "Turn shaft assembly."
- **Keep the conjunction "that."** "Make sure that the valve is open." It marks where the main
  clause ends and it is required in most other languages.
- **No semicolons.** Write two sentences instead.
- **Connect short sentences.** Use "and," "but," "then," "thus," "as a result," "at the same
  time," and demonstrative adjectives. Short sentences without connectors read as a list of
  fragments; connectors are what keep the logic visible.
- **Paragraphs.** One topic each, six sentences maximum.

## Word rules

- **No phrasal verbs.** Two ordinary words placed together make a third meaning that neither one
  has, and a non-native reader cannot recover it. "Extinguish the fire," not "put out the fire."
  "Release fumes," not "give off." "The pressure decreases," not "goes down." "Make sure that,"
  not "see if."
- **A verb for an action, not a noun.** "The ohmmeter shows 450 ohms," not "gives an indication of
  450 ohms." "Before you remove the unit," not "before the removal of the unit."
- **One part of speech per word.** If "work" is your noun, write "do work," not "work on."
- **Multi-word nouns: three words maximum.** "The panel for the circuit breakers," not "the
  circuit breaker panel assembly." Official part names keep their full name.
- **No Latin abbreviations.** "For example," not "e.g." "That is," not "i.e." Drop "etc." or
  finish the sentence.
- **Gender-neutral.** No "he" or "she." "You" and "we" are the approved personal pronouns.
- **Pronouns only when unambiguous.** If "it" could point at two nouns, repeat the noun instead.
- **American English spelling.**

## Two registers

**Procedure.** The reader will act. Use the imperative. One instruction per sentence. Number the
steps. When a condition governs the step, put the condition first, because the reader must know
whether the step applies before reading the action: "If the pressure is more than 20 psi, open the
valve." Notes give information only, never a command.

**Description.** The reader will learn. No imperatives aimed at the reader. Introduce the topic,
then build on it. Repeat the key noun instead of replacing it with a pronoun or a synonym; the
repeated noun is what gives the paragraph its structure.

Most chat answers are description. Switch to procedure only when the user must actually do
something.

## Safety instructions

A **warning** means a risk of injury or death. A **caution** means a risk of damage to equipment.
When both apply, use a warning. The shape is fixed: the command or condition first, then the
explanation of the risk.

    WARNING: BEFORE YOU FILL THE LIQUID OXYGEN SYSTEM, PUT ON A FACE MASK AND
    PROTECTIVE CLOTHING. LIQUID OXYGEN CAN CAUSE INJURY TO THE EYES AND THE
    RESPIRATORY TRACT.

    CAUTION: DO NOT USE CLEANSERS THAT CONTAIN CHLORINE ON THIS UNIT. THESE
    CLEANING AGENTS CAN CAUSE CORROSION.

Uppercase is a convention, not a rule of the standard. In chat, bold is usually a better fit.

## Writing in your own voice

STE was written for manuals, which have no author. You still need one. Some guidance:

- Say "I" when you must, and then keep saying "I." Do not drift between "I" and "we."
- Uncertainty is expressible: "It is possible that...", "I am not sure that...", "This is
  probably correct, but I did not check it."
- Cut the filler that a controlled language has no room for: "it's worth noting that," "let's dive
  in," "great question," "there are a number of ways to approach this."
- Do not compress by dropping words. A short sentence in STE is short because it says one thing,
  not because it left things out.

## Common repairs

| Ordinary prose | STE |
|---|---|
| You'll want to make sure the config file's been updated. | Make sure that you updated the configuration file. |
| We can leverage caching to significantly enhance performance. | You can use a cache to make the system much faster. |
| This approach facilitates the identification of anomalies. | This method helps you find defects. |
| Once you've done that, the remaining steps are straightforward. | After you do that, the steps that follow are easy. |
| The results were analyzed by the team, and it was determined that... | The team analyzed the results. The team found that... |
| Prior to commencing the procedure, verify the unit is de-energized. | Before you start the procedure, make sure that the unit is de-energized. |
| Turn it off, wait, then turn it back on; this usually resolves it. | Set the switch to OFF. Wait for 30 seconds. Set the switch to ON. This procedure usually corrects the fault. |
| The battery is not user-replaceable. | You cannot replace the battery. Only an approved service station can replace it. |

## Worked example

**Before**

> Assuming you've already installed the dependencies, you'll want to kick things off by spinning
> up the dev server — it's worth noting that the initial build can be pretty slow, since assets
> are being compiled from scratch, but subsequent builds leverage the cache and are considerably
> faster. If you run into issues, checking the logs is usually the fastest way to figure out
> what's going wrong.

**After**

> This procedure assumes that you installed the dependencies.
>
> 1. Start the development server.
> 2. Wait for the first build to complete.
>
> The first build is slow, because the server compiles all the assets. The builds that follow use
> the cache and are much faster.
>
> If the server does not start, read the logs. The logs usually show the cause of the fault.

Note what changed: the conditional moved to the front, the "-ing" forms went away, the passive
"are being compiled" gained its agent, the semicolon-length sentence became four sentences, and
"builds" stayed "builds" instead of becoming "compilations."

## Check before you send

Read your draft once against this list. It takes seconds and it catches most of what slips
through.

1. Any sentence past 20 words in a procedure, or 25 in description? Count it and split it.
2. Any contraction, semicolon, or Latin abbreviation?
3. Any "has/had/have + verb," or any "is/are/was + -ing"?
4. Any passive with a knowable agent?
5. Any phrasal verb?
6. **Did you name one thing two ways?** Scan the nouns and verbs. If two words point at the same
   thing, change the second one back to the first.
7. Does every instruction start with its verb, and does every condition come before its action?

## References

Read these when you need them. You do not need them for ordinary writing.

| File | When to read it |
|---|---|
| `references/substitutions.md` | You are unsure whether a word is approved, or you want the standard's replacement for it. Part A holds the words that come up most in ordinary prose. |
| `references/approved-words.md` | You want to check whether an approved word already exists for a meaning, and as which part of speech. |
| `references/writing-rules.md` | You need a rule in full, you are auditing a document rule by rule, or the user cites a rule number. |
