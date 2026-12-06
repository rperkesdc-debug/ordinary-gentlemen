# The League Of Ordinary Gentlemen

Sim golf league app: 2-person teams, 8-week seasons, 9-hole rounds.

- Live site: https://ordinary-gentlemen.netlify.app (Netlify publishes this repository)
- Database: Firebase project `sim-golf-league-32ad7` (Firestore + Authentication)
- `index.html` is the whole app. `firestore.rules` is a copy of the database security rules; changes to it must also be published in the Firebase console.

## Publishing changes
Netlify watches the `main` branch: every commit pushed to `main` is published to the live site automatically within a minute or two.
