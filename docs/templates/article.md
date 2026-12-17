---
# Lines starting with # are notes for you: leave them or delete them.
# That is true only up here, between the two --- lines. In the article
# text further down, a line starting with # is a heading and is published.
#
# Save this file in src/content/blog/ with a short name in lowercase, words
# joined by hyphens, ending in .md: what-a-bank-should-ask.md
# That name becomes the address: theaha.co/blog/what-a-bank-should-ask
#
# Keep the double quotes around texts. Inside them, apostrophes and colons
# are fine. Do not type a double quote inside: use ' or curly quotes instead.

title: "Tokenized deposits on Stellar: what a bank decides first"
# 60 characters or fewer. Shown on the page, in lists and in Google.

description: "The three decisions a bank makes before tokenizing deposits on Stellar: who holds the keys, which controls sit in the asset, how cash settles."
# What Google shows under the title: 120 to 160 characters.

lede: "Before a bank tokenizes deposits, three decisions shape everything else: custody, the controls built into the asset, and settlement."
# The paragraph under the title. One or two sentences.

category: Institutions
# Small label above the title: Institutions, Protocols or Ecosystems.

audience: Financial institutions
# Work page filter: Financial institutions, Protocols and products, or Ecosystems and open source.

network: Stellar
# Shown in the Work page eyebrow: Stellar, XRPL, Canton, Cardano or Multi-network.

date: November 20, 2026
# Written exactly like this: month in English, day, comma, year.
# A date in the future schedules the article: it goes live early that
# morning (05:30 UTC, 6:30 in Paris). Until then only the preview shows it.

readMinutes: 4
# Reading time, in minutes.

authors:
  - id: enzo-soyer
    bio: "CEO of The Aha Company. Stellar Community Fund reviewer and co-author of SEP-61."
# Add another "- id: ..." entry for each coauthor, in credit order.
# Each id is a file name in src/content/team/ or src/content/authors/,
# without .md: enzo-soyer, the-aha-company... Name, role and image come
# from that file. Every current team author lists the article on their profile.
# bio is optional: one line shown at the end, defaulting to the author's role.

cover: ""
# Leave this empty. Upload the cover to public/images/covers/ with the same
# name as this file (what-a-bank-should-ask.jpg, or .png): the page uses it
# by itself, and so do LinkedIn and X. 2520 x 1080 px, under 300 KB.
coverCaption: ""

relatedWork: ""
relatedWorkLabel: ""
# Optional: a case study linked at the end of the article. relatedWork is its
# file name in src/content/case-studies/ (societe-generale-forge), and
# relatedWorkLabel the text of the link.

metaTitle: ""
# Optional: a shorter title for Google when the title is over 60 characters.

draft: false
# true keeps the article off the site. The file itself stays public on GitHub.
---
Delete this example text and paste the article here. Do not repeat the
title: the page shows it.

## A section heading

A line starting with ## (two #) is a section heading: it is listed in
"In this article" at the top of the page. Bold is written **like this**. A
link to this site is written [like this](/networks/stellar), a link to
another site [like this](https://example.com).

- A list item starts with a hyphen and a space.

To add an image: upload it to public/images/blog/, named after the article
(what-a-bank-should-ask-1.webp), then write this on its own line:
![What the image shows](/images/blog/what-a-bank-should-ask-1.webp)
