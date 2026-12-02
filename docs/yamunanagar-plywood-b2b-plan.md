# Seedha — plan for a Yamunanagar plywood trading room

Working name: **Seedha** (straight, direct). One line: mill to mill, with the price on the table.

This is a plan only. No product code.

Written 2 December 2026 (IST), from public cluster studies, trade reporting, IndiaMART’s own help page, and the public sites of the directories and of M-EX.

## Executive summary

Yamunanagar–Jagadhri is a plywood cluster of a few hundred mills and a few hundred peeling units. The trade between them still runs on phone calls. A broker often sits inside the rate. Grade is a sentence until the truck arrives. One mill can be sitting on surplus gum or veneer while the mill down the road has a press waiting.

The product is a closed room for that cluster, not a national catalogue. It has two layers.

1. A trading board, where a factory-to-factory lot or a factory-to-buyer lot shows the BIS licence, the grade, and the species beside the sheets.
2. A live order book, where mills post surplus or a shortage of gum, veneer, or raw material and match each other at a visible price, with no broker on those tickets.

IndiaMART and four plywood directories already exist. None of them clears a lot or checks the grade. IndiaMART’s own help page says it does not guarantee quality. M-EX in Nagpur already runs the order-book shape for metal: a view fee, a time-bound bid, and a direct deal.

Version one is a website, not an app. The pilot is closed. It starts with mills the founder already knows, plus the peeling yards and gum suppliers those mills already use. The Yamuna Nagar Plywood Association is the path from that room to the rest of the cluster, after the lots are real.

## How the trade works offline

**Wood.** Farmers in Haryana, western Uttar Pradesh, and Punjab grow poplar and eucalyptus. A contractor usually buys the standing trees. Commission agents and timber merchants sell the wood in the mandi. One field study of this chain put that timber commission at 7–10% of the wood price. That figure is for logs, not for finished plywood. Published rates for a plywood broker’s cut were not found.

The formal path is an open auction over a market-committee weighbridge. The factory, as buyer, pays a 2% market fee. Tribune reporting in July 2023 described loads skipping the auction and the weighbridge. Mills also buy core veneer already peeled, including imported pine and eucalyptus when local poplar is short. Tribune reporting put daily demand above 2 lakh quintals and supply, in the thin years, around 1 to 1.25 lakh quintals, with most of the historical poplar coming from Uttar Pradesh.

**Inside the gate.** Logs are peeled or sawn. Peeling units that are not part of a mill sell core and face to mills that do not peel their own. Sheets are dried. Glue is spread. The pack is hot-pressed, trimmed, and sanded. TERI’s 2016 profile counted about 300 plywood units and 356 peeling units, and estimated on the order of 3 million sq ft of plywood products a day. Later Tribune reporting described about 350 plywood factories and a wider set of peeling, saw, and chipper units. This plan uses **300+ plywood mills and 350+ peeling units** as the working size of the cluster.

**Gum.** The bond is the product. Urea-formaldehyde is the usual resin for interior board. Phenol-formaldehyde and melamine-modified resins are what boiling-water grades depend on. Resin arrives as liquid or powder, with a batch and a shelf life. A bad batch shows up after the press: bubbles, a weak bond, a board that will not survive the boiling-water test. Many small mills buy gum. They do not run a resin plant.

**Quality.** A buyer is not buying “plywood.” He is buying a grade (MR, BWR, BWP, marine, shuttering), a face, a core species, a thickness, and a licence. The Plywood and Wooden Flush Door Shutters (Quality Control) Order, 2024, made the BIS Standard Mark compulsory from 28 February 2025 (later dates for small and micro units). The cheat traders describe is a board sold as 18 mm that measures 15–16 mm, a commercial board sold as BWP, or an ISI mark with no licence number.

**The broker and the buyer.** A mill sells to its dealers, to a local trader, or through a broker who has the outstation relationship. A large site often needs more of one grade than one press can finish in the delivery window, so a broker assembles sheets from several mills. The buyer then has one rate and several unknown lots. The broker holds the phone book and the credit judgment. He is also why neither side can see the commission.

Outbound dealer sales and that outstation broker stay outside the order book. The book is mill to mill, for gum and veneer. The trading board can carry a finished-board lot to a buyer the mill chooses, with the licence and the grade on the lot. The broker, if he is on that outbound deal, is a named line, not a hidden cut.

## User roles

These are different jobs. One login with a buyer/seller switch will not fit them.

- **Factory owner.** Buys core, face, and gum. Sells pressed board. Cares about today’s veneer, today’s resin, and press capacity.
- **Peeling yard.** The upstream factory. Sells core and sometimes face, by species, thickness, and moisture. Also buys logs. This is the factory-to-factory counterparty.
- **Gum supplier.** Sells UF, MUF, or PF resin, liquid or powder, plus hardener. The mill needs solids, viscosity, gel time, and a certificate of analysis.
- **Broker.** Introduces a mill to an outstation buyer, or sometimes a peeling unit to a mill, and is paid by one side or out of the rate. He is not a party on order-book tickets. On an outbound board lot he can be named, with the commission visible to both principals.
- **Bulk buyer.** A distributor placing a truck, a furniture factory on a schedule, or a contractor who needs one grade across a project and more sheets than one mill can press on time.

Carpenters and retail walk-ins are a different business. They stay out, so the room does not become another IndiaMART.

## Two product layers

### Trading board

A lot, not a permanent product page. Factory to factory, or factory to a buyer the mill allows in.

Each lot shows:

- BIS licence number and what the licence covers
- Grade (MR, BWR, BWP, or the relevant Indian Standard)
- Face type and core species
- Nominal thickness and, when measured, the actual thickness
- Square feet, and the day it can be loaded

A photo of the stamp sits on the lot. After delivery the buyer records acceptance or a deduction. That history is the reputation. A stock photo is not.

### Order book

A post is either an offer (I have this) or a bid (I need this). It dies the same day unless the mill refreshes it. That expiry is what makes the book live.

Shared fields: mill (or hidden until the other side accepts, for a distress lot), material, quantity, the smallest slice another mill may take, a firm ex-factory price, locality, pickup or need-by window, whether a GST invoice will be cut, a photo from that day.

Gum adds chemistry (UF, MUF, or PF), liquid or powder, solids, batch, expiry, and a photo of the certificate of analysis.

Veneer adds species, thickness, moisture with a meter photo, square feet, and grade.

A match is narrow. Same material. Compatible spec. The bid is at or above the offer, or the seller hits a resting bid. Partial fills are allowed, because one surplus tanker often covers two short mills. Among matches, the earlier price wins, then the nearer mill.

There is no broker field. An account that is not a mill cannot post on this book.

Who sees the price:

- Only mills in the room.
- A mill sees firm prices if it has a live post of its own, or a completed lot recently. Scrolling is not free.
- No published “today’s gum rate” for the cluster. A ticker will empty the book.
- Settlement in version one is a GST invoice between the two mills. The platform keeps the ticket and the invoice number. It does not take title and it does not guarantee payment.

## Competitors

| Name | What it is | What it does not do |
| --- | --- | --- |
| PlywoodBazar (Nashik) | National interior directory. Listings, requirements, flash sales, paid subscriptions. Founded 2022 or 2023. Tracxn’s public summary lists it as unfunded. The iOS app showed 2 ratings when checked. | No lot record, no BIS check, no broker line, no mill-to-mill book. |
| PlyNews | Directory plus industry news. Its own pages have claimed a large user count and “no commission.” Those counts were not verified. | A phone book. No cleared lots. |
| WoodFace | Marketplace pages wrapped in a media brand (YouTube and Instagram, self-reported). | Audience. Not a veneer or gum workflow. |
| PlyNetwork (Noida) | A plywood and laminates showcase. No public usage figures. The homepage returned an error when fetched for this research. | Same directory pattern. |
| IndiaMART | The default place a buyer looks. Matchmaking is product, price, location, and quantity, so an enquiry reaches listings. | Its help page, updated 17 June 2026, says it does not guarantee quality, authenticity, or legality. A TrustSEAL is not a physical inspection. There is no field for a licence scope, a face, a core, a moisture reading, or a broker’s commission. |
| M-EX (Nagpur) | A metal exchange, not a plywood site. This is the reference for the order book, not a rival for the cluster. | It does not trade gum or veneer. |

No funded company was found whose product is factory-to-factory plywood and veneer trade in this cluster.

### What M-EX does, and what version one copies

A seller on M-EX lists grade, size, quantity, location, and a reserve. Staff approve the listing. A buyer pays a view fee before he sees the full grade and the test certificate, which is how M-EX keeps rate-collectors out. Bids sit in a window. The high bid at or above the reserve wins, or the low offer at or below a buyer’s ceiling. Both sides get a deal confirmation and then deal direct. M-EX charges published fees. It does not take a hidden margin inside the price. Homepage volumes on that site are the company’s own figures, not an audited number. The mechanism is the lesson, not the headline count.

Version one copies the lot, the firm price, the window, and the direct deal. It skips the view fee while the room is only mills who already know each other. The price is visible to those mills, not to the open web. If the room later fills with people who only want to read rates, the view fee is the tool to add.

NCDEX is the other kind of exchange: an anonymous book that matches standard contracts by price and time, then settles delivery through a clearing house. Veneer is not a standard contract. A stack of poplar core at 8% moisture is not a stack of eucalyptus core at 14%. Copy price-time priority only after the spec already matches. Do not copy futures, margins, or cash settlement.

## Why a dedicated room wins

IndiaMART is built to sell the same enquiry to many subscribers and then step away from quality. That is the opposite of a repeat mill-to-mill relationship.

The four plywood sites already tried “a website for this industry.” The public record is a directory, a news page, and a media brand. None of them is where a Jagadhri mill buys core on a Tuesday.

A dedicated room wins because the data is the product: licence, face, core, moisture, thickness, resin batch, and a price both mills can see. A horizontal catalogue will not add that for one cluster. The hard part is not the software. It is that the first mills must write down prices they currently keep in their heads. That is why the pilot is a circle that already trades together.

## MVP scope

Web only. A link opens on the phone the owner already has. No Play Store and no App Store in version one.

Closed. No public signup. No paid listings. No national search campaign.

In the room:

- The founder’s known mills
- The peeling yards those mills already buy from
- The gum supplier those mills already use
- Two or three peer mills those owners will introduce

In the product:

- Phone login, GSTIN, and a mill address. A mill trades only after someone has seen the unit, or a mill already in the room has vouched for it.
- Trading-board lots with licence, grade, and species
- Order-book offers and bids for gum, core, and face, with a same-day expiry
- A match when spec and price cross, including a partial fill
- A written confirmation both sides can open later
- Hindi and English
- WhatsApp only as a ping that a post or a confirmation exists. The deal itself is on the site.

Out of version one:

- Wallets, credit, and payment guarantees
- A public price index
- Retail, laminates, and hardware
- A native app
- Broker tickets on the order book

Success for the pilot is a second order on the site between the same two mills. A count of signups is not success.

## Tech stack

- **Next.js** for the site the mill owner opens on his phone.
- **Node** as the server behind that site (Next.js server, one process, not a second backend for its own sake).
- **PostgreSQL** for mills, lots, posts, matches, and the short acceptance note after delivery.

Photos of stamps, calipers, moisture meters, and certificates need file storage beside the database. That can be any ordinary object store. It is not a fourth framework.

Version one does not need a mobile binary, a search cluster, or a payments provider.

## Go-to-market

The association is the door to the cluster. It is not the first conversation.

**First, the private circle.** The founder already knows mill owners. That replaces cold visits. Sit in two yards. Post the gum and the core that are actually there. Ask those owners for the two or three peers they already trade with. The Yamuna Nagar Plywood Association, which TERI recorded at over 200 members, is not asked to endorse an empty screen.

**Then the association.** Once a handful of mills have repeat lots on the book, take that record to the association as a working book. The ask is an introduction to members, not a logo on a launch. The association’s existing role is welfare and grievance of member mills. A room that moves spare gum inside the cluster is a member problem, which is why they will listen. They will not listen to a directory.

**What not to do.** Do not buy IndiaMART leads. Do not open self-serve signup to dealers across India before the Yamunanagar book is dull and reliable. Do not lead with “we remove the broker.” Outstation board can still move through a named broker. The order book is the part with no broker.

## Phased roadmap

**Phase 0 — one week in known yards.** Five to eight mills. Real surplus and real shortages only. Manual check: a person stands next to the pile or the tank the day the post goes up. Stop if the posts are fiction.

**Phase 1 — the suppliers those mills already use.** Peeling yards and one or two gum suppliers join as posters of their own lots. Still closed.

**Phase 2 — one outbound buyer.** A dealer or a project buyer brought by a mill already in the room. His lots are on the trading board, with licence and grade. If a broker brought him, the commission is a line on that deal, not on the order book.

**Phase 3 — the association.** Show the working record. Ask for member introductions. Still no public catalogue.

**Later, only if the book is in daily use.** A home-screen app if owners ask for one. A view fee if strangers start reading rates. Credit only after there is a stack of invoices and a repayment record, and only with a lender’s balance sheet. Not before.

## Open questions

1. Is Seedha the name the first mill owners will say out loud, or only a working title?
2. Who pays, and when? The pilot should be free. After that, the candidates are a small fee on a matched lot, or a flat monthly fee per mill. A fee that depends on publishing the cluster’s price will scare the first mills off.
3. Will a mill show a real tank level to a neighbour? The distress option (name hidden until the price is accepted) needs a yes or no from the first owners, not from us.
4. Is a same-day expiry right for veneer, and is gum’s expiry the certificate date instead?
5. Partial fills: will a mill split a tanker, or only sell the whole lot?
6. GST invoice on every order-book ticket. Some log trade already avoids the mandi fee and tax. The room should be useless for that load. Confirm the first mills accept that loss.
7. Hindi copy: who writes the words a yard supervisor will actually tap?
8. BIS licence check stays manual in the pilot. When does a wrong licence number become a block, not a note?
9. The association: a meeting after phase 0, or only after phase 2 has an outside buyer?
10. Payments stay off the platform until which milestone, if ever? Known mills already give each other credit. Guaranteeing payment needs capital this plan does not have.

## Sources

Cluster and supply: [TERI / SAMEEEKSHA, Yamuna Nagar plywood cluster, 2016](https://sameeeksha.org/pdf/clusterprofile/YamunaNagarPlywood.pdf). [Haryana Forest Department, agroforestry](https://haryanaforest.gov.in/agro-forestry-wood-based/). [The Tribune, wood shortage](https://www.tribuneindia.com/news/haryana/wood-shortage-rise-in-prices-leave-manufacturers-dejected-368261/). [The Tribune, loads skipping the mandi, 7 July 2023](https://www.tribuneindia.com/news/haryana/poplar-wood-being-supplied-illegally-523400/). [Astha Foundation note on timber commission agents](https://www.asthafoundation.in/img/29.pdf).

Standards and IndiaMART: [Quality Control Order, S.O. 1377(E), 15 March 2024](https://bis.gov.in/wp-content/uploads/2024/03/Plywood-and-Wooden-flush-door-shutters-QCO-2024.pdf). [IndiaMART help, fraudulent activity, updated 17 June 2026](https://help.indiamart.com/knowledge-base/fraudulent-activity/).

Directories and the metal exchange: [PlywoodBazar](https://www.plywoodbazar.com/about-us). [PlyNews](https://www.plynews.com/about-us.php). [WoodFace](https://woodface.in/about-us/). [PlyNetwork](https://www.plynetwork.in/). [M-EX, Nagpur](https://www.m-ex.in/).
