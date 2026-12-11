# Zomato Product Teardown

> A product manager's view of Zomato's food-delivery app: who it serves, how it makes money, which metrics matter, what's broken, and what I would build next.
> Blinkit (quick commerce) and District (going out) are covered only where they affect the food app.

*Written December 2026. Figures are from Eternal Ltd's Q2 FY27 results (quarter ending Sept 2026) as reported by the press and brokers. Anything marked **(est.)** is my own illustrative estimate, not company data.*

---

## 1. Snapshot: how big is it, and how is it doing?

Zomato is the food-delivery business of **Eternal Ltd**, the parent company renamed from Zomato Ltd in 2025. Eternal also owns Blinkit, District and Hyperpure.

| Metric (Q2 FY27) | Value |
|---|---|
| Food delivery Net Order Value (NOV) | **₹11,445 Cr**, +21.5% YoY |
| Food delivery adjusted EBITDA | **₹627 Cr**, 5.5% of NOV |
| Average monthly transacting customers | **28.0 M** |
| District (going out) NOV | ₹3,259 Cr, +58% YoY, still loss-making (−2.0% of NOV) |
| Blinkit adjusted EBITDA | ₹184 Cr (0.9% of NOV), its first profitable quarters |
| Eternal consolidated revenue | ₹24,621 Cr, +76% YoY |

**The takeaway:** food delivery is the mature, profitable core. It makes about 5.5% of order value as EBITDA, and its profits and its customers fund the newer bets (Blinkit, District). A PM working on the food app is protecting the company's cash engine, so the focus is order frequency and margin rather than growth at any cost.

---

## 2. What the product is

| Part | What it does | Why it exists |
|---|---|---|
| **Delivery** | Order from nearby restaurants, delivered in about 30 minutes | The core job: hot food at home |
| **Zomato Gold** | Paid membership with free delivery above a minimum order and extra discounts | Turns occasional users into habitual ones (frequency lock-in) |
| **Everyday / budget meals** | Home-style meals at low prices | Pulls in a daily, price-sensitive use case |
| **Food Rescue** | Orders cancelled by other customers are resold nearby at a discount | Cuts waste and recovers some cost on cancellations |
| **Ratings and reviews** | Restaurant ratings, dish photos, reviews | Zomato's original moat: it started as a restaurant discovery and review site |
| **Dining → District** | Table booking and dining offers moved to the separate District app | Gives going out its own brand while keeping the food app focused |

---

## 3. Users and jobs to be done

| User | Job to be done | Biggest fear | What the product must get right |
|---|---|---|---|
| **Hostel student / young professional** | "Feed me cheaply, tonight, with no effort" | Hidden fees doubling the price | Clear final price, budget options, offers |
| **Family ordering on weekends** | "A treat everyone agrees on" | Wrong or missing items for a big order | Group-friendly menus, order accuracy, refunds |
| **Restaurant owner** | "More orders without losing my margin" | High commissions and ad costs | Return on ad spend (ROAS), fair ranking, payout speed |
| **Delivery partner** | "Earn predictably for my hours" | Long waits at restaurants, unsafe targets | Batching, fair pay per km and per minute, insurance |

Zomato is a **three-sided marketplace**. A feature that delights customers but hurts restaurant margins or rider earnings will eventually backfire.

---

## 4. The user journey, step by step

| # | Stage | What the user feels | Friction | Opportunity |
|---|---|---|---|---|
| 1 | Open app | Hungry, slightly undecided | Too many banners and offers compete for attention | Put a "reorder your usual" shortcut first |
| 2 | Discover | Browsing, comparing | Ads look like organic results, and ratings feel inflated | Label "Sponsored" clearly; show order-based ratings |
| 3 | Choose restaurant | Narrowing down | ETA and fees differ by restaurant but appear late | Show the final ETA and fees on the restaurant card |
| 4 | Build cart | Excited | Add-on and customisation screens slow the flow | Smart defaults ("your usual: medium spice") |
| 5 | Checkout | Price-sensitive | Platform fee, delivery fee, GST and packaging stack up | One "all-in price" line with an expandable breakdown |
| 6 | Pay | Wants speed | Payment failures, coupons that don't apply | Auto-apply the best coupon; one-tap UPI |
| 7 | Wait / track | Anxious | ETA slips with no explanation | Explain the delay ("restaurant still preparing") and compensate automatically |
| 8 | Eat and come back | Satisfied, or not | Refunds for missing items take time | Instant self-serve refunds for trusted users |

**Insight:** most of the friction sits between deciding and paying (steps 3–6): price surprises and ETA changes. This is the drop-off zone to fix first.

---

## 5. The flywheel: how density lowers cost

```
More customers ─► more orders per area ─► riders do more trips per hour
       ▲                                         │
       │                                         ▼
 lower fees / better ETAs ◄── lower cost per delivery ◄── restaurants get more orders & join
```

Four levers make each order cheaper:
1. **Order density:** more orders per square km means shorter rider trips and less idle time.
2. **Batching:** two orders on one route split the delivery cost.
3. **Gold membership:** frequent users cluster demand in predictable areas and times.
4. **Restaurant ads:** ad revenue subsidises customer fees without raising commissions.

---

## 6. Business model: how does it make money?

| Revenue stream | How it works |
|---|---|
| **Restaurant commission** | A percentage of each order's value (typically 15–25% **(est.)**) |
| **Advertising** | Restaurants pay for higher placement and promoted listings |
| **Customer fees** | Delivery fee, platform fee per order, small-cart fee |
| **Gold membership** | Subscription fee in exchange for free delivery and discounts |

**Profit per order (simplified):**
`Contribution = commission + ads + customer fees − rider cost − discounts − payment and support costs`

Example: on a ₹400 order **(est.)**, roughly ₹70 commission + ₹15 ads + ₹25 fees − ₹55 rider − ₹20 discounts − ₹10 other ≈ **₹25 (about 6%)**. This is in line with the reported 5.5% margin.

---

## 7. Metrics that run the product

**Funnel (illustrative drop-offs, est.):**

```
App open           100%
Restaurant menu     60%
Add to cart         35%
Order placed        22%
Reorder in 30 days  ~55% of buyers
```

**Metric tree**

| Level | Metric | Why |
|---|---|---|
| ⭐ North Star | **Monthly orders per transacting customer** | Frequency drives both revenue and density |
| Experience | Delivery ETA accuracy, % of orders on time, order accuracy | Broken promises cause churn |
| Conversion | Menu-to-order rate, checkout abandonment | Price surprises show up here |
| Economics | Contribution per order, ad revenue per order | Keeps growth profitable |
| Guardrails | Restaurant churn, rider earnings per hour, complaint rate | Protects the other two sides of the marketplace |

---

## 8. Growth and retention loops

- **The reorder loop:** a good meal leads to "Order again" from history, which builds a habit. This is the cheapest growth Zomato has.
- **The Gold loop:** a member saves on delivery fees and wants to "get the money's worth", so orders more often. Gold members are the densest, most profitable users.
- **The review loop:** users rate and review, ratings improve discovery, and better choices lead to more orders. This is Zomato's original moat and still a differentiator.
- **The cross-app loop:** Zomato users are pushed towards Blinkit (groceries) and District (dining, events), so acquiring a customer once pays off across several apps.

---

## 9. Competitive landscape

| Competitor | How they differ | Where Zomato is exposed |
|---|---|---|
| **Swiggy** | Near-identical food app plus Instamart and Swiggy One | Price and offer wars; users switch with every coupon |
| **10-minute food (Swiggy Bolt, Zepto Café, Blinkit's own Bistro)** | Fast, limited menus from dark kitchens | Speed expectations rise; regular 30-minute delivery feels slow |
| **ONDC / aggregator-free apps (e.g. Rapido's food app)** | Low or zero commission for restaurants | Restaurants push customers to order direct |
| **Restaurants' own apps and cloud kitchens** | Direct ordering with loyalty discounts | Big brands bypass the platform |

**Summary:** food delivery in India is a **duopoly** (Zomato and Swiggy). Zomato competes on network density, ratings data and profitability, while new low-commission and ultra-fast players nibble at the edges.

---

## 10. UX and product critique

**What works**
- Search and discovery are excellent: dish-level search, photos and years of review data.
- Live tracking is clear, with rider location and status.
- Gold is simple to understand: free delivery is a promise people value.

**What hurts**

| Issue | Who it hurts | Possible fix | Metric to watch |
|---|---|---|---|
| Fees appear late in checkout | Price-sensitive users | Show an "all-in" price on the menu | Checkout abandonment |
| Ads blend into organic results | Customers' trust | Clear "Sponsored" tags; cap ads per screen | Click-to-order rate on ads |
| Slow refunds for missing items | Loyal users | Instant refunds based on trust score | Repeat rate after a complaint |
| ETA slips without explanation | Everyone waiting | Proactive delay messages with auto credit | Support tickets per 1,000 orders |

---

## 11. Strategy and bets

| Bet | Bull case | Bear case |
|---|---|---|
| **10-minute food (Bistro and similar)** | Wins quick snack and coffee occasions and raises order frequency | Limited menus and costly dark kitchens; cannibalises regular delivery |
| **Budget meals (Everyday-style)** | Opens daily meals for a large price-sensitive market | Thin margins; hard to deliver profitably under ₹150 |
| **Cross-selling Blinkit and District** | One customer, several apps, lower acquisition cost | Spreading focus too thin; separate apps fragment users |

---

## 12. Risks and open questions

- **Gig-worker regulation:** new social security codes and state laws (e.g. Karnataka's gig-worker law) add welfare costs per order. Who absorbs them: customers, restaurants or margin?
- **Commission pushback:** restaurant associations and antitrust scrutiny could cap commissions or ad practices.
- **Fee fatigue:** rising platform fees may hit a ceiling where users order less often.
- **Food safety incidents:** a single viral incident hurts trust across the whole platform.

---

## 13. What I would build next (RICE prioritisation)

*Scores are my own judgment, not company data. RICE = (Reach × Impact × Confidence) ÷ Effort.*

| Idea | Reach (users/qtr) | Impact (0.25–3) | Confidence | Effort (person-months) | RICE score |
|---|---|---|---|---|---|
| **All-in price on the menu** (no surprise fees) | 25 M | 2 | 80% | 3 | **13.3 M** |
| **Instant refunds for trusted users** | 4 M | 2 | 70% | 2 | **2.8 M** |
| **"Your usual" one-tap reorder on home screen** | 15 M | 1 | 80% | 2 | **6.0 M** |
| **Proactive delay alerts with auto credit** | 8 M | 1 | 60% | 4 | **1.2 M** |

**Priority:** 1) All-in pricing → 2) One-tap reorder → 3) Instant refunds → 4) Delay alerts.
The top two attack the biggest drop-off zone (checkout) and the North Star (order frequency).

**How I would launch #1:** A/B test in two cities. Primary metric: checkout conversion. Guardrails: average order value and contribution per order. Success = +3% conversion with no fall in contribution.

---

## 14. Using this in an interview

| Question type | Example | How to start |
|---|---|---|
| **Guesstimate** | "How many orders does Zomato deliver per day in Bangalore?" | Population → online users → ordering users → orders per user per month → divide by 30 |
| **Strategy** | "Should Zomato launch 10-minute food delivery?" | Who is the user, which occasion, does it cannibalise regular orders, what are the unit economics? |
| **Product design** | "Design Zomato for elderly users" | Their jobs (health, simplicity) → biggest pain points → 2–3 features → success metric |
| **Root cause** | "Orders dropped 10% last week. Why?" | Internal vs external → which cities, platforms, segments → funnel step where it broke |

---

## Sources

- Eternal Ltd Q2 FY27 coverage: [Axis Direct result update](https://simplehai.axisdirect.in/images/2024/Eternal-Ltd---Q2FY27-Result-Update---22101026.pdf), [Investywise: shareholder letter summary](https://www.investywise.com/eternal-limited-shareholder-letter-and-q2fy27-results), [Kalkine: Q2 FY27 results](https://www.kalkine.co.in/article/earnings/eternal-ltd-nseeternal-q2-fy27-profit-nearly-doubles-as-blinkit-lifts-its-store-ambitions), [ScanX: adjusted EBITDA](https://scanx.trade/stock-market-news/companies/eternal-q2-ebitda-rises-7-5b-beats-estimate-5-3b/54123244), [Multibagg: Q2 FY27 analysis](https://www.multibagg.ai/market-pulse/articles/eternal-q2fy27-f940c7d5-5973-48a2-ba13-73cfc845335e)
- District launch: [Inc42](https://inc42.com/buzz/zomato-rolls-out-district-app-for-android-iphone-users), [Business Today](https://www.businesstoday.in/technology/news/story/zomato-launches-district-app-for-dining-and-live-events-experiences-see-details-454001-2024-11-16)
- Structure inspired by [Quadra's Swiggy teardown](https://quadra.management/teardowns/swiggy).
- Product observations are from using the Zomato app.

---
*This is an independent analysis for learning and portfolio purposes. It is not affiliated with Zomato or Eternal Ltd.*
