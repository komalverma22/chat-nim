# Texting Nim

A clean phone you can really text on. The bubbles, keys, phone and weather react to what each message means.

    npm install
    npm run dev      # open the address it prints
    npm run build    # static site in dist/
    npm test         # checks the message understanding

Needs Node 20.19 or newer.

## Where things are
- `src/phone/PhoneApp.tsx` the phone and the page around it
- `src/phone/Keyboard.tsx` the on-screen keyboard
- `src/phone/useNim.ts` the conversation: sending, replies, collection
- `src/phone/phone.css` the look (`src/index.css` holds the shared bubble and collection styles)
- `src/understanding/` text to mood: `lexicon.ts` (words), `local.ts` (instant reading), `ai.ts` (Claude), `replies.ts`
- `src/engine/` mood to motion: `moods.ts` is the one table with colours, poses, type, particles and sound
- `src/components/` Nim, the bubbles, their little scenes, the collection

## Claude's replies
On claude.ai the page asks Claude as the person viewing it. Anywhere else it uses the built-in reading and replies
until you deploy `api/feel.ts` (Vercel edge function format), set `ANTHROPIC_API_KEY` on the server, and build with
`VITE_FEEL_API=/api/feel`. Never put the key in a `VITE_` variable: those are visible in the browser.
Add a rate limit before making that route public.
