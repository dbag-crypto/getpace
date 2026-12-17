# Pace landing page

The page people open on their iPhone to learn what Pace is and join the beta.
One file, `index.html`, with no build step. GitHub Pages serves it.

## Changing it

The links and settings sit at the top of the script in `index.html`:

- `TESTFLIGHT_APP`: Apple's TestFlight app in the App Store.
- `PACE_BETA`: Pace's public TestFlight link. While it's empty, step 2 says the beta opens soon. At launch, put the App Store link here.
- `CONTACT_EMAIL`: shown in the footer once it's filled in.
- `SUPABASE_URL` and `SUPABASE_ANON_KEY`: the waitlist. The form stays hidden until both are set. Only Supabase's public (anon) key ever goes here, never a secret key.

## Fonts

General Sans by the Indian Type Foundry, self-hosted under its license (`fonts/GeneralSans-LICENSE.txt`).
