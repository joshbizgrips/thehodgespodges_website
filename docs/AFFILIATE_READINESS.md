# Affiliate program readiness

Status on 2026-11-18. Nothing has been applied for, no account has been created, and nothing on the site is an affiliate link. This page records what each program asks for, where the site stands, and what is left, so the applications can be made in one sitting when the site is public.

How the program facts were gathered: each program's own page was opened once on 2026-11-18. Where a page refused automated reading it was not retried or worked around; those are marked **not read** and need you to open them in your own browser. A fact taken from a search result instead of the page itself is marked **(search result)** and should be confirmed on the page before you rely on it.

## The one thing every program needs first

A **public website at the address you put on the form**. Today the site and the app run only on this computer (`http://127.0.0.1:8600`), so no application can be approved yet.

- Amazon's program policies say the site must have original content and be publicly available at the address provided.
- AvantLink reviews applications by hand, wants a working website with original content, and has you prove you own it by uploading a file or adding a script to it (search result).

Putting the site online is a separate decision that is yours to make (hosting, domain, cost). Nothing here has been deployed.

## Where the site stands

| What reviewers look for | Status | Whose move |
| --- | --- | --- |
| Public address | Not yet: local only | You: choose hosting and a domain |
| Original content | The planner itself: two trucks (Axial SCX10 III Base Camp, 56 parts; ARRMA Granite 4X4 3S BLX, 16 parts), each part named in the manufacturer's documents for its truck; a parts guide and a budget planner in the app, general for every kind of surface RC with extra crawler questions; two written guides on the site | More written guides would help, especially for Amazon |
| About and contact | `about.html` drafted; owner name, state and contact email are fill-ins | You: fill in |
| Privacy policy and terms | Drafts with fill-ins and a lawyer-review note; both already describe affiliate links | You: fill in, lawyer review |
| Affiliate disclosure | `affiliate-disclosure.html` drafted. It says, truthfully, that the site is in no program today | Update it the day the first program approves |
| Disclosure next to each link | Built on 2026-11-20 and switched off: an affiliate link carries the words "Affiliate link" beside it, says which program it goes through, is marked sponsored, and a notice stands above the first one | Switch on after the first approval (see below) |
| Product photos | 55 of the truck's 56 parts have the manufacturer's photo, kept for private use and **not cleared for publishing**. A public copy of the app hides them | You: get permission, or use the images a program licenses to its affiliates |
| No brand name in the domain | "thehodgespodges" contains no manufacturer or shop name | Done |
| Audience | General hobbyists; nothing directed at children under 13 | Done |

## The programs

| Program | Runs on | What its page says | Read? |
| --- | --- | --- | --- |
| Horizon Hobby | AvantLink | Up to 6% on everything on HorizonHobby.com, cookie up to 45 days. Aimed at RC creators and people who run an RC blog or forum. Brands named include Axial and Spektrum | Read |
| Tower Hobbies | AvantLink | Same wording as Horizon: up to 6%, cookie up to 45 days | Read |
| AMain Hobbies | AvantLink (its Apply link goes to an AvantLink signup) | Up to 7% (5% base plus two 1% bonuses), cookie up to 15 days, a full product data feed updated daily | Read |
| HobbyTown | Not confirmed | Its page refused automated reading | **Not read** |
| RC4WD | Not confirmed | Its page refused automated reading | **Not read** |
| Redcat Racing | GoAffPro | The portal page shows its content only in a browser; nothing could be read | **Not read** |
| RCAWD | GoAffPro | Same: nothing could be read | **Not read** |
| Pro-Line Racing | Probably Horizon's program | Horizon's page does not name Pro-Line in its affiliate text; Pro-Line's site carries Horizon's affiliate link in its footer (search result) | Unconfirmed |
| Holmes Hobbies | None found | No affiliate or partner page in the site's menus | Read (menus only) |
| Amazon Associates (US) | Amazon | See below | Read |

Not stated on any page that was read: payout thresholds, how long a review takes, and whether AvantLink charges anything or what tax details it asks for.

### AvantLink (Horizon, Tower, AMain)

One AvantLink publisher account comes first; then each shop is applied to separately, and a shop's refusal is final (search result). A shop's brand name in your domain needs that shop's permission (search result).

### Amazon Associates

- The agreement requires this sentence, clearly and prominently, once you are a member: "As an Amazon Associate I earn from qualifying purchases." It must not appear before then.
- Prices may be shown only through Amazon's own links or its API. A price refreshed less often than hourly needs an "as of" date and time beside it. Price tracking and alerts are not allowed without Amazon's agreement.
- Images from its API may not be stored; only a link to one, for up to 24 hours.
- Links must go straight to Amazon with your ID: no redirects, no link shorteners, nothing offline.
- Pages that are mostly product lists need original content of their own.
- Three qualifying sales within 180 days of applying, or the account is closed (search result; the sources disagree on the details, so read the current rule before applying).

Because that clock starts when you apply, Amazon should be the **last** application, made once the site has visitors.

## Suggested order

1. **Horizon Hobby**, then **Tower Hobbies**. The truck the app covers is an Axial, a Horizon brand, and its in-box electronics are Spektrum and Dynamite. This is the closest match between what the site shows and what a shop sells.
2. **AMain Hobbies**: also sells these parts, and its daily data feed is the kind of source the app's price feature was built for.
3. **Redcat Racing**, **RCAWD**, **RC4WD**, **HobbyTown**: after you have read their pages, and for Redcat once the app shows a Redcat truck again (the Ascent-18 is in the database with 90 confirmed parts, hidden for now).
4. **Amazon Associates**: last, for the reason above.

## What is left, by owner

**Yours**

- Decide on hosting and a domain, and approve putting the site online.
- Fill in the highlighted items on `about.html`, `privacy.html`, `terms.html` and `affiliate-disclosure.html`: name, state, contact email, hosting provider, retention periods, dates.
- Have a lawyer review the policy pages.
- Open the four pages that could not be read (HobbyTown, RC4WD, Redcat, RCAWD) and note their terms here.
- Create the AvantLink publisher account and make each application. Accounts, passwords and tax details are yours to enter.
- Decide how product photos get cleared: ask Horizon Hobby, or use the images its affiliate program licenses once you are approved.

**Build work that can be done now**

- Done 2026-11-20: shop links in the app can be affiliate links, each labelled, and are **off**. See "When a program approves the site" below.
- Done 2026-11-20: two written guides on the site (how to read a fit result; what kind of crawling changes which parts). More can follow.
- Done 2026-11-20: forms in the planner for adding a shop and a part's product page. No shop and no product page has been recorded; which shops to list is yours to enter.

**Before the site goes public (technical)**

- Serve it over HTTPS and set `COOKIE_SECURE=true` for the app.
- Set `SHOW_UNCLEARED_PART_PHOTOS=false` until photos are cleared.
- Sign-in attempt limits count by visitor address. Behind this site's web server every visitor currently looks like one address to the app; pass the visitor's address through before going public.
- Accounts are by invitation code. Browsing the catalog needs no account, which is what a reviewer will see.

## When a program approves the site

Nothing below should be done before a program has actually approved the site. Until then every shop link is a plain link.

1. **Record the shop and its product pages.** In the planner, Admin -> Prices has a form for each (built 2026-11-20): **Add a shop** takes the shop's name and https website, and **Add a product page** takes the shop, the part, the address of the shop's own page for exactly that part, and how many are in one pack. A product page must be on the shop's own website. The forms record no price: the page shows as a plain link that reads "Price unavailable". A shop added by mistake can be hidden, and a product page disabled; nothing is deleted. Since 2026-11-21 Claude can also enter a shop you have named, and its product pages, by command under its own account: for each page it must hand the planner a saved copy of the shop's page that is about that exact part, and the Prices screen marks those entries "Recorded by Claude (AI)".
2. **Record the approval.** On the shop's card under "Shops and affiliate programs", enter the program's name, how it forms its links (a parameter added to the shop's own address, or an address of the program that carries the shop's address), the value exactly as the program supplied it, and the day it approved the site. The day cannot be in the future.
3. **Name the program on the disclosure page.** Edit `affiliate-disclosure.html`: the "Programs we take part in" section lists the program, the date, and any sentence the program requires (Amazon requires its own sentence, and only once you are a member).
4. **Switch affiliate links on.** Set `AFFILIATE_LINKS_ENABLED=true` in the planner's `.env` and restart its API. From then on that shop's links carry the program's code and the words "Affiliate link"; shops without a recorded program stay plain.
5. **Look at a part page and a build's estimate** to see the label and the notice before telling anyone.

To stop: set `AFFILIATE_LINKS_ENABLED=false`, or remove the program from the shop's card. Either makes the links plain again at once.

What the planner guarantees either way: who pays never changes the order of shops, a price, a total or a fit result; FICTIONAL DEMO shops and parts never carry an affiliate link; a downloaded build file keeps the plain address.

## Sources

- Horizon Hobby: https://www.horizonhobby.com/affiliate/
- Tower Hobbies: https://www.towerhobbies.com/affiliate-program/
- AMain Hobbies: https://www.amainhobbies.com/become-an-affiliate/i755
- Amazon Associates: https://affiliate-program.amazon.com/ , https://affiliate-program.amazon.com/help/operating/policies , https://affiliate-program.amazon.com/help/operating/agreement
- FTC, Disclosures 101: https://www.ftc.gov/business-guidance/resources/disclosures-101-social-media-influencers
- Not read: https://www.hobbytown.com/become-a-hobbytown-affiliate/i848 , https://store.rc4wd.com/Become-an-Affiliate_ep_38-1.html , https://redcatracing.goaffpro.com/ , https://rcawd.goaffpro.com/program-details/commissions
