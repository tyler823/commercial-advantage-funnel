# Repository Audit — Adding a Third Marketing Funnel

**Repo:** `tyler823/commercial-advantage-funnel`
**Audit date:** 2026-08-21
**Audited commit:** `3557a43` ("Create index.html") — the only commit in the repository
**Nature of this document:** Read-only audit. No code was added, changed, or deleted. This file is the only thing that was created.

---

## Read this part first

Before the numbered answers, you need to know that **the questions I was asked to answer assume a bigger, more organized project than what is actually here.** I want to be straight with you rather than invent tidy answers.

Here is the entire repository:

```
commercial-advantage-funnel/
└── index.html          (1,060 lines, 61 KB)
```

That is it. One file. One commit. Nothing else — no folders, no hidden files, no configuration, no images, no video file, no README.

What this means in plain English:

| The question assumed… | What is actually true |
| --- | --- |
| Two funnels live in this repo | **One** funnel lives here, and it is the Mr. Restore one |
| A framework and package manager | **None.** Hand-written HTML, CSS and JavaScript in one file |
| A build and deploy pipeline | **None.** No config files of any kind |
| Prices live in a config/data file | Prices are **typed directly into the page**, in 8 separate places |
| A Vimeo video is embedded | **No Vimeo.** It points at a local `.mp4` that **is not in the repo** |
| Analytics and pixels are installed | **Zero.** No GA4, no GTM, no Meta pixel, nothing |
| The lead form sends data somewhere | It posts to a **placeholder URL that does not exist** |

Two of those deserve to be shouted, because they mean the page is not working right now:

> ### ⚠️ Every lead submitted through this page is being thrown away.
> The form sends data to `https://YOUR_GHL_WEBHOOK_URL_HERE` — a fill-in-the-blank placeholder that was never replaced with a real address. Worse, the code is written so that failure is invisible: the visitor still sees "Your Credit Is Activating," and nothing is logged anywhere. Full detail in section 5.

> ### ⚠️ The video on the page is broken.
> The page asks the browser for a file called `Funnel_Video.mp4` sitting next to it. That file is not in the repository. Visitors see an empty black box. Full detail in section 7.

Neither of these is caused by the third funnel. They are broken today, on the funnel you already have.

**A note on "paste that entire file":** you asked me to paste the whole file for pricing, FAQ, testimonials, and brand colors. All four live inside the same single `index.html`, so pasting "the entire file" four times would mean reproducing the same 61 KB document four times over. Instead I paste the **exact relevant block, verbatim, with real line numbers** so you can find it. Nothing is paraphrased or trimmed inside a code block.

---

## 1. Stack and deployment

**Framework:** None. There is no React, Next.js, Vue, Astro, WordPress, or any other framework.

**Language:** Plain HTML, plain CSS, and plain JavaScript — the three native languages of the web browser. No TypeScript, no compiled or pre-processed code.

**Package manager:** None. There is no `package.json`, so there are no installed dependencies and nothing to install. (A "package manager" — npm, yarn, pnpm — is the tool that downloads third-party code libraries. This project uses no third-party libraries at all, with one exception: it loads a font from an outside web address, covered in section 4.)

**Is this one website or several?** One single page. It *looks* like a three-page journey, but it is not. All three steps are inside the same file, and JavaScript hides two of them at a time and reveals the third:

- **Panel 1 — Awareness** (`index.html` lines 472–715): hero, video, "why different," testimonials, credit benefits
- **Panel 2 — Consideration** (lines 720–890): credit calculator, three pricing plans, how-credit-works, FAQ
- **Panel 3 — Conversion** (lines 895–974): the lead capture form

The switching is done by one small function (lines 986–995) that adds and removes an `active` class. The web address in the browser bar **never changes** as the visitor moves through the funnel. This has real consequences, covered in section 9.

**How is it built?** It is not built. There is no build step. The file is already in its final form — a browser can open it directly. This is genuinely a point in your favor: there is nothing to compile, so there is nothing to break.

**How is it deployed?** I cannot tell you, because **there is nothing in this repository that describes deployment.** I checked for every common marker:

| File I looked for | What it would have told us | Found? |
| --- | --- | --- |
| `vercel.json` | Deployed on Vercel | ❌ Absent |
| `netlify.toml` | Deployed on Netlify | ❌ Absent |
| `.github/workflows/` | Automated deploy via GitHub Actions | ❌ Absent |
| `Dockerfile` | Deployed as a container | ❌ Absent |
| `CNAME` | Custom domain via GitHub Pages | ❌ Absent |
| `wrangler.toml` | Deployed on Cloudflare | ❌ Absent |
| `firebase.json` | Deployed on Firebase | ❌ Absent |
| `_config.yml` / `.nojekyll` | GitHub Pages settings | ❌ Absent |

**Where is DNS/hosting pointed?** **Unknown, and not answerable from this repository.** DNS records live in a domain registrar's control panel (GoDaddy, Namecheap, Cloudflare, etc.), never inside a code repository — so their absence here is normal. But the *hosting platform* config is also absent, which is less normal.

The practical takeaway: the connection between "this file" and "the live website" is configured **somewhere outside this repo** — most likely by clicking around in a hosting dashboard (Vercel, Netlify, or Cloudflare Pages all support connecting a GitHub repo and serving it with zero config files). **Nobody can safely add a third funnel until you confirm which dashboard that is.** This is step 1 of the checklist in section 8.

**Is there a README with setup notes?** **No.** There is no README, no setup notes, no comments explaining deployment, and no documentation of any kind. The only comments in the file are visual section dividers.

**One more thing worth flagging:** the repository is named `commercial-advantage-funnel`, but the file inside it is the **Mr. Restore** funnel — the page title is "Mr. Restore Advantage | Your Monthly Payment Never Disappears," and the form tags every lead as `Funnel-2-Credit-Math`. So the repo name already describes the funnel you *want to build*, not the one it *contains*. Expect this to confuse people. Address it explicitly rather than letting it fester.

---

## 2. How the two live funnels are separated

**Direct answer: they are not separated in this codebase, because only one of them is in this codebase.**

I searched the entire repository — every file, and every commit in the git history — for any trace of a second funnel or any domain-splitting mechanism. Here is what I searched for and what I found:

| Splitting mechanism I checked for | Found? |
| --- | --- |
| Separate folders per funnel | ❌ No folders at all |
| Separate apps / workspaces | ❌ No |
| Route-based split (e.g. `/mrrestore`, `/commercial`) | ❌ No routing exists |
| Subdomain detection in middleware | ❌ No middleware file; no `window.location`, `hostname`, or `location.host` anywhere in the code |
| Environment variables | ❌ No `process.env`, no `NEXT_PUBLIC_*`, no `.env` file, no env vars of any kind |
| The strings `takeadvantage` or `mrrestore` appearing in code | ❌ Neither string appears **anywhere** in the file |

The repository contains **one** funnel. Based on the page's own self-identification, it is the Mr. Restore one:

- Page title: `Mr. Restore Advantage | Your Monthly Payment Never Disappears`
- Navigation logo: `Mr. Restore Advantage`
- CSS comment at line 11: `BRAND PALETTE — Mr. Restore Brand Guide`
- Hidden form field at line 961: `value="Funnel-2-Credit-Math"`
- Lead tag at line 1050: `'Funnel-2 | Credit Interest'`

That last pair is the most informative thing in the file. The code calls itself **"Funnel-2."** So a "Funnel-1" exists and was labelled as such by whoever wrote this — but **it is not in this repository.** It lives somewhere else: a different repo, a different hosting account, a page builder, or a GoHighLevel-hosted page.

### Do they share components? Was one copy-pasted from the other?

**There are no components to share.** "Components" means reusable building blocks — a header written once and used in many places. This file has none. Every headline, button, price, and icon is written inline exactly where it appears, once.

**Was it copy-pasted?** I cannot verify this by comparing against Funnel-1, because Funnel-1 is not here. But the evidence strongly suggests this file was **hand-authored as a standalone document**, and the `Funnel-2` labels suggest it was created as a *sibling* of Funnel-1 rather than a shared build. The strongest tell is the duplication *within this one file*: the same numbers are re-typed in many separate places (documented in section 3). Someone maintaining shared code would not do that; someone writing a one-off page would.

### Estimate the percentage of shared code

**0% shared, by any technical measure.** Not "a little" — literally zero. There is no shared file, no shared stylesheet, no shared script, no shared config, no import, and no include. Nothing in this repository is capable of being shared with another funnel, because sharing requires a second thing to share with, and there is no mechanism for it.

Two figures are more useful to you than "0%":

- **Reusable by copy-paste: roughly 85–90%.** The CSS (lines 9–456, about 43% of the file) is generic layout and component styling — buttons, cards, grids, the FAQ accordion, the responsive rules. Almost none of it is specific to residential customers. The JavaScript (lines 978–1058, about 8%) is entirely generic: panel switching, the calculator, the FAQ toggle, form submission. All of it works unchanged for a commercial funnel.
- **Must be rewritten: roughly 10–15%.** This is the marketing copy — headlines, testimonials, FAQ answers, plan features, and the dollar figures. A commercial audience (property managers, facilities directors, multi-site owners) needs different pricing, different proof, and different objections handled.

**But understand what "copy-paste 85%" actually costs you.** It means you now maintain the same CSS in two files. Change a button color and you change it twice. Fix a layout bug and you fix it twice — or, more realistically, you fix it once and the other funnel silently keeps the bug. This is the single biggest strategic decision in front of you, and I address it at the end of this section.

### The key question: what is the minimum to add `commercial.takeadvantage.app`?

**Minimum set of files that must be created or changed:**

| # | File path | Create or change | Why |
| --- | --- | --- | --- |
| 1 | `commercial/index.html` | **Create** | The commercial funnel page itself. Start as a copy of `index.html`, then replace the marketing copy, prices, testimonials, and FAQ. This is the only strictly *required* code file. |
| 2 | `index.html` | **Change** — one line | Line 979 must get the real GoHighLevel webhook address instead of the placeholder, or the existing funnel keeps discarding leads. Not caused by the third funnel, but you should not ship a second broken form. |
| 3 | `Funnel_Video.mp4` | **Create** (add the asset) | The video the existing page references is missing. Add it, or change line 560 to point at a real address. |
| 4 | *(hosting dashboard)* | **Configure** — no file | Point `commercial.takeadvantage.app` at the new page. On most platforms this is dashboard clicks, not a file. |
| 5 | `vercel.json` **or** `netlify.toml` | **Create** *(only if needed)* | Only if your host requires a config file to map the subdomain to the folder. Which file — or neither — depends on the host, which is currently unknown. |
| 6 | `README.md` | **Create** *(strongly recommended)* | Not required to function. Required for anyone to ever safely touch this again. Right now the deployment method exists only in somebody's memory. |

**Absolute minimum if everything goes well: one new file** (`commercial/index.html`) **plus hosting dashboard configuration.** Items 2 and 3 are pre-existing breakage you should fix while you are in there. Item 5 is conditional. Item 6 is judgment.

### Is this mostly a configuration change or a new site build?

**Neither, exactly — and the honest answer matters more than a tidy label.**

It is **not a configuration change.** A configuration change would mean the codebase was built to accept new funnels and you just declare a new one. Nothing here supports that. There is no funnel list, no config file, no template, no data layer. There is no switch to flip.

It is **not a full new site build** either. You are not starting from nothing. You have a complete, well-designed, working page structure to copy, and roughly 85% of it — all the CSS and all the JavaScript — carries over untouched.

**The accurate description: it is a copy-and-rewrite.** Duplicate one HTML file, then rewrite the marketing content inside the copy. For a competent person, the code mechanics are perhaps an hour. **The real work is writing commercial marketing copy and deciding commercial pricing** — and that is a marketing job, not a developer job. Do not let anyone quote you a large development estimate for this. The hard part is not technical.

### One recommendation, stated plainly

You are about to go from one funnel to two funnels in this repo, on your way to three total. **This is exactly the moment where copy-paste stops being cheap and starts being expensive.** With two copies of the same 450 lines of CSS, every future design change is done twice, and they will drift apart.

You have two options, and I recommend the first:

- **Option A — Copy-paste now, accept the duplication (recommended).** Ship the commercial funnel as a copied file. It is fast, it is low-risk, nothing existing can break, and a non-developer can do most of it. The cost is real but manageable at two or three funnels. **Take this option if you want the commercial funnel live soon.**
- **Option B — Restructure first, so all funnels share one stylesheet and one set of content files.** Pull the CSS into a shared `styles.css`, move all copy into per-funnel data files, and build pages from a template. This is the right long-term architecture, and it is what you would want at five-plus funnels. But it is a genuine development project, it touches the funnel that is currently live and earning, and it delays the commercial launch. **Take this option only if you already know you are heading well past three funnels.**

At three funnels, Option A is still the better trade. Revisit at four or five.

---

## 3. Where the content lives

**Direct answer: all marketing copy is hardcoded inside the page. There are no config files or data files. There is nowhere else for it to live — the repository contains exactly one file.**

"Hardcoded" means the words and numbers are typed directly into the page's structure, mixed in with the layout instructions. The opposite — what you would want — is a separate list of plans and prices that the page reads from, so you change a price in one place and it updates everywhere.

**The consequence, which is the important part of this section:** the number `199` is typed into the file **eight separate times**, in eight separate places, and the dollar amounts derived from it (`$2,388`, `$4,776`, `$3,582`, `$1,194`, `$597`) are typed in as pre-calculated text several more times. To change the Advanced plan price from $199, someone must find and correctly update every one of them **and recompute the derived totals by hand.** Miss one and the page contradicts itself — a visitor sees $219/mo next to "builds $2,388/year," which is wrong and erodes trust at exactly the moment you are asking for money.

Here is every place the pricing appears:

| Location | Line(s) | What is there |
| --- | --- | --- |
| Hero credit bar | 492 | `$199/mo` and `$2,388` as literal text |
| "What Makes Advantage Different" card | 522 | `$119, $199, or $299` as literal text |
| "Your Money Doesn't Disappear" card | 588 | `$2,388 accumulated after Year 1 at $199/mo` |
| Testimonial (Diane L.) | 627 | `$199/mo` inside the quote |
| Surplus credit scenario | 684 | `18 months at $199` and `$3,582` |
| Calculator tabs | 733–740 | `119`, `199`, `299` passed to code, **and** displayed as text |
| Calculator timeline defaults | 744–747 | `$597`, `$1,194`, `$2,388`, `$4,776` pre-typed |
| **Plan cards (the main pricing table)** | **764–822** | `119`, `199`, `299` in code **and** as display text |
| "How Credit Works" steps | 827–840 | `$119, $199, or $299`, `$199`, `$2,388` |
| JavaScript default plan | 981 | `price:199` |
| Form hidden field | 960 | `value="199"` |

### The file where plan pricing ($119, $199, $299) is defined

**File path: `/home/user/commercial-advantage-funnel/index.html`** — the repo's only file. There is no separate pricing file.

The **authoritative** definition of pricing is the plan-card block below. This is the one that visitors click and that sets what gets sent to your CRM. Pasted verbatim, `index.html` lines 764–822:

```html
  <!-- PLANS -->
  <div class="plans-section">
    <div class="plans-header">
      <h3>Choose Your <em>Advantage Plan</em></h3>
      <p>Month-to-month · No long-term commitment · Cancel anytime</p>
    </div>
    <div class="plans-grid">
      <div class="plan" onclick="selectPlan('Essential',119,'1 Annual Inspection · Deductible Credit')">
        <div class="plan-name">Essential</div>
        <div class="plan-tag">Start your protection today</div>
        <div class="plan-price"><sup>$</sup>119</div>
        <div class="plan-mo">per month</div>
        <div class="plan-credit">Builds <strong>$1,428/year</strong> in restoration credit toward your deductible or mitigation.</div>
        <ul class="plan-features">
          <li>Annual Multi-Point Inspection</li>
          <li>Thermal &amp; Moisture Imaging</li>
          <li>Antimicrobial Treatment</li>
          <li>Plumbing &amp; Appliance Checks</li>
          <li>24/7 Emergency Response</li>
          <li>Customized Risk Report</li>
        </ul>
        <button class="plan-btn">Select Essential →</button>
      </div>
      <div class="plan featured" onclick="selectPlan('Advanced',199,'2 Bi-Annual Inspections · Priority Response')">
        <div class="plan-badge">Most Popular</div>
        <div class="plan-name">Advanced</div>
        <div class="plan-tag">The smart homeowner's choice</div>
        <div class="plan-price"><sup>$</sup>199</div>
        <div class="plan-mo">per month</div>
        <div class="plan-credit">Builds <strong>$2,388/year</strong> in credit. Two professional inspections keep your home continuously monitored.</div>
        <ul class="plan-features">
          <li>Bi-Annual Multi-Point Inspections</li>
          <li>Thermal &amp; Moisture Imaging</li>
          <li>Annual Antimicrobial Treatment</li>
          <li>Plumbing &amp; Appliance Checks</li>
          <li>24/7 Priority Response</li>
          <li>Full Credit Toward Deductible/Mitigation</li>
        </ul>
        <button class="plan-btn">Select Advanced →</button>
      </div>
      <div class="plan" onclick="selectPlan('Elite',299,'Quarterly Inspections · Unlimited Credit')">
        <div class="plan-name">Elite</div>
        <div class="plan-tag">Maximum credit, maximum protection</div>
        <div class="plan-price"><sup>$</sup>299</div>
        <div class="plan-mo">per month</div>
        <div class="plan-credit">Builds <strong>$3,588/year</strong> in credit. Quarterly inspections + unlimited mitigation coverage.</div>
        <ul class="plan-features">
          <li>Quarterly Thermal &amp; Moisture Inspections</li>
          <li>Antimicrobial Treatment Every Visit</li>
          <li>Plumbing &amp; Appliance Checks</li>
          <li>Guaranteed Priority Response</li>
          <li>Unlimited Mitigation Credit</li>
          <li>Dedicated Account Manager</li>
        </ul>
        <button class="plan-btn">Select Elite →</button>
      </div>
    </div>
  </div>

```

Two supporting places also define the same prices. The calculator tabs, lines 732–741:

```html
      <div class="tab-row">
        <div class="tab" onclick="updateCalc(119,'Essential',this)">
          <span class="tp">$119</span><span class="tn">Essential</span>
        </div>
        <div class="tab active" onclick="updateCalc(199,'Advanced',this)">
          <span class="tp">$199</span><span class="tn">Advanced</span>
        </div>
        <div class="tab" onclick="updateCalc(299,'Elite',this)">
          <span class="tp">$299</span><span class="tn">Elite</span>
        </div>
```

And the JavaScript starting value, which decides what a visitor gets if they never click a plan card — `index.html` lines 980–981:

```javascript
let currentPanel = 1;
let plan = {name:'Advanced', price:199, detail:'2 Bi-Annual Inspections · Priority Response'};
```

Note the pattern in the plan cards: each price appears **twice** — once as a number the code uses (`selectPlan('Advanced',199,...)`) and once as text the visitor reads (`<sup>$</sup>199`). These two are completely independent. **Nothing keeps them in sync.** Change the displayed text and forget the code value, and the page will show one price while sending a different one to your CRM. That is a billing dispute waiting to happen.

### FAQ items

**Same file, hardcoded, no data file.** Seven FAQ items, `index.html` lines 852–888, verbatim:

```html
  <!-- FAQ -->
  <div class="faq-section">
    <div class="faq-inner">
      <div class="faq-hdr">
        <div class="section-tag" style="color:var(--red)">Questions About the Credit Model</div>
        <h2>Frequently Asked Questions</h2>
      </div>
      <div class="faq-item">
        <button class="faq-q" onclick="toggleFaq(this)">Can my credit be used toward my insurance deductible? <span class="faq-icon">+</span></button>
        <div class="faq-a">Yes. Your accumulated credit can be applied toward your insurance deductible on a covered claim, or directly toward the mitigation/reconstruction costs if you're handling it without insurance involvement.</div>
      </div>
      <div class="faq-item">
        <button class="faq-q" onclick="toggleFaq(this)">What happens if I never have a water damage event? <span class="faq-icon">+</span></button>
        <div class="faq-a">You still received professional thermal imaging inspections that identified and prevented potential damage — protecting your home's structural integrity and value. The inspections themselves are worth more than the subscription cost in many cases.</div>
      </div>
      <div class="faq-item">
        <button class="faq-q" onclick="toggleFaq(this)">Is there a cap on how much credit I can accumulate? <span class="faq-icon">+</span></button>
        <div class="faq-a">There is no cap on credit accumulation. Every month you're subscribed, your full payment is added to your credit balance. Elite members in particular accumulate credit against potentially unlimited mitigation costs.</div>
      </div>
      <div class="faq-item">
        <button class="faq-q" onclick="toggleFaq(this)">What if I cancel and then re-subscribe later? <span class="faq-icon">+</span></button>
        <div class="faq-a">Credit resets to $0 upon cancellation. If you re-subscribe, your credit begins accumulating fresh from your first new payment. There is no penalty for canceling or re-subscribing.</div>
      </div>
      <div class="faq-item">
        <button class="faq-q" onclick="toggleFaq(this)">Does credit apply to any type of restoration? <span class="faq-icon">+</span></button>
        <div class="faq-a">Credit applies to mitigation and reconstruction work for covered events (water, fire, or storm damage) performed by Mr. Restore. It does not apply to voluntary remodels, cosmetic improvements, or general maintenance repairs.</div>
      </div>
      <div class="faq-item">
        <button class="faq-q" onclick="toggleFaq(this)">Can I take my credit with me if I move? <span class="faq-icon">+</span></button>
        <div class="faq-a">Yes. Upon verified relocation, your full accumulated credit balance transfers to your new property. Your membership stays active and continuous throughout the move — you never lose what you've built just because your address changes. This is one of the key distinctions between Advantage credit and a standard home warranty, which is always property-specific.</div>
      </div>
      <div class="faq-item">
        <button class="faq-q" onclick="toggleFaq(this)">What happens if my credit is more than my deductible? <span class="faq-icon">+</span></button>
        <div class="faq-a">If your accumulated credit exceeds your insurance deductible, Mr. Restore applies the credit to cover your deductible in full — meaning your out-of-pocket cost is $0. The remaining unused credit doesn't disappear. It carries forward and continues building toward the next covered event. In the right scenario, you can move through an entire restoration without paying a single dollar out of pocket, and still have credit left over afterward.</div>
      </div>
    </div>
  </div>
```

Each item is a question button plus a hidden answer. Clicking runs `toggleFaq` (lines 1031–1036), which closes any open item and opens the clicked one — so only one answer shows at a time. **There is a bug in how these are sized; see section 9.**

### Testimonials

**Same file, hardcoded, no data file.** Three testimonials, `index.html` lines 604–636, verbatim — I have included the star rating and review-count header because those are hardcoded claims too:

```html
  </div>

  <!-- PROOF -->
  <div class="proof">
    <div class="proof-inner">
      <div class="proof-header">
        <div>
          <div class="section-tag">Member Experiences</div>
          <h2>Real Credit. Real Protection. Real Members.</h2>
        </div>
        <div style="text-align:right">
          <div class="stars">★★★★★</div>
          <div style="font-size:12px;color:var(--muted)">4.9 / 5 · 1,000+ reviews</div>
        </div>
      </div>
      <div class="reviews">
        <div class="rv">
          <div class="rv-stars">★★★★★</div>
          <p class="rv-text">"After 16 months in the Advanced plan, we had $3,184 in credit. When our slab leak hit, it covered our entire deductible. The inspection the prior year had flagged a pressure anomaly in that same line."</p>
          <div class="rv-attr"><div class="av">MK</div><div><div class="rv-name">Michael K.</div><div class="rv-role">Advanced Member · Plano, TX</div></div></div>
        </div>
        <div class="rv">
          <div class="rv-stars">★★★★★</div>
          <p class="rv-text">"I was skeptical about yet another monthly subscription. But the math is undeniable — at $199/mo I'm building nearly $2,400 a year that I keep. And my home has been inspected twice. It pays for itself either way."</p>
          <div class="rv-attr"><div class="av">DL</div><div><div class="rv-name">Diane L.</div><div class="rv-role">Advanced Member · Southlake, TX</div></div></div>
        </div>
        <div class="rv">
          <div class="rv-stars">★★★★★</div>
          <p class="rv-text">"The thermal imaging on my first inspection found moisture in the wall behind my master shower. I had no idea. The repair was $1,100. Without them finding it, it would have been mold remediation at $15,000+."</p>
          <div class="rv-attr"><div class="av">AP</div><div><div class="rv-name">Amanda P.</div><div class="rv-role">Elite Member · Westlake, TX</div></div></div>
        </div>
      </div>
    </div>
```

Notes you should act on:

- The `4.9 / 5 · 1,000+ reviews` rating and the `★★★★★` stars are **typed-in text**, not pulled from Google or any review platform. They will not update on their own, and they will silently become inaccurate. Someone must remember to check them.
- The three reviewer initials (`MK`, `DL`, `AP`) are typed into colored circles by hand — there are no photos.
- All three testimonials are **residential homeowners** in Plano, Southlake, and Westlake, and all three reference home-specific details (slab leak, master shower, "my home"). **None of them can be reused on a commercial funnel.** You will need commercial testimonials — property managers, facilities directors, multi-site owners — before the commercial page is credible. Plan for this now; it usually takes longer to collect than to build the page.

---

## 4. Styling

**Styling system: plain hand-written CSS, embedded directly in the page.**

There is no styling framework — no Tailwind, no Bootstrap, no Sass, no CSS modules, no styled-components. All 448 lines of styling sit in one `<style>` block inside `index.html` (lines 9–456).

The one modern technique in use, and used well, is **CSS custom properties** (also called CSS variables). This means the brand colors are each defined once at the top with a name like `--blue`, and everywhere else the code refers to the name instead of repeating the color code. **Change the value at the top and every use of it updates.** This is genuinely good, and it is the reason re-skinning this page for a commercial audience would be easy.

### The file where brand colors and fonts are defined

**File path: `/home/user/commercial-advantage-funnel/index.html`** — again, the only file. Colors and fonts are defined in the `:root` block. Pasted verbatim, lines 9–25:

```css
<style>
/* ============================================================
   BRAND PALETTE — Mr. Restore Brand Guide
   Deep Sea Navy #0d2442 · Washed Black #272727 · Bright Red #ff3131 · Royal Blue #3828eb
   Font: Open Sauce One
   ============================================================ */
:root{
  --navy:#0d2442; --navy2:#0a1d38; --navy3:#0f2d52;
  --black:#272727; --black2:#1e1e1e;
  --red:#ff3131; --red2:#e01c1c;
  --blue:#3828eb; --blue2:#2a1dc7;
  --white:#ffffff; --off:#d6e0ef; --muted:#8fa8c4;
  --font:'Open Sauce One','Nunito',sans-serif;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--navy2);color:var(--white);font-family:var(--font);overflow-x:hidden}
```

**Brand colors, plain English:**

| Variable | Color code | What it is | Where it is used |
| --- | --- | --- | --- |
| `--navy` | `#0d2442` | Deep Sea Navy | Panel 2 background |
| `--navy2` | `#0a1d38` | Darker navy | Page background, panels 1 & 3 |
| `--navy3` | `#0f2d52` | Lighter navy | Testimonials, FAQ backgrounds |
| `--black` | `#272727` | Washed Black | Nav bar, cards, form box |
| `--black2` | `#1e1e1e` | Darker black | Plan cards, video section |
| `--red` | `#ff3131` | Bright Red | **Accent + all main buttons.** Headline emphasis, submit button |
| `--red2` | `#e01c1c` | Darker red | Red button hover |
| `--blue` | `#3828eb` | Royal Blue | **Primary brand color.** Buttons, icons, progress bar, highlights |
| `--blue2` | `#2a1dc7` | Darker blue | Blue button hover |
| `--white` | `#ffffff` | White | Main text |
| `--off` | `#d6e0ef` | Off-white / pale blue | Body paragraph text |
| `--muted` | `#8fa8c4` | Muted blue-grey | Small print, secondary text |

The comment at line 11 states these come from the **Mr. Restore Brand Guide**. That is a flag for the commercial funnel: if `commercial.takeadvantage.app` is meant to carry a different brand identity, these twelve values are what you change — and because they are variables, **changing them here re-skins the entire page.** If commercial shares the Mr. Restore brand, change nothing.

One additional palette note: three colors are used but **not** defined as variables — `#4ade80` (the green for positive numbers, used at lines 207, 211, 969), `#f5c842` (the gold for star ratings, lines 162, 166), and `#ff7070` (a red gradient stop, line 78). These are typed in directly and will **not** update if you change the palette. Minor, but it is the kind of thing that produces one stubbornly wrong-colored element after a rebrand.

**Fonts:** one font family, `Open Sauce One`, defined at line 22 as `--font`. It is loaded from an outside web address at lines 7–8:

```html
<link rel="preconnect" href="https://fonts.cdnfonts.com"/>
<link href="https://fonts.cdnfonts.com/css/open-sauce-one" rel="stylesheet"/>
```

**This is the only external dependency in the entire project, and it is a weak point.** `fonts.cdnfonts.com` is a third-party font host — not Google Fonts, which is the industry-standard, heavily-mirrored option. If that service is slow, blocked, or shuts down, your page falls back to `Nunito` (which is not loaded either, so it will not work) and then to the browser's default sans-serif. The page would still function and read fine, but it would look noticeably off-brand. See section 9.

**Spacing: there is no spacing system, and this is the weakest part of the styling.** Unlike the colors, spacing was never turned into variables. There are **94 separate hand-typed** `padding`, `margin`, and `gap` values scattered through the stylesheet, and **19 different font sizes** (8px, 10px, 11px, 12px, 13px, 14px, 15px, 16px, 17px, 18px, 19px, 20px, 21px, 22px, 24px, 26px, 28px, 50px, 52px). A designed system would use maybe five or six. In practice this means: if you want the commercial funnel to feel more spacious or more compact, there is no single dial to turn — someone has to hunt through the stylesheet by hand.

**Responsive design:** there is exactly one breakpoint, `@media(max-width:900px)` at lines 443–455. Below 900px wide, the multi-column layouts collapse to single columns. It covers the essentials, but with only one breakpoint there is **no tablet-specific handling and no small-phone handling.** Test the commercial funnel on a real phone before launch; do not trust it by inspection.

---

## 5. Lead capture

**Direct answer: right now, the data goes nowhere. Every submitted lead is silently discarded.**

I traced the full path. Here is what happens, step by step, when someone fills in the form and clicks "Activate My Credit":

1. The form's `onsubmit="submitForm(event)"` (line 935) hands control to the `submitForm` function at line 1038.
2. `e.preventDefault()` (line 1039) stops the browser's normal submit, so **nothing is sent anywhere by default.**
3. The button is disabled and its text changes to "Submitting..." (line 1041).
4. All the field values are gathered into a package, plus three CRM tags and a timestamp (lines 1043–1052).
5. That package is sent by `fetch` to the address held in `GHL_WEBHOOK_URL` (line 1053).
6. **The form is hidden and the green "Your Credit Is Activating" success message is shown (lines 1055–1056) — regardless of whether step 5 worked.**

**The destination — and the problem.** Line 979 reads:

```javascript
const GHL_WEBHOOK_URL = 'https://YOUR_GHL_WEBHOOK_URL_HERE';
```

`YOUR_GHL_WEBHOOK_URL_HERE` is a fill-in-the-blank placeholder that **was never replaced with a real address.** "GHL" is GoHighLevel, a CRM and marketing platform, and the code, the payload shape, and the `tags` array all confirm the intent was to send leads into GoHighLevel via a webhook (a webhook is just a private web address that a system listens on for incoming data). But that address is not a real place. Every submission fails.

**Why nobody noticed.** Three design choices combine to hide the failure completely:

- `mode:'no-cors'` (line 1053) tells the browser "send this and do not tell me what came back." The code is **structurally incapable** of detecting success or failure.
- The `try/catch` (lines 1053–1054) swallows any error into `console.warn` — the browser's developer console, which no visitor and no marketer ever opens.
- The success message is shown **outside** and after the error handling, so it displays unconditionally.

The result: a visitor types their name, email, phone, and full home address, clicks the button, sees a reassuring green confirmation, and closes the tab believing a specialist will call them within 24 hours. **Nobody will.** There is no record they ever visited. There is no fallback — no backup email, no local storage, no secondary logging. The lead is simply gone.

**How long this has been true:** the repository has exactly one commit, and the placeholder is in it. So this has been broken since the file was created — unless the live site is being served from somewhere other than this repository, with the real address filled in there. **Confirm this before anything else.** Submit a test lead on the live site today and check whether it lands in GoHighLevel. If it does, the live version differs from this repo, and you have a second problem: your repository is not the source of truth for your live site.

**Other systems checked:** no Zapier, no HubSpot, no Salesforce, no Supabase, no Formspree, no Netlify Forms, no `mailto:`, no email service, no database. GoHighLevel via webhook is the only integration attempted anywhere in the code.

### The file that handles submission

**File path: `/home/user/commercial-advantage-funnel/index.html`.** Two parts matter. First, the form itself — lines 935–966, verbatim:

```html
        <form class="lead-form" id="lead-form" onsubmit="submitForm(event)">
          <div class="form-row">
            <div class="fg"><label>First Name *</label><input type="text" name="firstName" placeholder="Jane" required/></div>
            <div class="fg"><label>Last Name *</label><input type="text" name="lastName" placeholder="Doe" required/></div>
          </div>
          <div class="fg"><label>Email Address *</label><input type="email" name="email" placeholder="jane@email.com" required/></div>
          <div class="fg"><label>Phone Number *</label><input type="tel" name="phone" placeholder="(214) 555-0100" required/></div>
          <div class="fg"><label>Street Address *</label><input type="text" name="address" placeholder="1234 Preston Rd" required/></div>
          <div class="form-row">
            <div class="fg"><label>City *</label><input type="text" name="city" placeholder="Frisco" required/></div>
            <div class="fg"><label>Zip Code *</label><input type="text" name="zip" placeholder="75034" required maxlength="10"/></div>
          </div>
          <div class="fg"><label>State</label>
            <select name="state"><option value="TX">Texas</option><option value="OK">Oklahoma</option><option value="Other">Other</option></select>
          </div>
          <div class="fg"><label>How did you hear about us?</label>
            <select name="sourceChannel">
              <option value="Social Media">Social Media</option>
              <option value="Search">Google / Search</option>
              <option value="Referral">Friend / Referral</option>
              <option value="Ad">Online Ad</option>
              <option value="Other">Other</option>
            </select>
          </div>
          <input type="hidden" name="selectedPlan" id="h-plan" value="Advanced"/>
          <input type="hidden" name="planPrice" id="h-price" value="199"/>
          <input type="hidden" name="funnelSource" value="Funnel-2-Credit-Math"/>
          <input type="hidden" name="funnelStage" value="Conversion"/>

          <button type="submit" class="submit-btn" id="submit-btn">Activate My Credit →</button>
          <p class="form-note">Not insurance. Month-to-month, cancel anytime. We respect your privacy and never sell your information.</p>
        </form>
```

And the submission handler — lines 1038–1057, verbatim:

```javascript
async function submitForm(e){
  e.preventDefault();
  const btn = document.getElementById('submit-btn');
  btn.disabled=true; btn.textContent='Submitting...';
  const f = e.target;
  const payload = {
    firstName:f.firstName.value, lastName:f.lastName.value,
    email:f.email.value, phone:f.phone.value,
    address:f.address.value, city:f.city.value, state:f.state.value, zip:f.zip.value,
    sourceChannel:f.sourceChannel.value,
    selectedPlan:f.selectedPlan.value, planPrice:f.planPrice.value,
    funnelSource:f.funnelSource.value, funnelStage:'Conversion',
    tags:['Funnel-2 | Credit Interest','Advantage Lead',f.selectedPlan.value+' Plan'],
    timestamp:new Date().toISOString()
  };
  try{ await fetch(GHL_WEBHOOK_URL,{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify(payload),mode:'no-cors'}); }
  catch(err){ console.warn('GHL:',err.message); }
  document.getElementById('lead-form').style.display='none';
  document.getElementById('success-box').style.display='block';
}
```

### Every field currently captured

**Nine fields the visitor fills in:**

| # | Field name | Label shown | Type | Required? |
| --- | --- | --- | --- | --- |
| 1 | `firstName` | First Name | Text | ✅ Yes |
| 2 | `lastName` | Last Name | Text | ✅ Yes |
| 3 | `email` | Email Address | Email | ✅ Yes |
| 4 | `phone` | Phone Number | Telephone | ✅ Yes |
| 5 | `address` | Street Address | Text | ✅ Yes |
| 6 | `city` | City | Text | ✅ Yes |
| 7 | `zip` | Zip Code | Text (max 10 chars) | ✅ Yes |
| 8 | `state` | State | Dropdown: Texas / Oklahoma / Other | ❌ No (defaults to `TX`) |
| 9 | `sourceChannel` | How did you hear about us? | Dropdown: Social Media / Google-Search / Friend-Referral / Online Ad / Other | ❌ No (defaults to `Social Media`) |

**Four hidden fields** the visitor never sees, added automatically:

| # | Field name | Value | Purpose |
| --- | --- | --- | --- |
| 10 | `selectedPlan` | `Essential`, `Advanced`, or `Elite` — set when a plan card is clicked | Which plan they chose |
| 11 | `planPrice` | `119`, `199`, or `299` | The price of that plan |
| 12 | `funnelSource` | `Funnel-2-Credit-Math` (fixed) | **Which funnel the lead came from** |
| 13 | `funnelStage` | `Conversion` (fixed) | Where in the funnel they converted |

**Two extra values added by the code at submit time**, which are not form fields:

| # | Name | Value |
| --- | --- | --- |
| 14 | `timestamp` | The exact submission time, in ISO format |
| 15 | `tags` | Three CRM tags: `Funnel-2 \| Credit Interest`, `Advantage Lead`, and `<Plan> Plan` |

**Field 12 is the one to pay attention to.** `funnelSource` is how GoHighLevel tells your funnels apart. It is a fixed, typed-in value — so **when you copy this page for the commercial funnel, you must change it** (to something like `Funnel-3-Commercial`) along with the `tags` on line 1050. Forget this, and every commercial lead arrives in your CRM labelled as a Mr. Restore residential lead. Your reporting silently merges the two funnels and you will not be able to tell which one is working. This is the single easiest mistake to make in this whole project, and the hardest to notice afterward.

Also note: the `state` dropdown offers only **Texas, Oklahoma, and Other**, and defaults to Texas without the visitor choosing. A commercial funnel with a different service footprint needs this list revisited.

### Environment variables involved — names only

**None. There are zero environment variables in this project.**

I searched for every standard form (`process.env`, `import.meta.env`, `NEXT_PUBLIC_*`, `VITE_*`) and for `.env` files. There are none, and there is no `.env` file in the repository or in its git history. There is nothing for me to redact, because there is nothing there.

This is worth understanding rather than glossing over. Environment variables are the standard way to keep a secret address or key **out** of your code. Because this project has none, the GoHighLevel webhook address is destined to sit **in plain text on line 979**, visible to anyone who views the page's source in their browser. That is the normal trade-off for a static page with no server, and for a GoHighLevel inbound webhook it is a widely accepted one — the address only accepts incoming leads. But you should know it is public, and **you should never put anything genuinely secret** (an API key, a password, an access token) into this file. If you ever need to, the project would need a server-side piece added, which is a real change in architecture.

---

## 6. Tracking

**Direct answer: there is no tracking installed. None. Zero analytics, zero pixels, zero conversion events.**

I searched the entire file for every common tracking system. Every single one is absent:

| Tracking system | What I searched for | Found? |
| --- | --- | --- |
| Google Analytics 4 | `gtag`, `G-XXXXXXX`, `google-analytics.com` | ❌ Absent |
| Google Tag Manager | `GTM-`, `googletagmanager.com`, `dataLayer` | ❌ Absent |
| Google Ads conversion | `AW-`, conversion snippet | ❌ Absent |
| Meta / Facebook Pixel | `fbq`, `connect.facebook.net` | ❌ Absent |
| TikTok Pixel | `ttq`, `tiktok` | ❌ Absent |
| LinkedIn Insight Tag | `_linkedin`, `linkedin` | ❌ Absent |
| Snap Pixel | `snaptr`, `snap` | ❌ Absent |
| Call tracking (CallRail, CTM) | `callrail`, `calltrackingmetrics` | ❌ Absent |
| Hotjar / Microsoft Clarity | `hotjar`, `clarity` | ❌ Absent |
| Segment | `segment`, `analytics.js` | ❌ Absent |

There is **no** `<script>` tag anywhere in the file except the single inline block at lines 978–1058, which contains only the page's own functionality (panel switching, calculator, FAQ toggle, form submission). There is no `<noscript>` pixel fallback either.

**For each: where it's installed and what conversion events fire.** There is nothing to list. **No conversion event fires anywhere on this page** — not on plan selection, not on panel advance, not on form submission. The `submitForm` function (lines 1038–1057) does not call any tracking function.

### What this means for you, bluntly

**You currently have no idea how this funnel is performing, and you cannot run paid traffic to it effectively.**

Specifically, right now you cannot answer:

- How many people visit the funnel?
- How many get past panel 1 to the calculator? How many reach the form?
- Where exactly do people drop out?
- Which plan gets picked most?
- Which ad, campaign, or channel produced a lead?
- What is your cost per lead?

And critically: **Google Ads and Meta cannot optimize toward conversions they are never told about.** If you are paying for traffic to this page, the ad platforms are flying blind — they cannot learn who converts, so they cannot find more people like them. You are very likely paying more per lead than you need to.

There is a structural obstacle too, and it is important you understand it before someone quotes you on "just add GA4." Because all three funnel steps live at **one unchanging web address** (see section 2), standard analytics will record **one single pageview** for the entire funnel. Out of the box, GA4 cannot see the step-by-step progression at all. Getting useful funnel data requires **custom events fired from the code** at each step — inside `goTo()` (line 986), inside `selectPlan()` (line 1006), and inside `submitForm()` (line 1039). That is a small developer task, not a copy-paste of a tracking snippet.

**The opportunity in this:** you are about to build a third funnel. Adding tracking to a template *before* you duplicate it is far cheaper than retrofitting it into three separate copies afterward. **Do the tracking work now, on the existing page, then copy.** This is the highest-value item in this entire audit, and it is reflected in the checklist in section 8.

---

## 7. Reusable assets

**Direct answer: there is almost nothing to reuse, because the repository contains no asset files whatsoever.**

The repository holds exactly one file, `index.html`. There are no image files, no logo files, no font files, no video files, and no icon library files. Here is the full inventory:

### Images

**None. Zero image files, and zero image tags.** There is not a single `<img>` element in the page, and no CSS `background-image`. Every visual on the page is built from colored boxes, text, and inline vector icons.

For a commercial funnel this is a genuine gap. Commercial buyers — property managers, facilities directors — generally expect to see the actual buildings, equipment, and crews. **You will need to source commercial photography, and there is none here to start from.**

### Logos

**None as files.** The logo is **text**, not an image — line 462:

```html
<div class="nav-logo">Mr. Restore <span>Advantage</span></div>
```

Styled so that "Mr. Restore" is white and "Advantage" is royal blue. There is no image logo, no SVG logo file, and **no favicon** (the small icon in the browser tab) — so the live site shows a blank or generic tab icon.

The upside: because it is text, re-branding the header for the commercial funnel is a one-line edit. The downside: it is almost certainly **not** your real brand logo, so it will need replacing eventually — on both funnels.

### Video embeds — and the Vimeo question

**There is no Vimeo video. There is no Vimeo video ID.** I searched the entire file and git history for `vimeo`, `youtube`, `youtu.be`, `<iframe>`, and `player.` — **not one match.** No third-party video platform is used anywhere.

What actually exists is a **self-hosted HTML5 video** at lines 552–570. The relevant part:

```html
      <div class="video-wrap">
        <video controls preload="metadata">
          <source src="Funnel_Video.mp4" type="video/mp4"/>
          Your browser does not support HTML5 video.
        </video>
```

**And that file is not in the repository.** `src="Funnel_Video.mp4"` is a relative path — it tells the browser "look for a file named `Funnel_Video.mp4` in the same folder as this page." No such file exists here. I confirmed it is absent from the working directory and from every commit in the git history.

So unless the file was uploaded directly to the host outside of git, **the video is broken on the live site right now.** Visitors see an empty black player box with controls that do nothing, sitting directly beneath the headline "This Is the Moment Your Credit Exists For." That is a conspicuous failure in the emotional centerpiece of your awareness panel.

Note also `preload="metadata"` — the browser tries to fetch just enough of the file to know its length. It will fail immediately, so there is no loading delay, just a permanently empty box.

**Reusable for the commercial funnel:** the video *section* — its layout, heading, caption bar, and styling (CSS at lines 173–186) — is well-built and fully reusable. **The video content itself is not**, both because it does not exist and because a residential catastrophe video would be the wrong content for a commercial audience anyway.

### Icon set

**This is the one genuinely reusable asset, and it is good.**

There are **15 inline SVG icons** — hand-embedded vector graphics, drawn with code rather than loaded as image files. They appear to be from the **Feather Icons / Lucide** family, based on their consistent construction (`24×24` viewBox, `stroke-width="1.5"`, `stroke-linecap="round"`, no fill).

| Icon | Where used | Line(s) |
| --- | --- | --- |
| Credit card | "Credit That Accumulates"; surplus credit block | 519, 678 |
| Thermometer | "Thermal Imaging Inspections" | 526 |
| Lightning bolt | "Priority Emergency Response"; "Priority When It Counts" | 533, 597 |
| Calendar | "Month-to-Month Flexibility" | 540 |
| Padlock | "Prevention First, Every Time" | 579 |
| Dollar sign | "Your Money Doesn't Disappear"; surplus block | 585, 678 |
| Trophy | "Backed by 60 Years of Expertise" | 591 |
| House | Portability block (×2, shown twice) | 651 |
| Arrow-right | Portability and surplus blocks | 651, 678 |
| Check-circle | Form success message | 969 |

**Why this matters:** because these icons are drawn in code, they inherit the brand colors automatically (`stroke="currentColor"`) and stay perfectly sharp on any screen. They cost nothing to load. **All 15 copy across to a commercial funnel unchanged**, and if you need more, the free Feather/Lucide libraries have hundreds in the identical style.

### Summary — what actually carries over

| Asset | Reusable? | Notes |
| --- | --- | --- |
| 15 inline SVG icons | ✅ **Yes, fully** | Copy as-is; matching icons freely available |
| Complete CSS design system (448 lines) | ✅ **Yes, fully** | Colors, buttons, cards, grids, FAQ accordion, responsive rules |
| All JavaScript (panels, calculator, FAQ, form) | ✅ **Yes, fully** | Entirely generic; works unchanged |
| Page structure / layout of all 3 panels | ✅ **Yes, fully** | Copy the skeleton, replace the words |
| Video section layout & styling | ✅ Yes | The wrapper is reusable |
| Text logo | ⚠️ Partly | One-line edit; not a real brand logo |
| Photography / images | ❌ **None exist** | Must source commercial imagery |
| Video file | ❌ **Missing entirely** | Broken on the existing funnel too |
| Favicon | ❌ **None exists** | Should add for both funnels |
| Testimonials | ❌ **Not reusable** | All residential; need commercial ones |

---

## 8. Adding `commercial.takeadvantage.app` — the checklist

This is written so a non-developer can follow it or hand it to someone else. **Do the phases in order.** Phase 0 is not optional — skipping it is how people accidentally break a funnel that is currently earning money.

### Phase 0 — Find out what you actually have (do this first, before touching anything)

1. **Find out where the existing site is hosted.** Log in to your accounts and look for a project connected to the `tyler823/commercial-advantage-funnel` GitHub repository. Check, in rough order of likelihood: **Vercel**, **Netlify**, **Cloudflare Pages**, **GitHub Pages** (in the repo's own Settings → Pages), then Amazon S3/CloudFront or a traditional web host. **The repository contains no clue about this — you must find it in a dashboard.** Write down what you find.
2. **Find out where DNS for `takeadvantage.app` is managed.** This is your domain registrar or DNS provider — GoDaddy, Namecheap, Cloudflare, Google Domains, etc. You need login access to add a subdomain. Write down which one.
3. **Confirm whether the live site matches this repository.** Open `takeadvantage.app` and `mrrestore.takeadvantage.app`, right-click and choose "View Page Source," and search the source for `YOUR_GHL_WEBHOOK_URL_HERE`. **If you find it, the live form is dead** (see step 6). If you find a real web address instead, the live site is *not* being served from this repository — which is a separate and serious problem, because it means this repo is not your source of truth. Resolve that before continuing.
4. **Submit a test lead on the live site** using your own name and phone number. Then check GoHighLevel. Did it arrive? **Write down yes or no.** This single test tells you more than anything else in this audit.
5. **Find out where the second funnel (`mrrestore.takeadvantage.app`) lives.** It is not in this repository. Look for another GitHub repo, another hosting project, or a page built inside GoHighLevel itself. You need to know this to keep three funnels straight.

### Phase 1 — Fix what is already broken (before duplicating it)

Do not copy a broken page. Every defect you leave in place now becomes two defects.

6. **Put the real GoHighLevel webhook address into the code.** In GoHighLevel, create an inbound webhook (Automation → Workflows → new workflow → "Inbound Webhook" trigger) and copy the address it gives you. Then in `index.html`, replace the placeholder on **line 979** so it reads `const GHL_WEBHOOK_URL = 'https://the-real-address-goes-here';`. **Then submit a test lead and confirm it arrives in GoHighLevel.** Do not skip the confirmation.
7. **Fix the missing video.** Either upload the `Funnel_Video.mp4` file into the repository next to `index.html`, or — better — upload the video to Vimeo or YouTube and replace the video block at lines 558–562 with their embed code. Hosting video on a marketing page yourself is slow and expensive; a video platform is the normal choice. **If you have no video, delete the whole video section (lines 552–570) rather than shipping an empty black box.**
8. **Install tracking now, on the existing page, before you copy it.** Add GA4 and/or Google Tag Manager, plus a Meta pixel and a Google Ads conversion tag if you run those channels. Critically, ask whoever installs it to **fire custom events** from inside the three functions `goTo()` (line 986), `selectPlan()` (line 1006), and `submitForm()` (line 1038) — because the funnel's three steps all share one web address, standard analytics will otherwise see only a single pageview and tell you nothing. This is a small task for a developer and it is the highest-value item on this list. **Doing it before you duplicate saves doing it three times.**
9. **Add a favicon, a meta description, and social-sharing tags** to `index.html`. Small effort, and it stops your paid links from looking broken when shared or previewed.

### Phase 2 — Build the commercial funnel

10. **Decide the commercial offer before writing any code.** You need: plan names, monthly prices, what each plan includes, and the credit mechanics. **Do not assume $119/$199/$299 carries over** — commercial properties are a different risk and a different budget. Everything downstream depends on these numbers, so settle them first.
11. **Write the commercial marketing copy.** You need a new headline, a new hero paragraph, commercial-appropriate benefit cards, **new FAQ answers**, and — most importantly — **commercial testimonials from property managers or facilities directors.** The three testimonials on the existing page are all residential homeowners and cannot be reused. **Collecting these usually takes longer than building the page, so start now.**
12. **Create the new page file.** Make a folder named `commercial` in the repository root and copy `index.html` into it, so you have `commercial/index.html`. Leave the original `index.html` completely untouched. *(Your hosting platform may want a different arrangement — confirm against step 1 before committing to this layout.)*
13. **In `commercial/index.html`, replace the content.** Working from the copy: update the page `<title>`, the header logo text, all headlines and body copy, the three plan cards, the FAQ items, and the testimonials. **Change the prices in all of the places listed in the table in section 3 — there are more than a dozen — and recalculate every derived total by hand** ($2,388, $4,776, $3,582, $1,428, $3,588, $597, $1,194 are all pre-computed text that will be wrong if the price changes).
14. **⚠️ Change the funnel identifiers. Do not skip this.** In `commercial/index.html`, change the hidden field on **line 961** from `Funnel-2-Credit-Math` to something like `Funnel-3-Commercial`, and change the `tags` list on **line 1050** from `'Funnel-2 | Credit Interest'` to a commercial equivalent. **If you forget, every commercial lead will arrive in GoHighLevel labelled as a residential Mr. Restore lead, your two funnels will be indistinguishable in all your reporting, and you will not notice until you try to compare their performance.** This is the easiest mistake to make in this entire project.
15. **Review the state dropdown** on line 948. It currently offers only Texas, Oklahoma, and Other. If your commercial service area differs, update it.
16. **Consider the commercial form fields.** Business leads usually need **Company Name**, **Number of Properties/Locations**, **Property Type**, and **Job Title** — none of which exist on the residential form. Add the fields to the form, add them to the `payload` in `submitForm` (lines 1043–1052), and add matching fields in GoHighLevel to receive them.
17. **Set up commercial tracking.** Copy the tracking from step 8 into the new page, but make sure the conversion events are **labelled distinctly** so commercial and residential conversions do not merge in GA4 or Google Ads.

### Phase 3 — Point the subdomain at it

18. **Add the site in your hosting dashboard.** In whichever platform you identified in step 1, add `commercial.takeadvantage.app` as a domain and point it at the `commercial/` folder of this repository. On Vercel, Netlify, and Cloudflare Pages this is a few clicks under Domains/Settings — **no code file needed.** Only if the platform explicitly asks for one do you create `vercel.json` or `netlify.toml`.
19. **Add the DNS record.** In the DNS provider from step 2, create a record for the `commercial` subdomain. **Your hosting platform will tell you the exact record to create — always use their instructions rather than a guess.** Typically it is a `CNAME` record with name `commercial` pointing at a hostname the platform gives you.
20. **Wait for DNS to take effect.** Usually a few minutes, occasionally up to a few hours. The hosting dashboard will show the domain as verified or active when it is ready.
21. **Confirm the security certificate.** Visit `https://commercial.takeadvantage.app` and check for the padlock in the browser bar. Modern platforms issue this automatically; if it does not appear within an hour, check the dashboard for a domain error.

### Phase 4 — Test before you spend money on traffic

22. **Test on a real phone**, not just a desktop browser. The page has only one responsive breakpoint (900px) and **no tablet-specific handling.** Check that all three panels, the plan cards, and the form work on an actual phone.
23. **Submit a real test lead through the commercial funnel** and confirm in GoHighLevel that it arrives **and is tagged as commercial, not residential.** This verifies step 14 actually worked.
24. **Open every FAQ item on a phone** and confirm no answer is cut off mid-sentence. There is a known bug here — see section 9, item 6.
25. **Confirm tracking fires**, using Google Tag Assistant or GA4's realtime report. Walk the whole funnel and watch the events appear.
26. **Check that the residential funnel still works.** You changed `index.html` in Phase 1 — re-test its form and video before you consider this finished.
27. **Write a README.md** recording where the site is hosted, where DNS is managed, which folder serves which subdomain, and where the GoHighLevel webhook comes from. **Right now this knowledge exists only in one person's memory.** Ten minutes here saves a very bad afternoon later.

---

## 9. Gotchas

Blunt, worst first.

### 1. The lead form is dead, and it lies to the visitor about it

Already covered in section 5, but it belongs at the top of this list because it is the most damaging thing in the repository. The webhook address on line 979 is still the placeholder `YOUR_GHL_WEBHOOK_URL_HERE`. Every submission goes nowhere.

What makes this worse than a plain bug is that **the failure is engineered to be invisible.** `mode:'no-cors'` means the code cannot see whether the send worked; the `try/catch` hides the error in a developer console nobody opens; and the green "Your Credit Is Activating" message displays unconditionally. A visitor hands over their name, email, phone and home address, is told a specialist will call within 24 hours, and no record of them exists anywhere.

**Fix line 979 and send a test lead before you build anything else.** And do not replicate this pattern into the commercial funnel — the new form should at minimum log a failure somewhere you will actually see.

### 2. The video is missing, in the most visible spot on the page

Line 560 asks for `Funnel_Video.mp4`. That file is not in the repository or in any commit. Visitors get an empty black box directly under the headline "This Is the Moment Your Credit Exists For" — a dead element at the emotional peak of your awareness panel. Either supply the file, switch to a Vimeo/YouTube embed, or delete the section. **An empty player is worse than no video section at all.**

For the record: the audit brief asked for the Vimeo video ID. **There is no Vimeo embed and no Vimeo ID anywhere in this project.** If a Vimeo video exists, it lives on the other funnel, which is not in this repository.

### 3. Copy the page without changing `funnelSource` and your CRM reporting quietly merges

`funnelSource` (line 961) and the `tags` array (line 1050) are hardcoded to `Funnel-2-Credit-Math` and `Funnel-2 | Credit Interest`. Copy the file and forget to change them, and every commercial lead is labelled residential.

**Why this one is nasty: nothing breaks.** Leads keep arriving. The forms work. No error appears. You simply lose the ability to tell your funnels apart — and you find out weeks later when you try to compare cost-per-lead between residential and commercial and discover the data was never separated. **Change these two lines the moment you create the copy, before you change anything else.**

### 4. Pricing is typed in more than a dozen places, and the code value can drift from the displayed value

`199` appears **16 times** in the file. But the real trap is inside each plan card, where the price appears **twice in two independent forms**:

```html
<div class="plan featured" onclick="selectPlan('Advanced',199,'...')">   <!-- what the CODE sends -->
  <div class="plan-price"><sup>$</sup>199</div>                          <!-- what the VISITOR sees -->
```

Nothing keeps these two in sync. Update the visible text and forget the `onclick`, and **your page will advertise one price while sending a different one to your CRM.** That is a billing dispute with a paying customer, caused by a one-character oversight. Whenever you touch a price, change both, then click the plan and check what lands in GoHighLevel.

### 5. Every dollar total is hand-calculated text and will silently go stale

`$2,388`, `$4,776`, `$3,582`, `$1,428`, `$3,588`, `$597`, `$1,194` — none of these are computed. They are typed in as text, scattered across the hero, the benefit cards, a testimonial quote, the two example scenarios, the calculator defaults, and the "How Credit Works" steps.

Change the price of the Advanced plan and **every one of those numbers becomes wrong**, including the number inside Diane L.'s testimonial quote on line 627 (`"at $199/mo I'm building nearly $2,400 a year"`) — a place nobody thinks to look. The visible bar widths in the hero (`style="width:52%"`, line 493) are hardcoded too and will not adjust.

The result is a pricing page that contradicts itself. On a page whose entire argument is "trust our math," self-contradicting math is uniquely destructive.

### 6. FAQ answers get cut off mid-sentence on mobile — this is a live bug

Line 342 sets the height of an opened FAQ answer:

```css
.faq-item.open .faq-a{max-height:220px;padding:0 0 20px}
```

220 pixels is a hard ceiling. At the FAQ's 14px font and 1.8 line spacing, that is about **8 lines of text.** Your two longest answers — "Can I take my credit with me if I move?" and "What happens if my credit is more than my deductible?" — run over 100 words each. On a phone, 100+ words wraps to roughly **16 lines, about 400 pixels.** Everything past line 8 is simply invisible, with no scrollbar and no indication anything is missing.

So on mobile, the answer to *"what happens if my credit is more than my deductible?"* — one of the strongest selling points on the entire page — **breaks off in the middle.** Verify this on a real phone; then whoever fixes it should stop using a fixed `max-height`. And be aware: writing longer commercial FAQ answers will make this worse, not better.

### 7. There is no tracking at all, so you are running blind

Covered in section 6. No GA4, no GTM, no Meta pixel, no Google Ads tag, no call tracking. You cannot measure visits, drop-off, or cost per lead, and **the ad platforms cannot optimize toward conversions you never report to them.** If you are buying traffic to this page today, you are very likely overpaying.

### 8. All three funnel steps share one web address, which breaks more than analytics

The panel-switching design (line 986) never changes the URL. Consequences, all real:

- **Analytics sees one pageview** for the whole funnel. Step-by-step tracking requires custom code, not a pasted snippet.
- **The browser back button exits your site** instead of returning to the previous step. Visitors who press it are gone.
- **You cannot link straight to the form** — no email or ad can drop someone at the pricing or signup step.
- **There is no thank-you page.** Success is an in-place swap of one `<div>` for another (lines 1055–1056). This matters commercially: **Google Ads and Meta conversion tracking most commonly work by detecting a visit to a confirmation URL, and there is no such URL here.** Conversion tracking must be done with code-fired events instead.
- **You cannot retarget by funnel stage** — you cannot build an audience of "people who reached the pricing page but did not convert," which is normally among the highest-return retargeting segments available.

### 9. Two statements about cancellation directly contradict each other

Line 665, in the relocation scenario, presents this as a benefit:

> `Credit lost at cancellation` — **`$0`** *(styled in green, as good news)*

Line 873, in the FAQ, says the opposite:

> "Credit resets to **$0** upon cancellation."

Read plainly by a customer, the first says *you lose nothing when you cancel* and the second says *you lose everything when you cancel*. Charitably, the scenario row means "nothing is lost **because** you are relocating rather than cancelling" — but that is not what the words say, and it sits inside a table of dollar figures where every other row is literal.

**This is a claims and trust problem, not a typo.** It is the kind of contradiction a disgruntled customer's lawyer reads aloud. Get the language settled before it is duplicated onto a third funnel — and note that commercial buyers read terms far more carefully than homeowners do.

### 10. Substantial financial claims sit behind a nearly invisible disclaimer

The page makes strong, specific, unsourced claims: "100% of your monthly payment accumulates as restoration credit," "no cap on credit accumulation," "$12,514 average water damage claim," "4.9 Stars · 1,000+ Reviews," "60-minute average arrival DFW," "6-Time Best of Denton County Winner."

The "not insurance" disclaimer exists — but look at how it is styled (line 436):

```css
.form-note{font-size:10px;color:rgba(143,168,196,.4);text-align:center;margin-top:8px;line-height:1.6}
```

**10px text at 40% opacity of an already-muted grey, on a dark background.** That is close to unreadable, and almost certainly fails accessibility contrast standards. For a product that accumulates customer money and offsets insurance deductibles — while explicitly disclaiming that it is insurance — burying that disclaimer in near-invisible type is a regulatory risk, not a design choice. **Have someone qualified review this before you replicate the pattern.** Commercial contracts raise the stakes.

Separately: the `4.9 / 5 · 1,000+ reviews` figure and the `★★★★★` stars are typed-in text, not fed from any review platform. They will drift out of date and nothing will warn you.

### 11. The form has no spam protection whatsoever

There is no honeypot field, no CAPTCHA, no rate limiting, and no server-side validation — because there is no server. Validation is limited to HTML5 `required` and `type="email"`, which bots ignore entirely. The `zip` field caps at 10 characters but accepts any characters at all.

A publicly posted webhook with no protection **will** collect bot submissions. Plan to filter inside GoHighLevel, or add a honeypot field. This gets worse with three funnels, not better.

### 12. The font comes from an unusual third-party host, and the fallback does not work

Lines 7–8 load `Open Sauce One` from `fonts.cdnfonts.com` — not Google Fonts, which is the standard, heavily-mirrored option. This is **the only external dependency in the project**, so it is also the only thing that can fail from outside.

The fallback chain is `'Open Sauce One','Nunito',sans-serif` — but **Nunito is never loaded either**, so if the CDN is slow, blocked, or shut down, the page drops all the way to the browser's default sans-serif. It will still be readable, but noticeably off-brand. There is also no `font-display` setting, so text may briefly render invisible while the font loads on a slow connection.

### 13. Form labels are not connected to their inputs (accessibility)

Every field is written like this:

```html
<div class="fg"><label>First Name *</label><input type="text" name="firstName" .../></div>
```

The `<label>` has no `for` attribute and does not wrap the `<input>`, so **nothing tells a screen reader that this label describes that field.** A blind visitor tabbing through hears an unlabelled text box. The FAQ buttons also lack `aria-expanded`, so their open/closed state is not announced, and the icons have no `aria-hidden`.

These are small fixes, but note that **ADA-related web accessibility complaints are a real and active category of legal exposure**, and business-to-business buyers are more likely than homeowners to have procurement standards that ask about it. Fix it in the template before you have three copies.

### 14. The credit calculator does not actually select a plan

`updateCalc` (line 996) updates the displayed numbers when a tab is clicked, but it never touches the `plan` variable, and its `name` parameter is **accepted and then never used** — a strong sign the function was half-finished. So a visitor can click the "$299 Elite" tab, study the Elite figures, and then still have to find and click the Elite plan card lower down for the choice to register. It is not broken, but it is a confusing seam in your highest-intent moment, and the unused parameter suggests someone intended to wire it up and stopped.

### 15. No README, one commit, and the deployment method exists only in someone's memory

There is a single commit, no README, no documentation, and no hosting config in the repository. Nobody reading this repo can tell where the site is hosted, how it deploys, which subdomain serves which content, or where the GoHighLevel webhook came from.

**Right now, one person knows how this site goes live, and it is not written down anywhere.** Adding a third funnel makes that worse — three funnels, three deployment paths, zero documentation. Step 27 of the checklist costs ten minutes and is the cheapest risk reduction available to you.

### 16. Copy-paste means every future change is done two or three times

Section 2 recommends copy-paste as the right call at three funnels, and I stand by that. But be clear-eyed about the bill: you will have **two complete copies of the same 448 lines of CSS and 80 lines of JavaScript.** Change a button color, fix the FAQ height bug from item 6, add a tracking event, or adjust the mobile breakpoint, and you do it **in every copy** — or you do it in one and the others silently keep the bug. That silent divergence is the normal outcome, not the exception.

Mitigate it by **doing the Phase 1 fixes before you duplicate**, and set yourself a real threshold: **at four funnels, stop and restructure.** Do not let this drift to five.

### 17. Small stuff, listed for completeness

- **No favicon**, so the browser tab shows a blank icon on all funnels.
- **No meta description, no Open Graph tags, no Twitter card, no canonical URL.** Shared links — including paid social — will show no preview image and no description.
- **Only one responsive breakpoint** (900px, line 443). No tablet handling, no small-phone handling. Test on real devices.
- **Three colors bypass the palette variables** — `#4ade80` (green, lines 207/211), `#f5c842` (gold stars, lines 162/166), `#ff7070` (line 78). They will not update in a rebrand, leaving stray wrong-colored elements.
- **19 different font sizes and 94 hand-typed spacing values**, with no spacing scale. There is no single dial for making the commercial funnel feel roomier or tighter.
- **`buildAccGrid` (line 1019) schedules 12 `setTimeout` animations with no cleanup**, so bouncing between panels stacks up stray timers. Harmless today, but sloppy.
- **The `state` dropdown offers only Texas, Oklahoma, and Other** (line 948) and silently defaults to Texas. Revisit for a commercial service footprint.
- **The repository name (`commercial-advantage-funnel`) does not match its contents** (the Mr. Restore funnel). Rename it, or note it prominently in the README, before it misleads someone.

---

## Bottom line

**Adding the third funnel is genuinely easy.** One new HTML file plus some dashboard configuration. Roughly 85% of the existing page — all the CSS, all the JavaScript, all 15 icons, the full three-panel structure — copies over untouched. The real effort is writing commercial copy, setting commercial pricing, and collecting commercial testimonials, and none of that is developer work.

**What should concern you is the funnel you already have.** Its lead form throws away every submission while showing the visitor a success message. Its video is a broken black box. It has no analytics of any kind, so you cannot tell how it performs or whether your ad spend is working. Those three things are broken **today**, independent of anything to do with a third funnel.

**So the sequence matters more than the work.** Fix the webhook, fix the video, and install tracking on the existing page **first** — then duplicate it. Do it in that order and you get three working funnels. Do it in the other order and you get three broken ones, plus the job of fixing the same bug three times.

And when you make the copy, change `funnelSource` on line 961. That is the one mistake that will not announce itself.
