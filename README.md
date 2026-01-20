# HTML Injection Lab

This is a deliberately vulnerable lab created for learning purposes.

## Vulnerability
- HTML Injection

## Description
User input is directly rendered into the page using innerHTML without sanitization.

## How to Exploit
Try entering:
```html
<h1>Injected</h1>
```

## Fix
- Sanitize user input
