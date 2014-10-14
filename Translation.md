### Do you want to help us translate?
Just create an account on https://duck.co/translate and you are set to go.

### For background information about Translation.
Please go to page [Translation System](https://github.com/duckduckgo/community-platform/wiki/Translation-System).

# Tokens
So called tokens, which are the main part of all the flows about translation. 
Coders are making tokens in the code, the templates or wherever it's needed. Those tokens define the texts that have to get translated. So, a very important point here is to understand that the text that has to be translated is the token. Let's see some examples of templates that make it easier to understand this system.

### Simple token
Example of a simple token is _[todo: add screenshot]_. This defines a simple token with the tekst _[add seen text of the screenshot]_. 

Gettext, our translation storage, actually has no data file for these so called tokens itself because the text data file only contains the token AND a translation. To have a good normalization, we store this in our database under the same fieldname as expected by gettext. Those tokens are stored in the database of our community platform.

In the general translation interface of the community platform, you normally see a list of those tokens, but we will explain the translation interface later. 
You can see the text to translate right next to the word **Term(Singular)** on top.
Below you see the **Translations:** from you or other users.

### Token with context
As you can see, the above example was a simple token, it is just text, it does not really concern any of our problem cases. A problem case would be, for example, the token **Medium**. This is a very very vague word, you need a bit of a context to really find the right translation, even if you think that it is very clear in English, you can imagine that a lonely Medium can be in lots of different kinds of **context**. Gettext offers here the option to give a so called context additional to a token, which allows us to give a bit more "context" without changing the token itself.

_[todo: add screenshot]_

As you see, above the word that has to be translated, you see **Context**, which SHOULD not be taken as the real description for the context, on contrary. This context helps everyone working with the tokens to find this specific token in the code, templates or wherever it needs to be coordinated.

A much clearer description is in the **notes** for this token. More and more notes are filled with a link to a picture that shows you exactly where the token is used on the domain.

So here is already a very first thing to take care of, if you are responsible for working with tokens, you can't give everything a context, else the reusage of tokens is much harder.

### Placeholders in tokens
Placeholders in tokens are giving many options to make the displaying of the text more fine tuned. Often it is required that inside the text itself you put a special wrapping for the display, like HTML. This can be achieved with placeholders. This allows the translator to move the dynamic text to another place, which is more proper in his language (like if it would be right to left, the placeholder might be more left). 

Two things are happening in the translation system:
At first gettext will try to find the translation for this given token, and in the translation the translator also keeps this placeholder %s. After this translation is found, for example going Pirate:

> %s, ahoi! hrrr

Given this translation example, the translated text for a user switched to Pirate, with the username Doe, would be:

> Doe, ahoi! hrrr

### Placeholders and grammatical numbers
### Combined tokens

## Voting

# Domains

# Standard agreements
This short list is to know about what basic things you, as a translator, need to know about rules we agreed upon.
* All translations are informal