# Mailchimp email template

`newsletter.html` is a responsive, table-based HTML email built for Mailchimp's
**Code your own** template editor. It renders correctly in Gmail, Apple Mail,
Outlook (desktop and web), and on mobile.

## Upload to Mailchimp

1. Mailchimp → **Content** → **Email templates** → **Create template** → **Code your own** → **Import HTML**.
2. Upload `newsletter.html` (or paste the code) and save.
3. When creating a campaign, pick this template under **Saved templates**.
4. Set the **Subject line** and **Preview text** in the campaign. The template picks them up through `*|MC:SUBJECT|*` and `*|MC_PREVIEW_TEXT|*`.

## Before sending

- **Logo and images:** the `placehold.co` images are placeholders. Upload real images
  in Mailchimp's Content Studio and replace each `src`. Hero image: 1200×560 px.
  Feature images: 500×320 px. Always give images `alt` text.
- **Links:** every button and link points to `https://www.mynica.com`. Change them to
  the pages you want.
- **Social links:** update the LinkedIn/Facebook URLs in the footer, or delete the ones you don't use.
- **Mailing address:** the footer pulls it from your audience settings (`*|HTML:LIST_ADDRESS_HTML|*`).
  The law requires it, so leave it in.

## Editing in Mailchimp

| Region | What you can do in the editor |
| --- | --- |
| `header_logo`, `hero_image`, `hero_copy`, `section_heading`, `feature_left`, `feature_right`, `callout`, `signoff`, `footer_social` | Edit text and images (`mc:edit`) |
| Two-column feature row | Duplicate it with the repeat control (`mc:repeatable`) |
| Hero image, "Have a question?" callout | Hide it for a single campaign (`mc:hideable`) |

To change the primary **Learn More** button, edit the code. It uses Outlook VML so it
renders as a real button in Outlook, and the visual editor can break that markup. Its
link and label appear twice: once inside `<v:roundrect>` and once in the `<a>` tag. Change both.

## Brand colors

Find and replace these hex values to match the brand:

| Color | Use |
| --- | --- |
| `#0B2545` | Headings, dark callout background |
| `#1E6FD9` | Buttons, links, eyebrow text |
| `#344054` / `#475467` | Body text |
| `#F2F4F7` | Page background |

## Merge tags used

`*|FNAME|*` (the greeting falls back to "there" when the first name is empty), `*|ARCHIVE|*`,
`*|UPDATE_PROFILE|*`, `*|UNSUB|*`, `*|CURRENT_YEAR|*`, `*|LIST:COMPANY|*`,
`*|LIST:DESCRIPTION|*`, `*|HTML:LIST_ADDRESS_HTML|*`, `*|HTML:REWARDS|*`.

## Fall member check-in (`fall-member-checkin/`)

A letter from Tommy, NICA's founder and president, thanking members and asking for their
ideas. It uses the NICA gold-on-navy logo, Tommy's signature, and the navy and gold brand
colors, with a few fall touches (leaf emoji and rust accents).

**Upload:** Mailchimp → Email templates → Create template → Code your own → **Import zip**,
then choose `nica-fall-member-checkin.zip`. The zip holds the HTML plus `nica-logo.jpg` and
`tommy-signature.png`. Mailchimp hosts the images and fixes the links automatically.
To paste code instead (easier on a phone), use `fall-member-checkin/fall-member-checkin-paste.html`.
It loads the logo and signature from this public GitHub repo, so keep the repo public and don't
delete this branch or those two image files.

Before sending, set the campaign's **Reply-to** address to the inbox where you want member ideas to arrive.

Colors: navy `#0C1F3D`, gold `#C69A3D` / `#E3C274`, light blue `#EEF3FA`, fall rust `#B5552B`,
page background `#F4EEE4`.

## Year-end contractor letter (`year-end-contractors/`)

A year-end thank-you from Tommy to independent contractors, with a short checklist (contact
information, tax season, insurance) and a call button.

**Use it:** Mailchimp → Email templates → Create template → Code your own → **Paste in code**,
then paste `year-end-contractors/year-end-contractors.html`. The logo and signature load from this public
GitHub repo, like the fall paste version.

- **Subject:** Thank you for a great year
- **Preview text:** A note of thanks from NICA, plus a few year-end reminders.
- Set the campaign's **Reply-to** address to a monitored inbox; the letter invites replies.

## Christmas contractor letter (`christmas-contractors/`)

A short Merry Christmas note from Tommy to independent contractors. Paste
`christmas-contractors/christmas-contractors.html` into Mailchimp the same way as the year-end letter.

- **Subject:** Merry Christmas from NICA 🎄
- **Preview text:** Warm wishes to you and your family, and thank you for all you do.

**If the full code doesn't work:** paste `christmas-contractors/christmas-simple.html` into a **Code** content
block in the regular email builder, or upload `christmas-contractors/NICA-Merry-Christmas.png` to an **Image** block.
Neither has an unsubscribe footer, so keep Mailchimp's own footer in the email.
