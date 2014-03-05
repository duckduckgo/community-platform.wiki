See [The Mission](https://github.com/duckduckgo/duckduckgo/blob/master/lib/DDG/Manual/Translation.pod)

# Components

## Sites:

### duckduckgo-publisher/share/core

Contains common elements between all sites.

**(Where is the css?)**

### duckduckgo-publisher/share/core

Markup for individual sites. Tokens wrapped in `l()` calls.

## Code

From [The Mission](https://github.com/duckduckgo/duckduckgo/blob/master/lib/DDG/Manual/Translation.pod#token-translation-functions)

```
  l(            msgid,                      ... )
  ln(           msgid, msgid_plural, count, ... )
  lp(  msgctxt, msgid,                      ... )
  lnp( msgctxt, msgid, msgid_plural, count, ... )
```

https://github.com/jbarrett/duckduckgo-translate

# Phases

## Tokenisation

This is a manual process in which text elements of a site are split up into tokens.

## Translation

Tokens -> Community platform -> Locale package

## Deployment

Locale packages -> servers

# Data flow

There will be a snazz diagram, like so:

```
  .----------------.
  | Ducky  Quacks! |
  '----------------'
           |
        Tokens
           |
           v
          \o/           A human with   
           | <----------excellent brain
          / \
           |
         Zigs
           |
           v
  .----------------.
  | Great Justice! |
  '----------------'
```

# Scripts/Code

## script/ddgc_translations_check.pl

## script/ddgc_translations_imex.pl

## script/ddgc_token_imex.pl

## po2json

# Community platform

## [DDGC::LocaleDist](https://github.com/duckduckgo/community-platform/blob/master/lib/DDGC/LocaleDist.pm)

## [duckduckgo-publisher](https://github.com/duckduckgo/duckduckgo-publisher)

Also requires `HTML::Packer` and `JavaScript::Value::Escape`

http://dontbubble.us/?kad=en_GB - no flag, wrong language.

https://github.com/duckduckgo/duckduckgo-translate

`name_in_english => decode_base64('R2VybWFuIG9mIEdlcm1hbnk=')` - why? UTF-8 in source is well supported. JS problems? Perl problems?