# Portfolio_Keny

## Deployment

The site is hosted on Firebase Hosting from the `public/` directory. Pushes to
`main` deploy the live site through
`.github/workflows/firebase-hosting.yml`.

Before the first automatic deployment, add the Firebase service account JSON as
a repository Actions secret named `FIREBASE_SERVICE_ACCOUNT` in
**Settings → Secrets and variables → Actions**. Keep the credential out of the
repository.