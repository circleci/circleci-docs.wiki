This document describes style guidelines for CircleCI documentation.

# Overview

For general technical writing style guidelines,
see [Technical writing style](https://en.wikiversity.org/wiki/Technical_writing_style).

We also have a short list of guidelines
that take precedence over the general guide.

## Markdown

To keep the emphasis on prose,
use markdown or asciidoc instead of plain HTML.
Refer to the [Markdown documentation](https://daringfireball.net/projects/markdown/syntax) or [Asciidoctor user guide](https://asciidoctor.org/docs/user-manual/) for more details.

## Titles

Titles should begin with an action verb.

**NO**: "Cats"

**YES**: "Grooming cats"

## Headings

Since Jekyll automatically turns titles into h1 headings,
only use h2 - h6.

Headings should not be questions
unless in an FAQ.

When referencing headings in prose,
do not use quotes.

Use sentence case for all headings.

## Links

Links should explicitly name the document or section
to which they are linking.

**NO**: See here for info on [adding project-level environment variables](https://circleci.com/docs/2.0/env-vars/#adding-project-level-environment-variables).

**YES**: Refer to the [Adding Project-Level Environment Variables](https://circleci.com/docs/2.0/env-vars/#adding-project-level-environment-variables) section of the Environment Variables document.

### Relative links

Links to other CircleCI documentation should use Liquid filters
to prepend the `baseurl` value.
This looks like:

[Adding Environment Variables]({{ site.baseurl }}/2.0/env-vars/#adding-environment-variables).

### Reference links

For ease of reviewing,
use **inline** links instead of **reference** links.
Refer to the [Link section](https://daringfireball.net/projects/markdown/syntax#link) of the Markdown documentation for more details.

## Lists

Use numbered lists for steps.
For all other lists, use normal bullets.
Always capitalize the first word in each item.

**NO**:

There are two kinds of people:

  1. Dog people.
  2. Cat people.

**YES**:

There are two kinds of people:

  - Dog people.
  - Cat people.

## Tables

When creating tables,
add the following inline attribute
for improved borders between rows and columns:

```
Key | Required | Type | Description
----|-----------|------|------------
version | Y | String | Should currently be `2`
{: class="table table-striped"}
```

## Bold and terms

Reserve bolding for terms
that are defined either in the [CircleCI Glossary](https://github.com/circleci/circleci-docs/tree/master/jekyll/_cci2/glossary.md/)
or on an external site.

## Abbreviations

Do not use the abbreviations "e.g." or "i.e.".
Instead, use "for example" and "that is", respectively.

## Dashes and semicolons

Avoid semicolons and dashes (_en_ or _em_)
to split sentences.
Instead, add a new sentence,
or use commas and periods.

## Word preferences

As in any language, there are many ways to say things.
This is usually liberating, but, in documentation, consistency rules.
Below is a list of CircleCI-specific word preferences.

### Ampersands

Do not use ampersands (&) as a substitute for the word "and".
The ampersand is used in logical notation
for the binary operator _AND_.

**NO**: "Jack & Jill went up the hill."

**YES**: "Jack and Jill went up the hill."

### Referencing CircleCI

When referring to CircleCI as a company or group,
use "CircleCI" instead of "we".

**NO**: "We have ways of making you talk."

**YES**: "CircleCI has ways of making you talk."

### Recommending user actions

When recommending a user action,
use "consider" instead of "we recommend" or "we suggest".
Never say "please".

**NO**: "Please take out the trash."

**YES**: "Consider taking out the trash."

### Specifying a tool

When specifying a tool or way of performing an action,
use "using" instead of "via".
The latter is harder on non-English speakers.

**NO**: "Escape via the viaduct."

**YES**: "Escape using the viaduct."

### Once upon a time

Do not use the word "once".
It is colloquial
and can be confused for "one time".

**NO**:
"Once you see it,
you cannot unsee it."

**YES**:
"After you see it,
you cannot unsee it."

### Don't whitelist

Do not use the terms Whitelist/Blacklist. Instead say Safelist/Blocklist.