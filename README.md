# WhatsApp Chat Parser

View and search an exported WhatsApp chat in a clean, fast interface. Everything runs in your browser: the ZIP you drop in is never uploaded anywhere.

**Live:** https://whatsapp-parse.vercel.app

## Features

- Open the ZIP that WhatsApp's "Export chat" produces, with or without media
- Text messages, images, videos, documents, voice notes, system messages and deleted messages, each with its own rendering
- Voice notes play in a built-in audio player, with auto-play of the next one
- Search with highlighted results and next/previous navigation, plus find and replace
- Filter by message type and hide "media omitted" lines
- Virtualised list so very long chats stay smooth, with sticky date headers
- Export the visible messages to TXT, JSON, HTML or PDF (print), or bundle them with their media into a ZIP
- Light and dark themes, responsive layout
- No server, no accounts, no analytics: processing is 100% client-side

## How to use

1. In WhatsApp open a chat, then menu > More > Export chat. Choose "Include media" for the full experience.
2. Open the app and drop the ZIP onto the page.
3. Search, filter, play voice notes and export what you need.

## Tech stack

React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix), JSZip, TanStack Virtual, next-themes, Vitest.

## Quick start

```bash
git clone https://github.com/fabwaseem/whatsapp-parse.git
cd whatsapp-parse
npm install
npm run dev        # http://localhost:5173
```

Other scripts: `npm run build`, `npm run preview`, `npm run lint`, `npm test`.

## Deploy

It is a static Vite build (`npm run build`, output in `dist/`), so any static host works. The live site runs on Vercel. No environment variables are needed.

## License

[MIT](LICENSE)

Built by [Waseem Anjum](https://fabwaseem.com).
