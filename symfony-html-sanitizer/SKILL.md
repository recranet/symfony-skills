---
name: symfony-html-sanitizer
description: Sanitize user-submitted HTML with symfony/html-sanitizer - named sanitizers, allowed elements, attributes and URLs, the form sanitize_html option and the Twig sanitize_html filter. Use whenever a Symfony project stores or renders user-provided HTML (WYSIWYG output, comments, rich text), even if the user asks for HTMLPurifier, strip_tags() or a regex.
---

# symfony/html-sanitizer

Sanitize on write: the form option on the field that takes the HTML, or the
sanitizer service before persisting HTML from anywhere else (API, import).
Store the result and render it with `|raw`; don't sanitize again on read.

```yaml
framework:
    html_sanitizer:
        sanitizers:
            app.comment_sanitizer:
                allow_safe_elements: true
                allowed_link_schemes: ['https', 'mailto']
                force_attributes:
                    a: { rel: 'nofollow noopener' }
                max_input_length: 100000
```

```php
$builder->add('body', TextareaType::class, [
    'sanitize_html' => true,
    'sanitizer' => 'app.comment_sanitizer',
]);

public function __construct(
    #[Target('app.comment_sanitizer')]
    private HtmlSanitizerInterface $sanitizer,
) {}
```

- URL keys take `allowed_`: `allowed_link_schemes`, `allowed_link_hosts`,
  `allowed_media_schemes`, `allowed_media_hosts`; the others mirror the
  methods (`allow_relative_links`, `allow_elements`, ...).
- `framework.html_sanitizer` is an alias of the `html_sanitizer` root key
  (HtmlSanitizerBundle, shipped by symfony/html-sanitizer).
- Without a target (`HtmlSanitizerInterface`, the `html_sanitizer` service, the
  form option without `sanitizer`, `|sanitize_html`) you get the `default`
  sanitizer, `allowSafeElements()` with the default URL rules.
- Autowiring by parameter name alone is deprecated.
- `sanitize_html` (TextType and subtypes) runs in `PRE_SUBMIT` (priority
  10000), so transformers and validation see the sanitized value.
- Twig: `{{ html|sanitize_html('app.comment_sanitizer') }}` for HTML that did
  not pass through a sanitizer on write.
- A named sanitizer starts empty, and anything not allowed is dropped together
  with its children, text included. Start from `allow_safe_elements`;
  `allow_static_elements` also keeps `class`, `style` and form controls (CSS
  injection, click-jacking).
- `default_action: block` (`defaultAction(HtmlSanitizerAction::Block)`)
  removes unconfigured elements but keeps their children; `allow` keeps them
  without attributes.
- `allowElement('a', ['title'])` / `allow_elements: { a: ['title'] }` replaces
  the element's attribute list: after safe elements, `a` loses `href`. `'*'`
  is every W3C-known attribute, unsafe ones (`class`, `style`) included, but
  never `srcdoc`: add it with `allowAttribute('srcdoc', 'iframe')`, always with
  `forceAttribute('iframe', 'sandbox', '')`.
  `allowAttribute('class', ['p'])` / `allow_attributes` is subtractive: it
  also removes the attribute from every other allowed element.
- URL defaults: link schemes `http`, `https`, `mailto`, `tel`; media schemes
  `http`, `https`, `data` (so `data:` images pass); any host; relative links
  and media are dropped.
- `force_attributes` values are written verbatim, without URL sanitizing.
- Input longer than `max_input_length` (default 20000 bytes) is silently
  truncated; raise it for rich text, `-1` for no limit. Invalid UTF-8 returns `''`.

https://symfony.com/doc/8.2/html_sanitizer.html
