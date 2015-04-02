**WORK IN PROGRESS**

Wordset is our baby. We've built it to a point that it's actually currently the most full featured collaborative data project out there. It's a project that we really believe in and what makes us love it is that it has so many things we *could* do, that it's mind boggling. Deciding what we are actually going to end up doing is the hardest task of all. What are we going to focus on?

This is an attempt to write up the goals of the project over the coming months (I almost wrote "couple of months", but public documents aren't a place to be too eager). There are lists of things that need to get done to match the goal above, and they are tagged as Project, Community, API, or UI.

### Multi-language support

We can't claim to revolutionize language and only do it for English. It's absolutely critical that we expand out into at least one other language in the coming months. In order to do this, we'll need to do some things first..

- [ ] API- change the data models, mostly POS-per-language, proposals-per-language, wordlist-per-language, etc
- [ ] API- change the API to accept a lang parameter
- [ ] UI- integrate with a localization engine for the front end.. the buttons can't be in english!
- [ ] UI- teach the Ember-Data models to know about languages
- [ ] UI- update the app to not use the static POS system, and learn to dynamically load the list
- [ ] UI- update paths from "word/sushi" to "en/sushi", etc.
- [ ] UI – display other aspects of a word not present in EN (e.g. in DE, the case or gender; in NO, Bokmål or Nynorsk)
- [ ] Project- find a good starting dictionary for a particular language
- [ ] Project- select which language we are going to expand into first
- [ ] Community- put up a "sign up to help" link to start collecting people who can help in each language
- [ ] Community- select a set of founding editors for another language (the last 3 kind of go together)

### Seqs (Sequences)

Seq (SEEK) is short for "sequence", our technical term for a sequence of characters. For instance, "asdfs" is a seq. It's not a *word*, but it is a seq. Why does this matter? Why the hell does this get a header? Why are you making up terms? Well, it all boils down to a lot of the conversations we've had about making the system flexible, and supporting different spellings, regions, etc. 

In v1 of Wordset, a "word" has a single "headword", which is the official dictionary term for the primary spelling of a word. It's the thing you look up. For instance, in an American dictionary, looking up "color", you'd see "color" in bold, and that spelling is the headword. Then, below, might be a note about commonwealth spelling of "colour". Well, as a multi-dialectal team, we certainly don't like headwords to be like that. The headword is a required cheat in a traditional dictionary, but we don't have those limitations. 

So, imagine seqs are every possible combination of letters... "collor" "color" and "colour" are all in there. "collor" isn't attached to any wordset, but "color" and "colour" both are attached to the same wordset, both being tagged with regionality (see the later discussions of this). Also, notice that we're using the term "wordset" instead of "word". "Word" seems pretty useless once you think about it. Is it a spelling? Is it a meaning? Hence, we are calling collections of meanings, "wordsets".

Also, why technically include misspellings as Seqs? Why not just call it Spellings? Because, we do actually want to deal with realistic usage of language, and in some ways, that actually includes common typos, misspellings, etc. We still want Wordset to primarily represent actual *meaningful* attempts at real communication, but that doesn't mean that we should pretend that misspellings totally don't exist, especially in our fundamental data structures. This is Computer Science, people! :)

Switching to this much more freeform system we think is important for building out the future of Wordset. 

- [ ] API- Words split into Seqs -> Wordsets
- [ ] API- Change the API to include seq searching
- [ ] UI- Loading a page "/word/sushi" should load the Seq "sushi" and then grab it's associated wordset (note: the example path there will change with multi-language)

### Multi-dialect/region support

One of the things we're most excited about, is to help organize the languages that we are documenting. And, part of that is definitely fleshing out a far richer dialectal / regional notation and searching system than anyone else. Every language has lots of variety and we want to express that and help notate that. And, in fact, Hampton and Michael both write/speak a merged version of UK and American English, since their native dialects were different. Expressing this kind of stuff has been one of the hardest things to wrap our brains around, but we have a pretty solid idea at this point and think we are ready starting to implement it.