---
status: emergent
scope: company
description: "TextYess voice evidence from 21 public sources"
last-reviewed: 2026-11-27
tags: [research, onboarding]
related: []
---

# TextYess, voice from public sources

Fetched 2026-11-27, 21 sources. The site is a Framer site rendered on the server, so every page was read from raw HTML with curl, Italian version first and English where it differs. The LinkedIn company page and the founders' posts were read through Exa search results, which return post text and dates. The scraper's branding format ran on two pages as a cross-check only. The press kit was downloaded and its files read. The narrative evidence file [[05-projects/complete-your-brain/01-research/2026-11-27-textyess-narrative.md]] did not exist when this file was written, so no ad copy from the Meta and LinkedIn ad libraries is in it. The Instagram account could not be read: the search returned no post from it.

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

### Logo
- The press kit README says: "Logo/   TextYess logo in purple (for light backgrounds) and white (for dark backgrounds), SVG and PNG." · said · https://framerusercontent.com/assets/wMCvLbxwTem6Ub0QWlgJashRmFs.zip · 2026-11-27 · curl download, README.txt read
- The wordmark in the kit file textyess-logo-purple.png (2157 x 574) is set in lowercase as two words with a visible gap, "text yess", in a heavy geometric sans where the letter e carries a diagonal cut; the SVG fill is the single value #503adc and the white SVG fills are "white" · observed · same zip, Logo/ folder · 2026-11-27 · image read and SVG source read
- The kit holds 9 entries: Logo/textyess-logo-white.svg, textyess-logo-white.png, textyess-logo-purple.png, textyess-logo-purple.svg, README.txt, and Photos/textyess-founders-16x9.jpg (1920 x 1080) and Photos/textyess-founders-riccardo-russo-edvaldo-gjonikaj.jpg (2400 x 1800); nothing in it names a palette, a typeface or a Pantone value · observed · same zip · 2026-11-27 · unzip -l, nothing run inside it
- The header logo on every page is an inline SVG with fill rgb(80, 58, 220), which is #503adc, so it has no file URL of its own; the file URLs the pages link are the favicon https://framerusercontent.com/images/HFWjNJC076zwPXD9BHE8AxY.png, the apple touch icon https://framerusercontent.com/images/inmyMyULOckWFmlUxEeNMcKFY2A.png and the share image https://framerusercontent.com/assets/kThBrEQYrxOIAfMQS4zkAEBgm5k.png · observed · https://www.textyess.com/it/ · 2026-11-27 · curl raw HTML head and scraper branding output
- The two founders' photo in the kit, 16 by 9: two men in a bright living room with a plant, one in a dark checked shirt laughing on an orange sofa, one in a black t-shirt seated on a chair, both smiling; the README says "Riccardo Russo (CEO) and Edvaldo Gjonikaj, co-founders of TextYess. Milan, 2026." · observed and said · same zip, Photos/ · 2026-11-27 · image read

### Colours
Counted in the page's own markup, because Framer writes the styles into the HTML and links no separate stylesheet. Each value counted once as hex and once as rgb(), added together, on the Italian home page https://www.textyess.com/it/ · 2026-11-27 · curl raw HTML, counted with grep.
- #120b69, a deep navy, 9 hex and 64 rgb(18, 11, 105), 73 uses on the home page (the English home page gives the same 73), the text colour of headings and body and the colour behind the dark sections; it is named in a design token, `--token-6410d475-7749-49aa-802b-8df39b295d32` · observed · https://www.textyess.com/it/ and https://www.textyess.com/ 
- #503adc, a violet, 7 hex and 45 rgb(80, 58, 220), 52 uses on the Italian home page (51 on the English one), the logo colour, the primary button fill and the link colour; it is named in a design token, `--token-a888adc2-3d05-4d6f-88b7-8dab97418795` · observed · same pages
- #dfd7fd, a pale lavender, 2 hex and 12 rgb(223, 215, 253), 14 uses on the home page and 4 hex on the customers page, the tint of cards and chips · observed · https://www.textyess.com/it/ and https://www.textyess.com/it/customers
- #f4f4f4, a light grey, 3 hex and 7 rgb(244, 244, 244), 10 uses, the page background that the scraper also returned · observed · https://www.textyess.com/it/
- #ffffff and white at 0.9 and 0.75 opacity (190 and 78 uses as rgba) are the text over the navy sections, and #000 appears 71 times as a default value · observed · https://www.textyess.com/it/
- #0099ff, 10 hex and 113 rgb(0, 153, 255), 123 uses, sits in the markup inside Framer's link style blocks (next to `--framer-link-text-decoration:underline`), which is the builder's own default link blue and no part of the brand; the scraper did not return it either · observed · https://www.textyess.com/it/
- Cross-check with the scraper's branding format, kept as returned, on the home page: primary #503ADC, secondary #120B69, accent #503ADC, background #F4F4F4, textPrimary #120B69, link #503ADC, border radius 10px, primary button fill #503ADC with text #FEFEFE and radius 8px, confidence overall 0.97. On https://www.textyess.com/it/pricing: the same six colours, primary button radius 6px, secondary button #FFFFFF with border #503ADC, confidence overall 0.825 · observed · scraper output · 2026-11-27 · firecrawl_scrape formats branding, waitFor 5000. The scraper agrees with the files on every colour it returned, and returns none that the files do not hold.
- The design system is the builder's own: the scraper reports framework "custom" and no component library, the brand colours are carried by named tokens and not by a public UI kit's defaults, and the site credit in the footer reads "design di @gianlucadottavio" · observed · https://www.textyess.com/it/about · 2026-11-27 · curl raw HTML

### Typefaces
- Headings in Manrope, weight 700, size 64px on the largest screens, 56px and 38px smaller, letter spacing -2.2px, line height 1.1; the style preset `framer-styles-preset-q2gmjp` for h1 sets `--framer-font-family:"Manrope"` and `--framer-font-weight:700` · observed · https://www.textyess.com/it/ · 2026-11-27 · curl raw HTML
- Body text in Inter; the page loads Inter at weights 400, 500, 600, 700 and 900 in 14 character subsets each (roman and italic), and loads Manrope at weights 400, 500, 600, 700 and 800 · observed · https://www.textyess.com/it/ · 2026-11-27 · the @font-face blocks in the raw HTML
- Weights used in inline styles on the home page: 600 in 38 places, 500 in 28, 400 in 24, 700 in 22, and 900 in 14 · observed · https://www.textyess.com/it/ · 2026-11-27 · counted with grep
- The page also loads Geist, Fragment Mono, Instrument Serif and Open Runde 400; where they are used was not found, and they sit most likely in the product mockups on the home page · observed · https://www.textyess.com/it/ · 2026-11-27 · @font-face and fonts.gstatic.com references in the raw HTML
- Cross-check, scraper: fonts Inter as body and Manrope as heading, h1 64px, h2 46px, body 15px · observed · scraper output on the two pages above

### Do and do not
- Light backgrounds take the purple logo and dark backgrounds take the white logo, by the kit README: "textyess-logo-purple ... for light backgrounds ... white (for dark backgrounds)" · said · the kit zip
- The English home page writes the brand name as "TextYess", with a capital Y, in running text; the logo itself is lowercase "text yess" · observed · https://www.textyess.com/ and the kit PNG · 2026-11-27

### Voice principles
- Second person singular in Italian, and second person in English: "Hai più idee che tempo per realizzarle." / "You have more ideas than time to send them." · said · https://www.textyess.com/it/ and https://www.textyess.com/ · 2026-11-27 · curl raw HTML
- Short sentences made of one verb and one object, many in a row: "Atlas propone un piano / Approvi o modifichi / Prepara e invia / Impara da cosa funziona" · said · https://www.textyess.com/it/ · 2026-11-27
- Concrete customer questions in quotation marks: "Dov'è il mio ordine?" "Avete la mia taglia?" "Posso fare il reso?" · said · https://www.textyess.com/it/founders · 2026-11-27
- A promise of control repeated in every section: "Non parte nulla finché non approvi." and "Nothing is sent until you approve." · said · https://www.textyess.com/it/ and https://www.textyess.com/ · 2026-11-27
- The agent speaks as "Atlas", a named person-like character: "Atlas sta pensando", "CHIEDI AD ATLAS" · said · https://www.textyess.com/it/ · 2026-11-27
- Numbers are given with the base they come from: "Cart reminders without a discount bring an order from 14.8% of delivered messages" · said · https://www.textyess.com/blog · post dated 2026-10-27 · curl raw HTML
- The company page and the founders end posts with the purple heart emoji and a thank you: "Thank you to our team, customers and investors. 💜" · said · https://www.linkedin.com/posts/textyess_weve-raised-4m-to-build-the-autonomous-activity-7512785689864753152-bU9K · post dated 2026-10-05 · Exa search
- Ilaria Carofiglio signs her posts with her own short name and a heart: "Buon Q4, 💜 Ila" · said · https://it.linkedin.com/posts/ilariacarofiglio_6-actionable-items-per-implementare-whatsapp-activity-7521115154768658432-tidM · post dated 2026-10-28 · Exa search
- Posts in Italian use bold unicode letters for the key sentence and arrows for lists: "Al Black Friday alzare lo sconto sembra la mossa più ovvia. Ma i brand che vendono di più su WhatsApp lavorano su altro" (the first clause set in bold unicode) · said · https://www.linkedin.com/posts/textyess_al-black-friday-%F0%9D%97%AE%F0%9D%97%B9%F0%9D%98%87%F0%9D%97%AE%F0%9D%97%BF%F0%9D%97%B2-%F0%9D%97%B9%F0%9D%97%BC-%F0%9D%98%80%F0%9D%97%B0%F0%9D%97%BC%F0%9D%97%BB%F0%9D%98%81%F0%9D%97%BC-activity-7518367456734724096-rzVV · post dated 2026-10-22 · Exa search
- The manifesto writes in the first person plural with a repeated "Crediamo che": "Crediamo che ogni azienda debba poter costruire relazioni reali con i propri clienti, a qualsiasi scala." · said · https://www.textyess.com/it/manifesto · 2026-11-27 · curl raw HTML
- Comparison posts name the competitor's billing in the headline and answer with one price: "Our price is on our site, with a team and Atlas. From €249, Meta's fees in." · said · https://www.textyess.com/blog · post dated 2026-10-30 · curl raw HTML

Not found: Checklist before publishing (ships finished), a brand book or a Pantone reference printed by the company.

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

### Main tagline and public phrase
- "Il CRM autonomo per brand ecommerce." with the line under it "Più fatturato dal CRM, meno lavoro manuale. Gli agenti AI lavorano al posto tuo su email, WhatsApp e sito, nel rispetto di strategia, regole e tono del tuo brand." · said · https://www.textyess.com/it/ · 2026-11-27 · curl raw HTML, h1 and the line under it
- "The Autonomous CRM for ecommerce brands." with "More CRM revenue. Less manual work. AI agents run your CRM across email, WhatsApp and your website - following your strategy, guardrails and brand voice." · said · https://www.textyess.com/ · 2026-11-27 · curl raw HTML
- The page title and share title are "TextYess · Il CRM autonomo per i brand ecommerce" (Italian) and "TextYess · The Autonomous CRM for eCommerce brands" · observed · og:title in the raw HTML of both home pages · 2026-11-27
- The footer line on every page: "Il CRM autonomo per gli ecommerce." / "The autonomous CRM for ecommerce." · said · https://www.textyess.com/it/ and https://www.textyess.com/ · 2026-11-27
- The LinkedIn company page About opens: "TextYess is the Autonomous CRM for eCommerce brands: a CRM, and the AI agents that run it." and closes "More CRM revenue. Less manual work." · said · https://linkedin.com/company/textyess · 2026-11-27 · Exa search result
- The about page headline: "Stiamo costruendo il CRM che lavora da solo." / "We're building the CRM that runs itself." · said · https://www.textyess.com/it/about and https://www.textyess.com/about · 2026-11-27
- The sticky banner on every page: "Abbiamo raccolto 4 milioni di euro per costruire il CRM autonomo per gli ecommerce." with "Leggi la storia →" · said · https://www.textyess.com/it/ · 2026-11-27

### Website headlines
| Page | Headline | Under the headline | Source |
|---|---|---|---|
| Home | Il CRM autonomo per brand ecommerce. | Più fatturato dal CRM, meno lavoro manuale. Gli agenti AI lavorano al posto tuo su email, WhatsApp e sito, nel rispetto di strategia, regole e tono del tuo brand. | https://www.textyess.com/it/ |
| Marketing | Tutto il marketing che non hai tempo di fare. | Parte dai tuoi ordini e dai tuoi clienti, scrive con la voce del tuo brand e invia su email e WhatsApp. | https://www.textyess.com/it/marketing |
| Customer care | Ogni cliente riceve risposta, anche alle 2 di notte. | Su WhatsApp, sul sito e al telefono, TextYess risponde alle domande, segue gli ordini e consiglia i prodotti. Quando serve una persona, la chat passa subito al tuo team. | https://www.textyess.com/it/customer-care |
| Founder | Un team CRM senza assumere. | Campagne e flow pianificati, scritti e inviati su email e WhatsApp. Tu controlli il piano dal telefono e dai l'ok. | https://www.textyess.com/it/founders |
| Clienti | Cosa ottengono i brand quando il CRM lavora per loro. | Come i brand ecommerce usano TextYess per campagne email e WhatsApp, flow e customer care, e i risultati che ottengono. | https://www.textyess.com/it/customers |
| Prezzi | Prezzi semplici e trasparenti, che crescono con te. | Un prezzo, tutto incluso: piattaforma, messaggi e costi Meta. Nessun costo nascosto. Effettua l'upgrade quando vuoi. | https://www.textyess.com/it/pricing |
| Chi siamo | Stiamo costruendo il CRM che lavora da solo. | Un CRM per i brand ecommerce, e gli agenti AI che fanno il lavoro. Lo usano più di 350 brand. | https://www.textyess.com/it/about |
| Manifesto | Il futuro del commercio è umano | Tecnologia che scala le relazioni, senza perdere l'umanità. | https://www.textyess.com/it/manifesto |
| Blog | TextYess Blog | Latest insights, product updates, and resources. | https://www.textyess.com/blog |
| Press release | TextYess raccoglie 4 milioni di euro per sviluppare un CRM autonomo per gli e-commerce, gestito da agenti AI | L'estensione del round seed, guidata da Italian Founders Fund, porta a oltre 7 milioni di euro il capitale raccolto dalla società. | https://www.textyess.com/it/news/textyess-raises-4-million |

All rows · said · fetched 2026-11-27 · curl raw HTML. The pages carry no careers headline other than "Costruisci con noi il prossimo CRM." with "Responsabilità vere dal primo giorno, in un team snello che rilascia in fretta." on the about page (said, https://www.textyess.com/it/about).
- Section headers of the home page, in order, each a small caps label and a sentence: "IL PROBLEMA / Hai più idee che tempo per realizzarle." · "COME FUNZIONA / Cosa inviare lo dicono i tuoi dati." · "PERSONALIZZATO, SU LARGA SCALA / Basta mandare la stessa email a tutti." · "DECIDI SEMPRE TU / Automatizza senza perdere il controllo." · "FUNZIONALITÀ / Il CRM che ti serve. E un team agente AI che lo gestisce." · "CASI D'USO / Marketing e assistenza con AI, nello stesso CRM." · "CASI D'USO / Pensato per chi lavora da solo, in team o per i clienti." · said · https://www.textyess.com/it/ · 2026-11-27
- The English home page uses the same order with changed wording: "THE PROBLEM / You have more ideas than time to send them." · "HOW IT WORKS / No more guessing what to send next." · "PERSONAL AT SCALE / Stop sending the same email to everyone." · "HUMAN IN THE LOOP / Easy to trust from the first send." · "FEATURES / The CRM you need, and the team agent to run it." · "USE CASES / Marketing and customer care, in one CRM." · "BUILT FOR / Whether you run one store alone or twenty for your clients." · said · https://www.textyess.com/ · 2026-11-27
- The FAQ answers are short and in the second person: "Quanto tempo mi porta via?" is answered "Tu controlli il piano e i messaggi. A segmenti, testi, grafica e programmazione pensa TextYess."; "E se un messaggio non mi piace?" is answered "Modificalo o saltalo prima che parta. Ogni tua modifica guida le bozze successive." · said · https://www.textyess.com/it/founders · 2026-11-27 · the accordion answers are in the raw HTML
- Where the company writes about itself: the about page (team grid with first names and roles, then "Perché esistiamo / Il commercio è nato dalla conversazione.", then funding, then careers) and the manifesto, signed "TextYess founders / Ric & Valdo" · said · https://www.textyess.com/it/about and https://www.textyess.com/it/manifesto · 2026-11-27
- The about page states: "€ 7M+ raccolti finora." and "18ª tra le 100 startup che crescono più velocemente nel Sud Europa secondo Sifted, 2026." · said · https://www.textyess.com/it/about · 2026-11-27

Not found: a tagline on the Instagram account (not readable), ad headlines (the narrative file is missing).

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

What they publish about, counted. The company page's posts from 2026-09-22 to 2026-11-19 are 18, read in one Exa result that lists the page's own feed; the founders' posts are the ones the three searches returned (Riccardo Russo 10, Edvaldo G. 10, Ilaria Carofiglio 8), so their counts are of what the search returned and no claim of completeness. The blog counts come from the blog index page, which lists the latest items of each of its categories. The grouping into three is ours; the counts are observed.

### P1, the problem the buyer lives with (observed)
- The home page opens its first section with the problem: "Parte sempre la solita newsletter, il flusso di recupero clienti resta da preparare e tutti ricevono di nuovo la stessa email." and four lines under "Oggi": "20 idee in calendario. Ne partono 5." "La stessa email a tutti i 50.000 contatti." "Tre brief e tre strumenti per ogni campagna." "I risultati in una dashboard, i messaggi in un'altra." · said · https://www.textyess.com/it/ · 2026-11-27
- The press release frames it the same way: "I software tradizionali forniscono gli strumenti, lasciando però sulle spalle dei team l'intero carico operativo" and "messaggi generici e poco efficaci come le classiche email di massa con codici sconto uguali per tutti" · said · https://www.textyess.com/it/news/textyess-raises-4-million · press release dated 2026-10-05
- On LinkedIn the problem appears in posts about the Black Friday window and about broadcast messaging: 2026-10-19 "Al Black Friday mancano sei settimane", 2026-10-22 "Al Black Friday alzare lo sconto sembra la mossa più ovvia", 2026-10-28 (Ilaria) "6 actionable items per implementare WhatsApp + AI durante questo BFCM", 2026-03-27 (Ilaria) "Sembra banale eppure parlo con tantissimi brand pronti a commettere gli stessi errori fatti con gli SMS (one size fit all)" · said · LinkedIn URLs as listed in Sources · Exa search
- Blog guides that sit under the problem: abandoned-cart recovery, list growth, click-to-WhatsApp ads, drip campaigns, chatbot comparisons, summer sales on WhatsApp, in English and in Italian · observed · https://www.textyess.com/blog and the sitemap noted in the company file · 2026-11-27
- Subtopics that recur, three, from these: 1.1 the same email goes to everyone (home, press release, Ilaria 2026-03-27); 1.2 more ideas than time, the work lands on the team (home, press release, the founders page "Le campagne che rimandi"); 1.3 Black Friday and Q4 timing, discount versus data (three LinkedIn posts 2026-10-19, 2026-10-22, 2026-10-28, the guide, blog templates of 2026-10-27) · observed

### P2, the offer and how it solves it (observed)
- The offer in one sentence on the site: "Atlas analizza ordini, clienti e risultati passati, poi ti propone cosa mandare, a chi e perché. Tu dai l'ok, il resto lo fa lui." · said · https://www.textyess.com/it/ · 2026-11-27
- Proof posts: 6 case studies of 2026-01-27 (Skin First Cosmetics, Laei Shop, Varriale Profumi, Olimpia Home, SantaMadonna, ProLon) and 1 case study of 2026-05-21 (Dalfilo), 20 WhatsApp templates with real-message figures (2026-10-27), 5 comparison posts and an alternatives roundup (2026-10-30), a ranked list post (2026-11-24) · observed · https://www.textyess.com/blog · 2026-11-27
- Company-page posts on the offer: webinars of 2026-10-19 and 2026-10-22 on Black Friday on WhatsApp, the 2026-10-05 funding post that restates "A CRM and the AI agents that operate it across email, WhatsApp and the website" · said · LinkedIn URLs in Sources · Exa search
- Subtopics that recur, three: 2.1 a CRM that runs itself and waits for your approval (every site page, the funding posts, Riccardo 2026-02-04); 2.2 WhatsApp results with numbers, from case studies and template benchmarks (blog, Ilaria's posts, the customers page); 2.3 one price against stacked charges, in the comparison posts and the pricing page: "Un prezzo, tutto incluso: piattaforma, messaggi e costi Meta." · observed

### P3, the people building the company (observed)
- Company page posts by kind, 18 in total: hiring 5 (2026-09-29, 2026-10-14, 2026-10-20, 2026-10-23, 2026-11-17), recognition, funding and media 5 (2026-10-01 Sifted 250, 2026-10-05 funding, 2026-10-05 reshared Forbes Italia, 2026-10-12 CEO interview, 2026-10-27 reshared €4M on the Navigli), partners 2 (2026-10-30 Impactly, 2026-11-18 WIRO), events and dinners 4 (2026-09-22 London expo, 2026-10-02 Milan breakfast panel, 2026-11-10 Milan dinner, 2026-11-19 London supper club), Black Friday webinars 2 · observed · https://linkedin.com/company/textyess · Exa search, 2026-11-27
- Founders' people posts: Riccardo 2026-11-17 "Cooking up big things for 2027. 👨🍳 Today, a few of us at TextYess got together to work on our company strategy for next year." and 2026-11-10 "I've always learned more from founders sharing their mistakes than their success stories."; Edvaldo 2026-04-01 "Every morning, an agent briefs us on where we stand." · said · LinkedIn URLs in Sources
- Subtopics that recur, three: 3.1 who is hiring and who each hire works next to (5 company posts, Riccardo 2026-04-30, Edvaldo 2026-04-20); 3.2 partners and agencies welcomed by name (EditStudio 2026-06-24, Impactly 2026-10-30, WIRO 2026-11-18); 3.3 the founders' road: funding, rankings, interviews, mistakes and strategy days (2026-10-01, 2026-10-05, 2026-10-12, 2026-11-10, 2026-11-17) · observed

### Founder viewpoints (observed, who publishes and as what)
- Company page "TextYess": speaks as "we" for the company; writes its own posts and reshares occasionally, 2 reshares in 18 posts (2026-10-05 Forbes Italia, 2026-10-27 reshared from Riccardo Russo, text "Reshared from Riccardo Russo:") · observed · Exa search of the page's feed · 2026-11-27
- Riccardo Russo, "CEO & Co-Founder @TextYess", 14,232 followers: speaks for the company in the first person plural, "we", and for himself on his own road; his posts are on growth numbers ("€4.7M+ generated for our eCommerce partners in a single month." 2026-11-03; "TextYess just crossed €2M ARR." 2026-03-09), vision ("Commerce that runs on its own." 2026-02-04), hiring, and events; call to action "DM me" · said · https://linkedin.com/in/rusricc · Exa search
- Edvaldo G., "CTO & Co-Founder @TextYess", 4,396 followers: speaks as an engineer and builder in the first person singular: how the engineers work with agents ("They run 4 or 5 parallel sessions simultaneously." 2026-04-20), conference talks (AWS Summit Milan, 2026-06-09, "Deep Agents on Amazon Bedrock and Redshift"; Meta Conversations London, 2026-06-05), the funding post as his own feeling ("But the number isn't what I'm excited about." 2026-10-05) · said · https://linkedin.com/in/edvaldo-g-20a271121 · Exa search
- Ilaria Carofiglio, shown as "Head of Sales" on the site and as "Head of Growth @TextYess" on LinkedIn: speaks as herself on WhatsApp marketing with data, in Italian and in English, signing "Ila"; her subject is WhatsApp retention and Black Friday data from millions of messages; she is also named on the company page as the speaker of the webinars · said · https://www.linkedin.com/in/ilariacarofiglio · Exa search
- Sofia Bettari: named as the author of the Dalfilo case study dated 2026-05-21; no LinkedIn post by her was found · observed · https://www.textyess.com/blog · 2026-11-27
- Functions the company's own record names (the about page): CEO, CTO, Head of Sales, Head of Engineering, Head of Product, Head of CS, Head of Marketing, Finance Director, Talent Lead, Product Manager, AI Engineer and Software Engineers, account executives, a UK country lead, business development reps, customer success · observed · https://www.textyess.com/it/about · 2026-11-27
- Proposal, ours and not observed: the Head of Product writes about what the agent shows and when a person steps in, the Head of CS about the conversations with brands that moved a number, the engineers about how something was built and what broke, a seller about the objections heard in calls, the UK lead about how UK brands differ from Italian ones. The company's own 2026-11-17 post already pairs each hire with named colleagues, which is the nearest observed form.

Not found: Founder posts on Instagram, a newsletter, a podcast hosted by the company (the one podcast, "Cosa sposta", is another's, noted in the company file).

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md

The three subtopics per pillar are listed above under each pillar with their evidence. The angles below are the arguments the company is seen making more than once.
- 1.1 "Stop sending the same email to everyone": the company's claim is that a list should be split by what people bought and asked, with a version for each; "TextYess divide la tua lista in segmenti in base a cosa le persone hanno comprato e chiesto, e scrive una versione per ognuno con la tua voce." · said · https://www.textyess.com/it/ · 2026-11-27
- 1.3 "The two weeks before Black Friday sell more than the day": "Nel periodo 13 - 26 Novembre le vendite sono 1.6x quelle di un mese normale, non aspettare il 27 Novembre per partire" and "Un Early Access vende 1.9x" · said · https://it.linkedin.com/posts/ilariacarofiglio_6-actionable-items-per-implementare-whatsapp-activity-7521115154768658432-tidM · post dated 2026-10-28
- 2.1 "Non parte nulla finché non approvi": control before autonomy, "Quando i risultati ti convincono, scegli quanta autonomia dare ad Atlas." · said · https://www.textyess.com/it/ · 2026-11-27
- 2.2 "Real messages, real figures": "the best-read one hits 91.9%" for a shipping update · said · https://www.textyess.com/blog · post dated 2026-10-27
- 2.3 "Stop paying for your list": "Klaviyo bills every profile it can email, and WhatsApp and AI care cost extra. We charge for what you send" · said · https://www.textyess.com/blog · post dated 2026-10-30
- 3.1 Each hire is shown beside named colleagues: "Account Manager, UK: our first one. Be the person UK brands call first, from onboarding to renewal, alongside Agnese Filippucci and Alex Wright" · said · https://www.linkedin.com/posts/textyess_were-hiring-meet-the-team-activity-7528353786201964544-Q1Ir · post dated 2026-11-17

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

### What a post or a page asks at the end, per surface
- Site, every page: "Prenota una demo" in the header, in the sticky area and in the closing block; closing blocks read "Prenota una demo gratuita di 30 minuti con il nostro team." (home), "Prenota una demo gratuita di 30 minuti con una persona vera." then "Prenota ora" (customers); English "Book a free, 30-minute demo with a real human." and "Book a 30-min demo" · said · https://www.textyess.com/it/, https://www.textyess.com/it/customers, https://www.textyess.com/customers · 2026-11-27
- Site, pricing: "Prenota una demo" and "Prova gratuita di 7 giorni" side by side, for the same plan · said · https://www.textyess.com/it/pricing · 2026-11-27
- Site, banner and product pages: "Leggi la storia →", "Scopri il marketing", "Scopri il customer care", "Meet the people building it →" (a reading ask, a step before the demo) · said · https://www.textyess.com/it/ and https://www.textyess.com/about · 2026-11-27
- Site, blog and case studies: "Read case study →" and "See all →" · said · https://www.textyess.com/customers and https://www.textyess.com/blog · 2026-11-27
- Company page, hiring posts: "Apply 👉 ..." and "Know someone for one of these? Tag them below 👇" (two verbs, apply and tag) · said · https://www.linkedin.com/posts/textyess_hiring-customersuccess-sales-activity-7518302162003591168-kL0f · post dated 2026-10-20
- Company page, webinar posts: "Online e gratuito: segui la diretta direttamente qui su LinkedIn!" and "Stay tuned for updates 👀" · said · https://www.linkedin.com/posts/textyess_al-black-friday-%F0%9D%97%AE%F0%9D%97%B9%F0%9D%98%87%F0%9D%97%AE%F0%9D%97%BF%F0%9D%97%B2-%F0%9D%97%B9%F0%9D%97%BC-%F0%9D%98%80%F0%9D%97%B0%F0%9D%97%BC%F0%9D%97%BB%F0%9D%98%81%F0%9D%97%BC-activity-7518367456734724096-rzVV · post dated 2026-10-22
- Company page, events and interview: "Link per la registrazione nei commenti 👇" (2026-10-02), "Link to the full interview in the first comment 👇" (2026-10-12) · said · LinkedIn URLs in Sources
- Riccardo Russo: "DM me or check the roles in the comments. 🙏" (2026-04-30), "PS - Sign-up link in the comments." (2026-11-10), "Would love to hear what you think!" (2026-10-12) · said · https://linkedin.com/in/rusricc
- Edvaldo G.: "send me a DM!" (2026-04-01), "Apply here (form only, no DMs): https://tally.so/r/MedPrM" (2026-04-20), "DM me. Always happy to talk about AI." (2025-10-13) · said · https://linkedin.com/in/edvaldo-g-20a271121
- Ilaria Carofiglio: "Siete curiosi di vedere come può funzionare per voi? Parliamone in DM!" (2024-09-02), "la potete scaricare nel link al primo commento" (2026-10-28) · said · https://www.linkedin.com/in/ilariacarofiglio
- The same action under two verbs: the demo is asked as "Prenota una demo" on the site and "Book a demo" in English, and the link on LinkedIn is put "in the first comment" and "nei commenti" in 6 of the posts read, never in the post body · observed · LinkedIn URLs in Sources

### Stages and giveaways
- Giveaway, a guide: the 2026 Black Friday and Christmas guide on WhatsApp, "Abbiamo creato una guida completa con tutti i dati analizzati, la timeline per partire con i tempi tecnici di Meta e gli esempi pratici di alcuni dei nostri migliori brand, la potete scaricare nel link al primo commento." · said · https://it.linkedin.com/posts/ilariacarofiglio_6-actionable-items-per-implementare-whatsapp-activity-7521115154768658432-tidM · post dated 2026-10-28
- Giveaway, templates: "WhatsApp message templates for ecommerce: 20 ready to paste ... built from the messages brands send on TextYess" · said · https://www.textyess.com/blog · 2026-11-27
- Giveaway, a free live webinar with data from "milioni di messaggi WhatsApp" and a webinar with DTC Live announced for December · said · LinkedIn posts dated 2026-10-19 and 2026-11-19
- Giveaway on the site: a 7-day free trial of the Pro plan ("accesso completo a tutto il piano Pro"), a free 30-minute demo, the press media kit ("Scarica il media kit"), the comparison pages and the "Chiedi all'AI di TextYess" box in the footer · said · https://www.textyess.com/it/pricing and https://www.textyess.com/it/news/textyess-raises-4-million · 2026-11-27
- Stages seen: the reader first meets a post or the home page (recognise the problem), then a guide, template or webinar (try something), then the comparison posts and the pricing page with a price shown ("From €249", "€249 /mese") before the demo · observed

Not found: a newsletter, a lead magnet behind a form, a weekly publishing day (the company page posts on mixed weekdays: 2026-10-19 Monday, 2026-10-20 Tuesday, 2026-10-22 Thursday, 2026-11-10 Tuesday, 2026-11-17 Tuesday, 2026-11-18 Wednesday, 2026-11-19 Thursday).

### Rhythm
- Company page: 18 posts from 2026-09-22 to 2026-11-19, about two a week, in clusters of two or three in a day-pair (2026-10-19 to 2026-10-23: 5 posts); two series are visible: hiring (5 posts) and welcoming a partner (EditStudio 2026-06-24, Impactly 2026-10-30, WIRO 2026-11-18) · observed · Exa search of the company page feed
- Riccardo Russo, posts returned dated 2026-02-04, 2026-03-09, 2026-04-30, 2026-07-09, 2026-10-01, 2026-10-05, 2026-10-12, 2026-11-03, 2026-11-10, 2026-11-17: one every one to two weeks since October · observed · Exa search
- Edvaldo G., posts returned dated 2025-08-22, 2025-10-13, 2025-10-23, 2026-02-11, 2026-04-01, 2026-04-20, 2026-05-20, 2026-06-05, 2026-06-09, 2026-10-05: about one a month · observed · Exa search
- Ilaria Carofiglio, posts returned dated 2024-09-02, 2024-09-20, 2025-07-11, 2026-02-11, 2026-03-27, 2026-07-09, 2026-10-28, 2026-11-06 · observed · Exa search
- Blog: batches and not a steady beat: case studies on 2026-01-27, one on 2026-05-21, 20 templates around 2026-10-27, the comparison posts on 2026-10-30, one list post on 2026-11-24 · observed · https://www.textyess.com/blog · 2026-11-27
- Followers: company page 10,414, Riccardo Russo 14,232, Edvaldo G. 4,396 · observed · https://linkedin.com/company/textyess and https://linkedin.com/in/rusricc · Exa search

## What repeats and what differs
- A block of copy appears word for word on the home page, the founders page and the customers page: the customer quote "Facciamo le nostre campagne WhatsApp, le automazioni e l'agente sul sito con TextYess. È diventato parte di come parliamo con i nostri clienti." signed "Luigi Ditano, Ditano" · observed · https://www.textyess.com/it/, https://www.textyess.com/it/founders, https://www.textyess.com/it/customers · 2026-11-27
- The funding text repeats across the press release, the company post and Riccardo's post: "We believe the future of software is about delegating outcomes. You set the goal, and the software figures out how to get there." (Riccardo's post on 2026-10-05 and the company post of the same day carry it) · observed · LinkedIn URLs in Sources
- The same sentence "We started life as a WhatsApp-only solution. / Siamo partiti come una soluzione AI-first di WhatsApp marketing" appears from Riccardo (2026-02-04), Edvaldo (2026-02-11) and Ilaria (2026-02-11) as one launch post, each in their own wording · observed · LinkedIn URLs in Sources
- The English and Italian home pages differ in headings under the same block: Reporting is "Know which messages made money." in English and "Dai risultati al tuo prossimo piano." in Italian; the approval block is "HUMAN IN THE LOOP / Easy to trust from the first send." in English and "DECIDI SEMPRE TU / Automatizza senza perdere il controllo." in Italian; the Founder card is "The plan and the work, without hiring a CRM manager." in English and "Tutto il lavoro di un team CRM, senza assumerne uno." in Italian · observed · https://www.textyess.com/ and https://www.textyess.com/it/ · 2026-11-27

## Conflicts
- Number of brands: "Lo usano più di 350 brand." (https://www.textyess.com/it/about, 2026-11-27) and "More than 350 ecommerce brands already use TextYess." (company post 2026-10-05) against "the agents that sell and support for 250+ brands" (company post 2026-11-17, https://www.linkedin.com/posts/textyess_were-hiring-meet-the-team-activity-7528353786201964544-Q1Ir) and "270+ merchants" (Edvaldo G., 2026-04-20)
- Ilaria Carofiglio's title: "Head of Sales" (https://www.textyess.com/it/about) against "Head of Growth @TextYess" (her LinkedIn headline and the company posts of 2026-10-19 and 2026-10-22)
- Name of the category: "Il CRM autonomo per brand ecommerce" (home hero) against "Il CRM autonomo per gli ecommerce" (footer, banner, press release) and "The Autonomous CRM for ecommerce brands" (English hero) against "The autonomous CRM for ecommerce." (English footer)
- Spelling of the sector: "ecommerce" (site), "e-commerce" (press release, https://www.textyess.com/it/news/textyess-raises-4-million), "eCommerce" (LinkedIn page and posts)
- How the founders are named: "Ric & Valdo" (https://www.textyess.com/it/manifesto) against "Riccardo Russo" and "Edvaldo Gjonikaj" (press release) and "Edvaldo G." (his LinkedIn name)
- Robots tag: the scraper reports `"robots":["max-image-preview:large","noindex"]` for https://www.textyess.com/it/ and https://www.textyess.com/it/pricing, while the raw HTML holds `<meta name="robots" content="max-image-preview:large">` and no noindex, and the response header carries none (checked 2026-11-27 with curl, rule 6 of the scraper section); the scraper merged in the metadata of an embedded Calendly pop-up (og:site_name "Calendly", twitter:site "@Calendly", author "Valentina Bonomini"), which the site's own head does not hold
- Earlier description of the product: "Turn conversations into revenue with AI Agents on-site, WhatsApp, and voice. Built for modern eCommerce brands." (https://brandfetch.com/textyess.com, reported, undated third-party copy) against the current "The Autonomous CRM for ecommerce brands."

## Outside the checklist
- Pricing as shown: "Pro €249 /mese", "Prova gratuita di 7 giorni", first channel included and each further channel "+€100/mese", 1,000 outbound messages and 1,000 conversation replies included, extras "€0.12 per outbound message · €0.10 per Conversation Reply", "WhatsApp Meta fees Included", an annual option "-20%", an Enterprise tier with custom price · said · https://www.textyess.com/it/pricing · none · pricing and packaging
- Pricing FAQ questions the site answers: what the 7-day trial includes, how Conversation Replies work, whether operator replies are free within the 24-hour Meta window, plan changes, Pro versus Enterprise · said · https://www.textyess.com/it/pricing · none · faq
- Feature list for those who come from another CRM, as a checklist of ticks and sparkle marks ("✓ Profili cliente ... ✦ Segmenti da una frase ... Gruppi RFM"), grouped as Dati clienti e segmenti, Campagne, Automazioni, Contenuti e design, Deliverability e consenso, Integrazioni e team · said · https://www.textyess.com/it/marketing · none · product-features
- Marketing page claims: segments in one sentence, RFM groups, drag-and-drop editor, "Brand kit preso dal tuo sito", A/B tests and control-group tests, pop-ups with double opt-in, back-in-stock alerts · said · https://www.textyess.com/it/marketing · none · product-features
- Customer care page claims: order tracking, returns policies in every language, product recommendations with the checkout link in the chat, handover to the team with history and reason, shared inbox, chat tags, revenue from chats · said · https://www.textyess.com/it/customer-care · none · product-features
- Press release facts: used by "più di 350 brand tra cui Ducati, Veralab e PittaRosso"; agents launched in 2024 on WhatsApp; the UK as first foreign market; the aim to run "paid ads, search, social e il sito web" with the same agents; investors Italian Founders Fund, VC Partners and Entourage · said · https://www.textyess.com/it/news/textyess-raises-4-million · press release dated 2026-10-05 · narrative variant and company
- Roadmap quote from the CEO: "Crediamo che presto ogni brand e-commerce avrà alle spalle una forza lavoro AI, con un piccolo team a definire la direzione." · said · same page · none · narrative variant
- Ranking claims by the company: "18ª tra le 100 startup che crescono più velocemente nel Sud Europa secondo Sifted, 2026"; "one of Europe's 250 fastest-growing startups" (2026-10-01) · said · https://www.textyess.com/it/about and the LinkedIn post · none · narrative variant, proof
- Company metrics the founders post: "€4.7M+ generated for our eCommerce partners in a single month" (2026-11-03, October the highest-GMV month), "crossed €2M ARR" with a team of 16 FTEs (2026-03-09), "3 million conversations. 270+ merchants" and "Seven engineers" (Edvaldo, 2026-04-20), "36 employees (+208.3% YoY)" on the company record · said and observed · LinkedIn URLs in Sources · none · company and narrative, figures to be weighed by date
- Agent-first way of working: "Every morning, our engineers open Claude Code ... They run 4 or 5 parallel sessions simultaneously." (2026-04-20) · said · https://www.linkedin.com/posts/edvaldo-g-20a271121_were-hiring-a-software-engineer-at-textyess-activity-7451990797261926400-Eqo- · none · content ideas, P3
- Meta partnership signals: Ilaria and Agnese selected for the Meta WhatsApp Summit in Dublin (2026-11-06), the first WhatsApp Summit in Italy (2026-07-09), Meta Conversations London (Edvaldo, 2026-06-05) · said · Ilaria's and Edvaldo's LinkedIn URLs in Sources · none · narrative
- Events the company hosts or joins: Milan breakfast panel 2026-10-06 (Talent Garden Calabiana), Milan dinner at Pellico3 (2026-11-05 as the post dated 2026-11-10 says "Last Thursday"), London supper club with DTC Live at The Delaunay (2026-11-12 as the post dated 2026-11-19 says "Last Thursday"), eCommerce Expo London stand TP6, a BDR hackathon on 2026-11-05 with Sales Busters · said · LinkedIn URLs in Sources · none · events, audience variant
- UK partners named on LinkedIn: WIRO (2026-11-18), Impactly Marketing Studio (2026-10-30, "Elite partner"), EditStudio (2026-06-24) · said · LinkedIn URLs in Sources · none · partners
- Agency story from a partner: WIRO's client Coucoo made "more than £325K in email-driven sales" on day one (2026-11-18) · reported through the company's post · none · proof
- Meta-related stat claims by Ilaria from a Forrester report of June 2025: "62% of customers would turn to a Gen AI chat experience before other channels"; "74% are comfortable using AI to interact with brands" · reported · https://www.linkedin.com/posts/ilariacarofiglio_three-months-ago-i-wrote-that-meta-was-putting-activity-7524436731228663808-_Q48 · post dated 2026-11-06 · none · content ideas
- The site's product mockup shows a second product name, "Lume · in programma" (a calendar), next to Atlas · observed · https://www.textyess.com/it/ · none · product-features, terminology
- The company page and the footer link a YouTube channel https://youtube.com/@TextYess_AI and a Crunchbase page; the CEO's full interview is on YouTube per his post of 2026-10-12 · observed · https://linkedin.com/company/textyess · none · sources for the audience variant
- Hiring posts describe the product and client: "AI agents sell, support and retain customers for leading ecommerce brands on whatsapp, email, on-site and voice" · said · https://www.linkedin.com/posts/textyess_were-hiring-a-product-designer-at-textyess-activity-7516057046107123712-2Ve2 · post dated 2026-10-14 · none · company
- Not read in this run: the Instagram account (no post returned), the comparison and template blog posts one by one, the English pages other than home, about and customers, the partners, agencies, whatsapp and careers pages (read in the company file), the YouTube interview

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://www.textyess.com/it/ | curl, scraper branding | 656541 raw HTML bytes | yes |
| https://www.textyess.com/ | curl | 654355 raw HTML bytes | yes |
| https://www.textyess.com/it/about | curl | 594539 raw HTML bytes | yes |
| https://www.textyess.com/about | curl | raw HTML, text read | yes |
| https://www.textyess.com/it/manifesto | curl | 366962 raw HTML bytes | yes |
| https://www.textyess.com/it/news/textyess-raises-4-million | curl | 374531 raw HTML bytes | yes |
| https://www.textyess.com/it/customers | curl | 456494 raw HTML bytes | yes |
| https://www.textyess.com/customers | curl | raw HTML, text read | yes |
| https://www.textyess.com/it/pricing | curl, scraper branding | 502203 raw HTML bytes | yes |
| https://www.textyess.com/it/founders | curl | 533915 raw HTML bytes | yes |
| https://www.textyess.com/it/marketing | curl | 608950 raw HTML bytes | yes |
| https://www.textyess.com/it/customer-care | curl | 598531 raw HTML bytes | yes |
| https://www.textyess.com/blog | curl | 626909 raw HTML bytes | yes |
| https://framerusercontent.com/assets/wMCvLbxwTem6Ub0QWlgJashRmFs.zip | curl download | 1096930 bytes, 9 entries | yes |
| https://linkedin.com/company/textyess and its posts, for example https://www.linkedin.com/posts/textyess_were-hiring-meet-the-team-activity-7528353786201964544-Q1Ir | Exa search | search highlights | yes |
| https://linkedin.com/in/rusricc and its posts | Exa search | search highlights | yes |
| https://linkedin.com/in/edvaldo-g-20a271121 and its posts | Exa search | search highlights | yes |
| https://www.linkedin.com/in/ilariacarofiglio and its posts | Exa search | search highlights | yes |
| Instagram https://instagram.com/text_yess/ | Exa search | none returned a post | no |
| https://brandfetch.com/textyess.com | Exa search | search highlights | yes |
| https://www.textyess.com/it/ and https://www.textyess.com/it/pricing branding | Firecrawl scrape, formats branding, waitFor 5000 | branding object | yes |

Calls: scraper 2 of 8, search 5 of 8, press kit downloads 1 of 6, raw HTML fetches with curl 18 of 30 plus one header request. No render failed.
