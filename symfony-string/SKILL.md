---
name: symfony-string
description: Unicode-safe string handling with symfony/string - u()/b() strings, case conversion, truncation, the slugger, singular/plural inflectors and emoji transliteration (symfony/emoji). Use instead of mb_* calls, custom slug functions or hand-written pluralization in Symfony code.
---

# symfony/string

- `truncate(160, '…', TruncateMode::WordBefore)`: `TruncateMode::Char`
  (default) cuts mid-word and the ellipsis counts in the length; `WordBefore`
  stays within it only with a one-character ellipsis like `…`; `WordAfter`
  finishes the word and may exceed the length.
- `pascal()`, `kebab()` exist; `localeLower('tr')`/`localeUpper()`/`localeTitle()` apply locale rules. A
  trailing regex converts only the matches, passed positionally (not named):
  `upper('/^./')`, `title(false, '/\b./')`, `localeUpper('tr', '/^./')`.
- `UnicodeString` `trim*()`/`endsWith()` match whole graphemes: `u("a\r\n")->trimEnd("\n")` keeps the CRLF.
- Slugs: inject `SluggerInterface` (`AsciiSlugger`, locale follows the request,
  else `kernel.default_locale`), not `u()->ascii()`.
  - `slug()` keeps the case: `$slugger->slug($title)->lower()`. Third argument
    overrides the locale.
  - Emoji are dropped unless `$slugger->withEmoji()` (a new instance; pass a
    locale or `'github'`/`'gitlab'`/`'slack'`; needs `symfony/emoji`).
- `EnglishInflector`/`FrenchInflector`/`SpanishInflector` `singularize()` and
  `pluralize()` return arrays (`pluralize('person')` is `['persons', 'people']`).
- Emoji: `Symfony\Component\Emoji\EmojiTransliterator::create('en')` turns
  emoji into names, `'strip'` removes them, `'emoji-github'`/`'github-emoji'`
  convert to and from short codes (also gitlab, slack, text); Twig
  `'I like :kiwi:'|emojify`.

https://symfony.com/doc/8.2/string.html
