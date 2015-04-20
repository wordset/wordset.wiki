At Wordset, we want to build a system that works roughly well for every major language on the planet and is built to express the huge amount of variety existing in formalized language and it's usage. In this attempt, we will fail in many ways, but it is still our goal. Language is too complex to do perfectly, and if we actually attempted perfection, the project would stall and fail. We must move forward and address complexity as we go along.

There are three major concepts / layers to our handling of language. 

* Language Group - (aka, English, German, Spanish, Mandarin, etc) Traditional, top-level languages. We are planning on only supporting the 10-20 most popular languages in the world. Smaller languages have a ton of value and there are projects to keep them alive. However, we are going to focus on the major languages of trade and interaction.
* Dialect Group - (aka, American English, High German, Basque French) These are recognized and formalized subsets of the main language groups. Categories that are not considered entirely distinct languages, but have heavy differences in spelling, grammar, and history. In order to be a dialect, we would look for characteristics of having a published dictionary, or learning materials. For instance, Boston American English is a group of English speakers with some variety to the language, however it is not a formalized dialect, and represents a smaller difference from American English, than would say Creole, which has major grammatical and historical differences from American English.
* Region - (aka, Southern American English, Banlieue French) A very important aspect to this project is our urge to track and understand realistic regional, temporal meanings and understanding of words. In order to do this, we are making the fairly radical decision (against tradition) to not formally handle regionality as a category. That is, we are going to avoid marking things directly as "Southern American English" vs "Southern Georgia American English"... instead we are going to utilize technology to build tools to track realistic understanding without borders. Our goal is to generate geographic maps of usage and understanding. That is, the word "nekked" being southern informal for "naked" would be something that we'll strive to produce an actual map of usage across the US, without falling into formalized categories. The Southeast of the US would be red hot on that term, and the north east would be indicated as non-users. We plan on collecting this data by building games that are both fun and help us collect this data.

![](http://chart.apis.google.com/chart?cht=t&chs=440x220&chd=t:0,100,50,32,60,40,43,12,14,54,98,17,70,76,18,29&chco=FFFFFF,FF0000,FFFF00,00FF00&chld=ALCACOSCUTNMARILNMWIAKIAMDTNNDOH&chtm=usa&chf=bg,s,EAF7FE)

Initially, we are focusing only on Language / Dialect, and then will move onto building out tools for regionality.

## English – EN ##

### Base words
Base set of words was imported from [Wordnet](https://wordnet.princeton.edu/).

### Dialects
There are two main English dialects: British English and North American English. These two main dialects have sub-groups. In North American English there will be U.S., Canadian, AAVE, and Creole. In British English there will be U.K., Ireland, India, Australia, New Zealand, South African, and Caribbean. 

Discussion of this grouping is found [in this GitHub issue](/wordset/wordset/issues/14).

## German – DE ##

### Base words
Not been chosen yet; here are some possibilities:
- OpenThesaurus: [https://www.openthesaurus.de/about/download](https://www.openthesaurus.de/about/download) – this is just a list of words, though, no meanings associated with it
- Full Lexicon: [http://www.danielnaber.de/morphologie/index_en.html](http://www.danielnaber.de/morphologie/index_en.html), plus [extra information on the Daniel Naber one](http://www.wolfganglezius.de/doku.php?id=cl:morphy#download)

### Dialects
Austrian, Swiss, and German are the three main types of German. 

I don't know if/how we'll classify the more granular regions of these countries. I believe that there's far more regionality than that. We (or whoever helps us lead the DE-branch) would have to decide how much dialect to include.

## Norwegian – NO ##

### Base words

### Dialects
Norwegian has two variants: Bokmål and Nynorsk.
