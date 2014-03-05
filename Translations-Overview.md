See [The Mission](https://github.com/duckduckgo/duckduckgo/blob/master/lib/DDG/Manual/Translation.pod)

# Phases

## Tokenisation

## Translation

## Deployment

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

Translations! Flags! Great, except when...

http://dontbubble.us/?kad=en_GB - no flag, wrong language.

`name_in_english => decode_base64('R2VybWFuIG9mIEdlcm1hbnk=')` - why? UTF-8 in source is well supported. JS problems?
