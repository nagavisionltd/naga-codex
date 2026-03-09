# Soul Shard of Eldoria

A small HTML5 Zelda-inspired demo game built with vanilla JavaScript + Canvas.

## Open the game (quickest)
If you are in this coding environment, run:

```bash
python3 -m http.server 8000
```

Then open the forwarded preview for port `8000`.

If your preview asks for a direct path, use one of these:
- `http://localhost:8000/index.html`
- `http://127.0.0.1:8000/index.html`
- `http://localhost:8000/public/index.html`

## Controls
- Move: `WASD` or Arrow Keys
- Interact / advance dialog: `Space` or `Enter`

## Quest flow
1. Start intro dialog
2. Visit the Goddess Shrine
3. Talk to the Elder in town
4. Enter dungeon and open chest
5. Return the Goddess Soul Shard to the Shrine

## Troubleshooting: "Not Found" or white screen
Use a direct file URL instead of root:
- `/index.html`
- `/public/index.html`

Compatibility files included for static hosts:
- `index.htm`, `404.html`
- `public/index.htm`, `public/404.html`
