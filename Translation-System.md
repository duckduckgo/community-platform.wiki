# What is translation
People who have never attempted a translation project might not be aware of the problems which can arise. We would like to explain some of the fundamental difficulties.

### Word order
The importance of word order varies significantly from language to language.
In some, a case system might make sentence structure very clear with little importance placed on the order of words; in others, word order might be key to conveying a particular message. An example, consider the sentence "You have x messages". This could be broken down into

`'You have ' + $count + ' messages'`

This would lead to issues further down the line. Translating only the first and last snippets and reintroducing them into the original sentence, with the original order, might not yield a coherent sentence in the target language, because of the way in which different languages work, and the way in which words are ordered.

### The issue with direct translation
Not every word has a direct translation in every language. There are many cases where the meaning of a word will vary greatly because of the context that the word is in. 

A concept which may be defined by a single word in the original language may have many different corresponding words in the target language, 
be it because the target language is more nuanced in general or because the specific subject is particularly well-defined in the target language.
An example of the issues with direct translation is shown below.
In German airlines, it is quite common to read the following:

`"Bitte anschnallen!"`

The meaning of this sentence is equivalent to the following English sentence:

`"Fasten your seat belts!"`

However, translating "Bitte anschnallen!" to English would yield this sentence:

`"Please fasten!"`

This sentence is clearly lacking, and whilst the meaning can be inferred from context, it would sounds unnatural to most native English speakers. 
A native German speaker would be very unlikely to use the direct translation of the English sentence:

`"Bitte festschnallen mit ihrem Sicherheitsgurt!"`

This sounds just as unnatural to German speaker as "Please fasten!" does to English speakers. To make the translation sound more fluid and "human" requires, unsurprisingly, a human element. 

Translation software is currently unable to take into account context and select from a list of translations, leading to "errors" such as in the examples above.

### Right to left
This is a huge difference in the web interface. 
This changes about most punctuations and of course the flow of the page itself, even if you force a specific order, you must revert it from right to left.
### Grammatical numbers
In most languages (like English), there are 2 so called grammatical cases for numbers: 
B<singular> and B<plural>. In those languages B<plural> is used, if you have none, or many. And B<singular> is only used if you have just one:

`You have 1 message.`

`You have 2 messages.` (or also 0 or more than 2)

In other languages, there are up to 5 different cases for plural. 
It Sometimes depends on complex maths which we don't like to explain, but luckily the world has defined logic for this. 
This is a concept implemented in gettext, so this form is what we actually use, because our implementation is on top of gettext for most base infrastructure. 
The English (and most other languages) plural definition for gettext is:

`nplurals=2; plural=(n != 1)`

This describes the logic we've mentioned above, that we have 2 grammatical numbers (singular and plural), and the first plural form is used, if the amount described is not 1.

All these definitions are fixed. You can find them on http://translate.sourceforge.net/wiki/l10n/pluralforms.

Example:
In Slovak (the language spoken in Slovakia) there are 3 "plural forms", defined by this gettext definition:

`nplurals=3; plural=(n==1) ? 0 : (n>=2 && n<=4) ? 1 : 2`

So the text above would require 3 cases:

`Mas 1 spravu.`

`Mas 2 spravy.` (or 3 and 4)

`Mas 5 sprav.` (or also 0 and more than 5)

### Gender cases
Also relevant in most languages, is the gender, which might have influence on the case of the word. 
We just mention it in this documentation as an element that could be taken into concern.

# Translation System
We use our own community platform for managing all the translations. This allows us to make very individual concepts and workflows specifically.
Integrating the translation with socializing components and more visualization options is a key that allows us to give people who translate the texts the optimum environment for understanding the deeper meaning of the text to translate.
## Storage
## Locale::Simple
## Sprintf
## Token scraping
## Token translation storage
## Overlapping tokes
***
> _(Token domain translation functions)_
