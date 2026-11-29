# wedding-invitation

The invitation site and admin page for Sandeep & Akhila's wedding, served at https://akhila-sandeep.com.

## How it deploys

Everything in `site/` is the website, exactly as uploaded to AWS Amplify.
Pushing a change to `main` runs `.github/workflows/deploy.yml`, which zips `site/` and deploys it
to the Amplify app `akhila-sandeep` (`dgg134dk6gvr8`). Progress shows under the repository's **Actions** tab,
and the site updates a minute or two after the run turns green.

GitHub signs in to AWS through the role `wedding-invitation-deploy`, which only this repository can use and
which can only deploy to this one Amplify app. No AWS keys are stored in GitHub.

You can also re-run a deployment by hand: **Actions → Deploy to Amplify → Run workflow**.

## What's where

- `site/index.html`: the invitation (gate cover, card, timeline, RSVP, photos and live streams)
- `site/admin.html`: the admin page at `/admin`
- `site/guests.html`: redirects to the admin Guests tab
- `site/Sandeep-Akhila-Guest-List.xlsx`: the blank guest-list template offered on the admin page

The backend (RSVPs, guest list, photos) is a separate AWS Lambda function and isn't deployed from this repository.
