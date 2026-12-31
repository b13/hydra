# Hydra. So many Head(er)s.

This extension allows to add response headers on a per site base without using TypoScript.

If you have only one set of response headers that you want your TYPO3 websites to send, it might be a good idea
to configure the headers directly in your webserver. However, there might be the requirement that different
sites inside the same TYPO3 system have to send different headers. In such a case, this extension provides the
functionality to configure response headers in the site configuration.

## Example

In the site config simply specify the headers:

```yaml
responseHeaders:
  Content-Security-Policy: "default-src 'self';"
  Referrer-Policy: "no-referrer-when-downgrade"
  X-Content-Type-Options: "nosniff"
  Permissions-Policy: "camera=(), geolocation=(), microphone=(), payment=()"
  X-Frame-Options: "SAMEORIGIN"
```

To improve maintainability of header configuration with many parts like `Permissions-Policy`,
each header can be configured as a list. The list items will be concatenated to one string when the header is added.
The above example could be rewritten like this:

```yaml
responseHeaders:
  Content-Security-Policy: "default-src 'self';"
  Referrer-Policy: "no-referrer-when-downgrade"
  X-Content-Type-Options: "nosniff"
  Permissions-Policy:
    - "camera=(),"
    - "geolocation=(),"
    - "microphone=(),"
    - "payment=()"
  X-Frame-Options: "SAMEORIGIN"
```

Those headers will be added via a middleware to responses only for the corresponding site.

## Content Security Policy

TYPO3 can send a `Content-Security-Policy` header per site on its own, including nonces and violation
reports. See the [TYPO3 documentation](https://docs.typo3.org/permalink/t3coreapi:content-security-policy)
for the setup in `csp.yaml`.

Use either TYPO3 or Hydra for this header, not both. Hydra adds its header to the one TYPO3 already sends,
and browsers then enforce both policies, so only what both of them allow will load.

## Credits

Hydra is maintained by [b13 GmbH](https://b13.com/?utm_source=readme&utm_medium=referral&utm_campaign=hydra), Stuttgart, Germany.

[Find more TYPO3 extensions we have developed](https://b13.com/typo3-extensions?utm_source=readme&utm_medium=referral&utm_campaign=hydra)
that help us deliver value in client projects. As part of our work, we focus on
testing and best practices to ensure long-term performance, reliability, and
results in all our code.
