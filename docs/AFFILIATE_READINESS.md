# Affiliate program readiness

**2026-12-03: the owner joined Amazon Associates (US); tracking ID `hodgespodgesh-20`.** The required sentence is at the foot of every page of the site and the planner, and the disclosure, privacy and terms pages say the site takes part. The 180-day window for three qualifying sales started that day. No other program has been applied for.

Status on 2026-11-18, updated 2026-12-03 (the site is live and renamed). Before Amazon, nothing had been applied for, no account has been created, and nothing on the site is an affiliate link. This page records what each program asks for, where the site stands, and what is left, so the applications can be made in one sitting when the site is public.

How the program facts were gathered: each program's own page was opened once on 2026-11-18. Where a page refused automated reading it was not retried or worked around; those are marked **not read** and need you to open them in your own browser. A fact taken from a search result instead of the page itself is marked **(search result)** and should be confirmed on the page before you rely on it.

## The one thing every program needs first

A **public website at the address you put on the form**. Today the site and the app run only on this computer (`http://127.0.0.1:8600`), so no application can be approved yet.

- Amazon's program policies say the site must have original content and be publicly available at the address provided.
- AvantLink reviews applications by hand, wants a working website with original content, and has you prove you own it by uploading a file or adding a script to it (search result).

Putting the site online is a separate decision that is yours to make (hosting, domain, cost). Nothing here has been deployed.

## Where the site stands (updated 2026-12-03)

| What reviewers look for | Status | Whose move |
| --- | --- | --- |
| Public address | Live at https://hodgespodgeshobbies.com since 2026-12-03 (Vercel), the planner at /rc-crawlers/ (Render) | Done |
| Name | The site is called HodgesPodgesHobbies (renamed from TheHodgesPodges on 2026-12-03), matching the domain | Done |
| Original content | The planner (two trucks, 72 parts, each named in the manufacturer's documents for its truck), its parts guide and budget planner, and two written guides on the site | More written guides would help: the third-party guides read on 2026-12-03 suggest reviewers look for regular original articles (unconfirmed on Amazon's own pages) |
| About and contact | about.html filled in; contact@hodgespodgeshobbies.com forwards to the owner | Done |
| Privacy policy and terms | Filled in and published; the privacy policy names the hosts and, since 2026-12-03, says what Amazon and other programs may do with cookies if we join | Lawyer review still recommended |
| Affiliate disclosure | affiliate-disclosure.html, linked from every page's footer, truthfully says the site is in no program today | Update it the day a program approves (Amazon's sentence only then) |
| Disclosure next to each link | Built and switched off in the planner (AFFILIATE_LINKS_ENABLED=false on Render) | Switch on after approval |
| Product photos | Manufacturer photos are hidden online (not cleared for publishing) | Get permission, or use images a program licenses |
| No brand name in the domain | hodgespodgeshobbies.com names no manufacturer or shop | Done |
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

Checked again on 2026-12-03 (search results only, several sources agreeing; confirm on Associates Central):

- **Three qualifying sales within 180 days**, counted from when the application is submitted; Amazon reviews the site only once those sales exist, and closes the application if they do not. Your own purchases do not count.
- **Joining does not give product data.** Amazon's product data comes through its Creators API, which replaced the Product Advertising API in 2026; its documentation requires **10 qualifying sales in the past 30 days**, per country store, and access stops after 30 days without sales. Until then, links can only be built by hand from Amazon's own tools (SiteStripe), one product at a time.
- What Amazon does supply never proves a fit. The planner's rule stays: a fit needs the manufacturer's documentation for that exact vehicle; an Amazon listing can only become a product page and a price for a part the catalog already has.

### The Amazon application, step by step (yours)

1. Sign in at https://affiliate-program.amazon.com/ with the Amazon account you want paid to; the payment and tax details are yours to enter.
2. Website: https://hodgespodgeshobbies.com (the planner is part of it). No mobile app.
3. Topics: hobbies and toys, RC vehicles and parts; how visitors arrive: say it plainly (a new site, search and hobby forums).
4. Note the store ID (tracking ID) Amazon gives you; the planner's shop card needs it, exactly as Amazon shows it.
5. Then tell Claude: the disclosure page, the privacy wording, the planner's shop card and the switch are done together, and Amazon's sentence ("As an Amazon Associate I earn from qualifying purchases.") is added only then.

## Suggested order

1. **Horizon Hobby**, then **Tower Hobbies**. The truck the app covers is an Axial, a Horizon brand, and its in-box electronics are Spektrum and Dynamite. This is the closest match between what the site shows and what a shop sells.
2. **AMain Hobbies**: also sells these parts, and its daily data feed is the kind of source the app's price feature was built for.
3. **Redcat Racing**, **RCAWD**, **RC4WD**, **HobbyTown**: after you have read their pages, and for Redcat once the app shows a Redcat truck again (the Ascent-18 is in the database with 90 confirmed parts, hidden for now).
4. **Amazon Associates**: last, for the reason above.

## What is left, by owner

**Yours**

- Done 2026-12-03: hosting, domain, the site online, the legal pages filled in.
- Have a lawyer review the policy pages.
- Open the four pages that could not be read (HobbyTown, RC4WD, Redcat, RCAWD) and note their terms here.
- Create the AvantLink publisher account and make each application. Accounts, passwords and tax details are yours to enter.
- Decide how product photos get cleared: ask Horizon Hobby, or use the images its affiliate program licenses once you are approved.

**Build work that can be done now**

- Done 2026-11-20: shop links in the app can be affiliate links, each labelled, and are **off**. See "When a program approves the site" below.
- Done 2026-11-20: two written guides on the site (how to read a fit result; what kind of crawling changes which parts). More can follow.
- Done 2026-11-20: forms in the planner for adding a shop and a part's product page. No shop and no product page has been recorded; which shops to list is yours to enter.

**Before the site goes public (technical)**: done 2026-12-03 (HTTPS, COOKIE_SECURE, photos hidden, the visitor's address passed through, accounts by invitation; see the planner's PROGRESS log, M8b).


### Amazon in the planner: what is left (the owner's)

1. Sign in to the live planner (https://hodgespodgeshobbies.com/rc-crawlers/) and open **Admin -> Prices**.
2. **Add a shop**: name `Amazon`, website `https://www.amazon.com`.
3. On its card, **record the program**: name `Amazon Associates`, links formed by **parameter**, value `tag=hodgespodgesh-20`, approved on `2026-12-03`.
4. **Add a product page** for each catalog part Amazon sells as exactly that part (same manufacturer part number and pack): the address of Amazon's page for it. Never a lookalike or a "compatible with" listing; the planner records no price from Amazon.
5. Switch links on: on Render, service `surface-rc-build-lab` -> Environment, set `AFFILIATE_LINKS_ENABLED=true` and let it redeploy. Then look at a part page: the Amazon link should read "Affiliate link" and the notice should stand above it.

The hosted planner and the copy on this computer are separate databases since 2026-12-03: record shops and product pages on the live planner.

## When a program approves the site

Nothing below should be done before a program has actually approved the site. Until then every shop link is a plain link.

1. **Record the shop and its product pages.** In the planner, Admin -> Prices has a form for each (built 2026-11-20): **Add a shop** takes the shop's name and https website, and **Add a product page** takes the shop, the part, the address of the shop's own page for exactly that part, and how many are in one pack. A product page must be on the shop's own website. The forms record no price: the page shows as a plain link that reads "Price unavailable". A shop added by mistake can be hidden, and a product page disabled; nothing is deleted. Since 2026-11-21 Claude can also enter a shop you have named, and its product pages, by command under its own account: for each page it must hand the planner a saved copy of the shop's page that is about that exact part, and the Prices screen marks those entries "Recorded by Claude (AI)".
2. **Record the approval.** On the shop's card under "Shops and affiliate programs", enter the program's name, how it forms its links (a parameter added to the shop's own address, or an address of the program that carries the shop's address), the value exactly as the program supplied it, and the day it approved the site. The day cannot be in the future.
3. **Name the program on the disclosure page.** Edit `affiliate-disclosure.html`: the "Programs we take part in" section lists the program, the date, and any sentence the program requires (Amazon requires its own sentence, and only once you are a member).
4. **Switch affiliate links on.** Set `AFFILIATE_LINKS_ENABLED=true` on the planner's Render service (Environment) and let it redeploy; for the copy on this computer, in its `.env` and restart its API. From then on that shop's links carry the program's code and the words "Affiliate link"; shops without a recorded program stay plain.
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
