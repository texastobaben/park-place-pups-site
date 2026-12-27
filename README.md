# Park Place Pups website

A refreshed website for Park Place Pups, in-home dog boarding and day visits in Corinth, TX. It's plain HTML and CSS, with nothing to install and no build step.

## What's inside

| File | What it is |
|---|---|
| `index.html` | Home page: hero, why us, pricing, how it works, about Breanna & Ryan, Google reviews, photo gallery, and a booking request form |
| `faq.html` | FAQ and requirements: booking, vaccines, the stay, food and sleep, pricing, and what to bring |
| `styles.css` | All styling (colors live at the top as CSS variables) |
| `images/` | The photos, copied from the current site |

## Preview on your computer

Download the ZIP (green **Code** button > **Download ZIP**), unzip it, and double-click `index.html`.

## Before going live: fill these in

Search `faq.html` for **OWNER TO CONFIRM**. Each one marks an answer that needs your real policy:

- Meet-and-greet before the first stay
- How far ahead to book
- Cancellation or deposit policy
- Sick or injured dog plan
- Breed, age, spay/neuter, or temperament limits
- Grooming services and prices (or delete that question)
- Payment methods

After you fill one in, delete its `<span class="confirm">OWNER TO CONFIRM</span>` tag.

## Booking form

The **Send Booking Request** button opens the visitor's email app with a pre-filled message to ParkPlaceBoarding@gmail.com. To get requests without email, swap in a free form service such as Formspree or Netlify Forms.

## Put it online for free (replacing Squarespace)

1. Copy this repo to your own GitHub account: click **Use this template** if it's offered, or download the ZIP and upload the files to a new repo.
2. Host it with **GitHub Pages** (repo **Settings > Pages >** deploy from the `main` branch) or with **Cloudflare Pages** (connect the repo, no build command).
3. Point `parkplacepups.com` at the new host. The host's docs give the exact DNS records. Then cancel Squarespace.

The photos are already in `images/`, so the site keeps working after Squarespace is gone.
