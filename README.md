# ✉️ Invitation card with wax seal and RSVP

> **Digital Invitation Card with Wax Seal & RSVP – Free HTML Template**. An elegant online invitation: tap the wax seal to open the envelope and see your invitation, details, a short letter and RSVP buttons. Free HTML template for a date, birthday, proposal or party.

A burgundy envelope with a wax seal. Tap the seal and it opens into a cream card with your invitation, the details (when, where, dress code), a short letter, and two reply buttons, with falling petals.

**Live demo:** https://ziadelhabashy.github.io/invitation-card-template/

![Preview](preview.png)

## Use it in 3 steps

1. **Get your own copy.** Click the green **Use this template** button at the top of this page, then **Create a new repository**. (Or click **Code → Download ZIP**.)
2. **Make it yours.** In your copy, open `index.html`, click the ✏️ pencil, change the text in the block described below, and click **Commit changes**.
3. **Put it online.** Go to **Settings → Pages**, set *Branch* to `main` and folder `/ (root)`, and click **Save**. After a minute your page is at
   `https://YOUR-USERNAME.github.io/REPO-NAME/` and you can send that link.

## What to change

Open `index.html` and find the **EDIT THIS** block:

```js
const CONFIG = {
  RECIPIENT: 'Her Name',
  SENDER: 'Your Name',
  INITIAL: '',                  // letter on the seal (empty = first letter of the name)
  LEAD: '[Small line above the name]',
  INVITE: '[Your invitation sentence]',
  DETAILS: [ ['When', '[When]'], ['Where', '[Where]'], ... ],
  LETTER: [ '{{RECIPIENT}},', '[First paragraph]', ... ],
  BUTTON_1: '[Button 1]', BUTTON_1_REPLY: '[Reply after button 1]',
  BUTTON_2: '[Button 2]', BUTTON_2_REPLY: '[Reply after button 2]',
  NTFY_TOPIC: ''                // optional: get a phone notification with their answer (ntfy.sh)
};
```

`{{RECIPIENT}}` inside any text is replaced with the name.

## Good to know

- It's one file (`index.html`). No install, no build step. Open it in any browser to try it.
- Works on phones and computers, and respects "reduce motion" settings.
- Fonts load from Google Fonts, so it needs internet.
- You can also host it on Vercel or Netlify by dragging the folder in.

## License

MIT. Free to use, change and share, for anyone.

## More free love & gift templates

- [Digital Flower Bouquet with Love Card](https://github.com/ziadelhabashy/flower-bouquet-template) · [live demo](https://ziadelhabashy.github.io/flower-bouquet-template/)
- [Digital Love Letter with Envelope & Photos](https://github.com/ziadelhabashy/love-letter-template) · [live demo](https://ziadelhabashy.github.io/love-letter-template/)
- [I Love You Flower Game](https://github.com/ziadelhabashy/flower-game-template) · [live demo](https://ziadelhabashy.github.io/flower-game-template/)
- [New Year Countdown with Surprise Message & Fireworks](https://github.com/ziadelhabashy/new-year-countdown-template) · [live demo](https://ziadelhabashy.github.io/new-year-countdown-template/)
- [Growing Heart Love Page](https://github.com/ziadelhabashy/growing-heart-template) · [live demo](https://ziadelhabashy.github.io/growing-heart-template/)
- [I Love You to the Moon and Back](https://github.com/ziadelhabashy/love-distance-template) · [live demo](https://ziadelhabashy.github.io/love-distance-template/)

## Keywords

digital invitation, online invitation card, date invitation, wax seal envelope, rsvp page, romantic invitation, birthday invitation website, html template
