# WordPress Integration

The WordPress plugin exposes an iframe shortcode for embedding the hosted GitHub Pages app.

## Shortcode

```text
[ai_reliance_check]
```

With a custom source and audio URL:

```text
[ai_reliance_check src="https://example.com/check/" audio="https://example.com/audio.mp3"]
```

The `height` option sets the initial iframe height:

```text
[ai_reliance_check height="1600"]
```

## Plugin behavior

The plugin:

- Defaults to the GitHub Pages app URL.
- Passes the optional audio URL as a query parameter.
- Generates a unique iframe ID.
- Accepts resize messages only from the configured iframe origin.
- Updates the iframe height to match the app's content.

The source is [`wordpress/ai-reliance-self-check/ai-reliance-self-check.php`](https://github.com/jstork-CSUGlobal/AI-Reliance-Self-Check/blob/main/wordpress/ai-reliance-self-check/ai-reliance-self-check.php).
