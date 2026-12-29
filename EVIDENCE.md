# Evidence

This page shows where the numbers and grades in the [roadmap](README.md) come from. We collected everything on 29 December 2026.

AI agents coded the job ads and collected the studies. A script checked that every quote from an ad is real. Another AI agent judged a random sample of 45 codes: 43 were clear and 2 were doubtful. No person has checked every study yet. The agents read many papers only in part, so each study below has a mark:

- no mark: the page, the paper or its key sections
- *abstract*: only the abstract or the book description
- *second-hand*: another page that describes the study

## Job ads

**How we chose them**

1. We took the job boards of companies linked in the Hacker News "Who is hiring?" threads from January to December 2026, and added about 200 technology companies that we know.
2. 371 of 464 boards answered. They had 26,686 open jobs.
3. We kept titles with the words "product engineer". We removed product managers, data product engineers, support, sales and hardware roles. That left 109 ads from 43 companies.
4. We kept one ad per company, the one with the shortest title, so that a company with 18 ads does not count 18 times.
5. We removed two ads that are not about software products: a network engineer at SpaceX and a finance role at Airwallex.

**How we counted.** Two AI coders read all the ads separately, with the same list of skills. A skill counts only when both coders found it. They agreed almost every time (kappa 0.94). Both coders use the same model, so this shows that the coding is consistent. It does not prove that the coding is right. Skills marked "nice to have" and tools in a tech stack count too.

**What to be careful about.** With 41 ads, a share near 50% can be wrong by about 15 points. Performance, AI features and Cloud are on the border between two levels, and so are Domain knowledge, On-call and Writing. "Performance" includes any work on speed and efficiency. "Talking to users" includes calls, visits and feedback as well as interviews. "Small, fast releases" includes ads that only say "ship fast".

| Skill | Ads (of 41) | Share | Guides (of 25) |
|---|---|---|---|
| Backend | 37 | 90% | 6 |
| Frontend | 35 | 85% | 5 |
| Ownership | 34 | 83% | 15 |
| Product discovery | 31 | 76% | 20 |
| Architecture | 30 | 73% | 7 |
| Teamwork | 30 | 73% | 18 |
| APIs | 27 | 66% | 4 |
| Databases | 27 | 66% | 2 |
| Talking to users | 27 | 66% | 18 |
| Small, fast releases | 25 | 61% | 14 |
| UX design | 25 | 61% | 15 |
| AI features | 21 | 51% | 3 |
| Performance | 21 | 51% | 6 |
| Cloud | 20 | 49% | 2 |
| AI coding tools | 17 | 41% | 13 |
| Observability | 15 | 37% | 6 |
| Product analytics | 15 | 37% | 14 |
| Automated tests | 14 | 34% | 10 |
| Security | 14 | 34% | 4 |
| CI/CD | 13 | 32% | 3 |
| Prototypes | 13 | 32% | 8 |
| Prioritisation | 12 | 29% | 14 |
| Code quality | 11 | 27% | 6 |
| Domain knowledge | 9 | 22% | not coded |
| On-call | 9 | 22% | 1 |
| Writing | 9 | 22% | 8 |
| Mentoring | 8 | 20% | 5 |
| Code review | 6 | 15% | 3 |
| Customer support | 6 | 15% | 7 |
| A/B tests | 4 | 10% | 7 |
| Business and pricing | 4 | 10% | 10 |
| Growth | 3 | 7% | 3 |
| Mobile | 3 | 7% | 0 |
| Usability tests | 3 | 7% | 6 |
| Feature flags | 1 | 2% | 6 |
| Accessibility | 0 | 0% | 3 |

The guides and the ads disagree in interesting places. Databases are in 27 of 41 ads but in only 2 of 25 guides. On-call is in 9 ads and 1 guide. A/B tests are in 7 guides and only 4 ads.

One coder also found two habits: "works well with little direction" and "learns new things quickly". The other coder did not look for them, so they are not in the roadmap.

## Guides

We searched for guides to the role: articles, repositories, company career levels, books and critical posts. The search chose them, so the counts above show what authors write about. They do not show what the job needs.

**Articles**

- [What is a product engineer (and why they're awesome)](https://posthog.com/blog/what-is-a-product-engineer), Ian Vanagas / PostHog, 2022
- [Product engineer vs software engineer: How are they different?](https://posthog.com/blog/product-engineer-vs-software-engineer), Ian Vanagas and Jina Yoon / PostHog, 2025
- [The Product-Minded Software Engineer](https://blog.pragmaticengineer.com/the-product-minded-engineer/), Gergely Orosz / The Pragmatic Engineer, 2019
- [Product Engineers](https://leerob.com/product-engineers), Lee Robinson, 2023
- [What is a product engineer? Get an engineer who can do both](https://leaddev.com/career-development/what-is-a-product-engineer-get-an-engineer-who-can-do-both), Josh Fruhlinger / LeadDev, 2025
- [How AI turns software engineers into product engineers](https://www.atlassian.com/blog/jira-product-discovery/how-ai-turns-software-engineers-into-product-engineers), Atlassian, 2026
- [How to Become a Product Engineer](https://hybridhacker.email/p/how-to-become-a-product-engineer), Luca Rossi and Rasmus Makwarth / Hybrid Hacker, 2024
- [Dealing with Pushback to Product Engineering](https://dev.to/epilot/dealing-with-pushback-to-product-engineering-431o), Viljami Kuosmanen / epilot (DEV Community), 2025

**Roadmaps, skill maps and lists**

- [Product Engineer Manifesto and Checklist](https://productengineer.org), Viljami Kuosmanen (anttiviljami), 2024
- [awesome-product-engineer](https://github.com/marcelkalveram/awesome-product-engineer), Marcel Kalveram (marcelkalveram), 2024
- [Product Engineering](https://github.com/hatefrad/product-engineer), hatefrad, 2026
- [Next.js Product Engineer Roadmap](https://github.com/Blazity/nextjs-roadmap), Blazity, 2023
- [2026 AI Product Engineer roadmap](https://github.com/landedjobs/ai-product-engineer-roadmap), Landed (landedjobs), 2026
- [Product Engineer Skills: The Complete Competency Map](https://www.product.engineer/blog/product-engineer-skills), Felipe Barreiros / product.engineer, 2026

**Career levels**

- [Product Engineer levels](https://theirstack.com/en/handbook/engineering/product-engineer-levels), TheirStack
- [Ashby's Engineering Levels & Compensation](https://www.ashbyhq.com/blog/engineering/leveling-and-compensation), Abhik Pramanik / Ashby, 2026
- [Our Roles & Levels](https://www.activepieces.com/docs/handbook/hiring/levels.md), Activepieces

**Books and summaries**

- [The Product-Minded Engineer](https://books.google.com/books/about/The_Product_Minded_Engineer.html?id=P-mWEQAAQBAJ), Drew Hoskins / O'Reilly, 2025 (*description only*)
- [#250 Become A Product-Minded Engineer: Drew Hoskins](https://techleadjournal.dev/episodes/250/), Tech Lead Journal, 2026 (*second-hand*)
- [Product Engineering with AI](https://leanpub.com/product-engineering-with-ai), Addy Osmani and Hassan Djirdeh / Leanpub, 2026 (*description only*)

**Critical views**

- [Product Engineering is a Distraction](https://gremlich.dev/blog/product-engineering-is-a-distraction/), Andrew Gremlich, 2026
- [The Myth of the Full-Stack Product Engineer](https://patrickdahlke.com/posts/full-stack-product-engineer/), Patrick Dahlke, 2025
- [Everyone Will Be a Product Engineer](https://pawelgalwa.substack.com/p/everyone-will-be-a-product-engineer), Pawel Galwa, 2026
- [Product Engineer Is Not a Rebrand](https://pleckey.me/post/product-engineer-is-not-a-rebrand), Patrick Leckey, 2026
- [On Being a Product-Minded Engineer](https://blog.davidtate.org/product-minded-engineer/), David Tate, 2019

**They agree** that a product engineer helps decide what to build (20 of 25), talks to users (18) and works with other roles (18).

**They disagree** on whether this is a job or a way of working. They also disagree on what the product manager still owns, and on how much technical depth the role needs. The critics fear burnout, lower quality and one more name for an old job. None of the critics measured this.

## Studies

### Find the problem

**Product discovery: B.** Four randomised trials with 759 firms taught founders to test ideas like scientists. Trained firms dropped ideas more often, and the authors read this as a good sign ([Camuffo and others, 2024](https://ideas.repec.org/a/bla/stratm/v45y2024i6p1209-1237.html), *abstract*). Most of these are new firms, not feature teams, and one research group ran the trials.

**Talking to users: B.** A review of 87 studies on user involvement found 52 positive, 12 negative and 23 unclear results ([Bano and Zowghi, 2015](https://opus.lib.uts.edu.au/bitstream/10453/32295/1/Accepted%20IST%20manuscript.pdf)). Another review calls interviews the most effective way to find requirements in most situations ([Dieste and others, 2008](https://www.inf.puc-rio.br/wer/WERpapers/artigos/artigos_WER08/dieste.pdf)). What people say often differs from what they do. Reported media use matches logged use only moderately, r = 0.38 ([Parry and others, 2021](https://www.gwern.net/doc/psychology/2021-parry.pdf)). People also say they would pay about 21% more than they really pay ([Schmidt and Bijmolt, 2020](https://ideas.repec.org/a/spr/joamsc/v48y2020i3d10.1007_s11747-019-00666-6.html), *abstract*). Those two studies are not about product interviews. The link is our reading.

**Prototypes: C.** In one experiment, 33 people who were not professional designers made web ads. Those who made several drafts before feedback got about 12% more clicks ([Dow and others, 2010](https://hci.stanford.edu/publications/2010/parallel-prototyping/ParallelPrototyping2010-submitted.pdf)).

**Prioritisation: C.** We found no study that shows that RICE or a similar score picks better ideas. One study outside software looked at forecasts by experts. The average of all forecasts beat 96% of the single experts ([DellaVigna and Pope, 2017](https://eml.berkeley.edu/~sdellavi/wp/ExpertsMay17JPE.pdf)). So ask several people for an estimate.

**Customer support and direct contact: C.** In 14 pairs of projects, the successful ones had more links to customers, 5.4 against 3.2 ([Keil and Carmel, 1995](https://www.engr.uvic.ca/~seng321/lectures/L15-Customer-Developer-links.pdf)). Managers chose which projects were successful.

### Build

**Performance: A for the direction.** Google slowed its search down on purpose by 100 to 400 ms, and people searched 0.2% to 0.6% less ([Brutlag, 2009](https://services.google.com/fh/files/blogs/google_delayexp.pdf)). At Bing, each 100 ms faster was worth 0.6% more revenue ([Kohavi and others, 2014](https://exp-platform.com/Documents/2014%20experimentersRulesOfThumb.pdf)). The size of the effect depends on the product, and both of these are huge search engines.

**UX design: C.** The studies are about product design in general, not about software. In a survey of Dutch managers, projects with a high focus on design had 9% to 10% better financial results than those with a medium focus ([van den Ende and others, 2010](https://repub.eur.nl/pub/40049/RSMInsightHowDesignCan_2010.pdf)). The well-known McKinsey design index is also only a correlation. Successful firms can also afford more design.

**Code quality: B.** At Google, engineers who saw their code quality improve then rated their own productivity higher ([Cheng and others, 2022](https://storage.googleapis.com/gweb-research2023-media/pubtools/6862.pdf)). In 39 commercial codebases, low-quality files had 15 times more defects ([Tornhill and Borg, 2022](https://arxiv.org/pdf/2203.04374), *abstract*). One author's company sells the score used there. Against this, a small controlled study tested 12 code smells. None had a clear link to more effort after the authors adjusted for file size and number of changes ([Sjøberg and others, 2013](https://web-backend.simula.no/sites/default/files/publications/Simula.simula.1460.pdf), *abstract*).

**Automated tests: C. Tests first (TDD): Mixed.** One Microsoft team moved from informal to automated unit tests. The next version had 20.9% fewer defects in testing, for about 30% more development time ([Williams and others, 2009](https://openalex.org/W2160875393), *abstract*). For TDD, a review of 27 studies found a small gain in quality ([Rafique and Mišić, 2013](https://openalex.org/W2118604270), *abstract*). A later family of 12 experiments, with people new to TDD, found no gain over writing tests after the code ([Santos and others, 2020](https://arxiv.org/pdf/2011.11942)). Test coverage had no clear link to bugs after release in 100 Java projects ([Kochhar and others, 2017](https://openalex.org/W2754335648), *abstract*).

**Code review: Mixed for bugs.** In three open-source projects, components with little review had more defects ([McIntosh and others, 2014](https://rebels.cs.uwaterloo.ca/papers/msr2014_mcintosh.pdf)). A later study with more data found these results unstable ([Krutauz and others, 2020](https://arxiv.org/pdf/2005.09217)). At Microsoft, 14% of review comments were about defects and 29% were about better code ([Bacchelli and Bird, 2013](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/ICSE202013-codereview.pdf)).

**Security: C, except multi-factor login: B.** Multi-factor login cut the risk of a stolen account by 99.22% in a Microsoft study of its own customers ([Meyer and others, 2023](https://arxiv.org/pdf/2305.00945)). Broken access control is first in the [OWASP Top 10:2025](https://top10.owasp.org/2025/0x00_2025-Introduction). We found only small studies on whether security training reduces vulnerabilities.

**Accessibility: B.** An accessible site worked better for people with and without visual impairments, in a trial with 110 users ([Schmutz and others, 2017](https://www.gwern.net/doc/design/typography/2017-schmutz.pdf), *abstract*). The guidelines alone are not enough. Version 2.0 covered only 50.4% of the problems that 32 blind users met ([Power and others, 2012](https://www.firah.org/upload/notices3/2012/2207676-2207736.pdf), *abstract*). The [European Accessibility Act](https://accessible-eu-centre.ec.europa.eu/content-corner/news/eaa-comes-effect-june-2025-are-you-ready-2025-01-31_en) has applied since 28 June 2025.

**AI coding tools: Mixed.**

- Three field trials tested AI code completion with 4,867 developers. Together they found about 26% more completed tasks, with a wide margin of error ([Cui and others, 2025](https://economics.mit.edu/sites/default/files/inline-files/draft_copilot_experiments.pdf)).
- A trial with one small task found developers 55.8% faster ([Peng and others, 2023](https://arxiv.org/pdf/2302.06590), *abstract*).
- A trial with 16 experienced developers found them 19% slower, although they believed they were 20% faster ([Becker and others, 2025](https://arxiv.org/pdf/2507.09089), *abstract*). In 2026 the same group said that AI probably helps more now, but that its new data is very weak ([METR, 2026](https://metr.org/blog/2026-02-24-uplift-update/)).
- 806 open-source projects adopted the Cursor editor. Compared with similar projects, they added more code for two months. Code complexity went up about 41% and stayed up, but one of three statistical methods found no rise ([He and others, 2026](https://arxiv.org/pdf/2511.04427)).
- Developers who learned a library with AI scored lower on a quiz ([Shen and Tamkin, 2026](https://arxiv.org/pdf/2601.20245)).

### Ship and run

**Small, fast releases and CI/CD: B, at the low end.** In a review of 101 studies on continuous integration, 11 studies report better productivity and 6 report more confidence ([Soares and others, 2022](https://arxiv.org/html/2103.05451v3)). Some also report extra complexity. Larger changes were more likely to add defects in 11 projects ([Kamei and others, 2013](https://posl.ait.kyushu-u.ac.jp/~kamei/publications/Kamei_TSE2013.pdf)). The DORA reports say the same, but they use surveys in which people rate their own company. [One engineer's review](https://keunwoo.com/notes/accelerate-devops/) of the book by DORA's founders argues that this cannot show cause. No study here tests how often you release.

**Observability: C.** In 152 serious incidents at Microsoft Teams, about 17% had no monitor or not enough data to catch the problem. Detection was slow ([Ghosh and others, 2022](https://www.microsoft.com/en-us/research/wp-content/uploads/2022/09/3542929.3563482.pdf)). We found no independent study that shows shorter outages.

**On-call: C.** A review of 8 studies, 7 of them rated weak, found that on-call from home appears to reduce sleep ([Hall and others, 2016](https://vuir.vu.edu.au/32853/1/Effect%20of%20working%20on-call%20on%20stress%20physiology%20and%20sleep%20R1%20UNMARKED.pdf)). Most of those people were not software engineers. Google advises at most two incidents per 12-hour shift ([SRE book](https://sre.google/sre-book/being-on-call/)).

**Feature flags: C.** The logic is strong, but we found no controlled study. One study of 949 open-source projects had [unclear results](https://arxiv.org/abs/2007.05760) (*abstract*). Flags have a risk too. Knight Capital reused an old flag and missed one of eight servers when it released the new code. It lost over $460 million in about 45 minutes ([SEC, 2013](https://www.sec.gov/files/litigation/admin/2013/34-70694.pdf)).

### Measure

**A/B tests: B.** In a study of about 35,000 startups, page visits were 30% to 100% higher after a year of testing ([Koning and others, 2022](https://sharique.org/wp-content/uploads/2022/02/experimentation_and_startup_performance.pdf)). The startups chose to test, so other causes are possible. Three facts about the tests themselves have better support:

- Most ideas do not win. The share of tests that improved the target metric was about 33% at Microsoft, 15% at Bing, 10% at Booking.com and Netflix, and 8% at Airbnb Search ([Kohavi and others, 2022](https://docs.google.com/presentation/d/18U3rlRmNMUaRvM4JlsuXidpiI8AylWBf/htmlpresent)). The authors call these numbers ballpark estimates. They come from mature products, so a new product may have more wins.
- Small tests mislead. With a 5% conversion rate, you need about 30,000 users in each group to see a 10% relative change at p < 0.05. At p < 0.01, which Kohavi recommends, you need 45,600 ([Kohavi, 2022](https://docs.google.com/document/d/1sRKParLv0UdOsdAJDTKxPRJstkEDP2Rg/export?format=pdf)). With less traffic, use interviews and usability tests.
- Small errors break tests. About 6% of tests at Microsoft split the traffic wrongly ([Fabijan and others](https://www.microsoft.com/en-us/research/articles/diagnosing-sample-ratio-mismatch-in-a-b-testing/)). If you stop a test as soon as it looks good, [normal p-values are not reliable](https://arxiv.org/abs/1512.04922) (*abstract*).

**Product analytics: B.** Online shops that used a dashboard had 4% to 10% higher weekly revenue ([Berman and Israeli, 2022](https://mackinstitute.wharton.upenn.edu/2022/the-value-of-descriptive-analytics-evidence-from-online-retailers/), *second-hand*). The shops chose when to start.

**Usability tests: C.** We found no controlled study that links them to business results. The "five users" rule comes from [a model by Jakob Nielsen and Tom Landauer](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/). In one check, groups of five found 85% of the problems on average, and 55% in the worst case ([Faulkner, 2003](https://apps.bea.gov/icsp/fcsm/assets/docs/C2_Fox_2015FCSM.pdf), *second-hand*). Test with about five people, fix the problems, and test again.

### Work with people

**Writing: C for design docs.** They are expert practice, for example [at Google](https://www.industrialempathy.com/posts/design-docs-at-google/). Good documentation goes with better team performance in the [DORA 2023 survey](https://services.google.com/fh/files/misc/2023_final_report_sodr.pdf), but it showed no effect on delivery.

**Breadth or depth.** At one telecom company, experience with the same system raised the productivity of individual developers the most. Experience with related systems mattered more for groups ([Boh and others, 2007](https://ideas.repec.org/a/inm/ormnsc/v53y2007i8p1315-1331.html), *abstract*). In another study, some variety of tasks helped and too much hurt ([Narayanan and others, 2009](https://ideas.repec.org/a/inm/ormnsc/v55y2009i11p1861-1876.html), *abstract*). We found no study that compares full-stack developers with specialists.

### How people learn

- Tests beat rereading, g = 0.33, in a review of 222 classroom studies ([Yang and others, 2021](https://gwern.net/doc/psychology/spaced-repetition/2021-yang.pdf)).
- The best gap between study sessions gave 64% better recall than no gap ([Cepeda and others, 2008](https://escholarship.org/content/qt0kp5q19x/qt0kp5q19x.pdf)).
- Beginners learn more with much guidance, d = 0.51. People with prior knowledge learn more with less, d = 0.43 ([Tetzlaff and others, 2025](https://d-nb.info/1398457086/34)).
- Project-based teaching beat normal teaching by 0.44 overall, but by only 0.12 at university ([Zhang and Ma, 2023](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2023.1202728/full)).

Most of these studies used students. None of them tested working programmers.

### Where the popular numbers come from

- **64% of features:** [Mountain Goat Software](https://www.mountaingoatsoftware.com/blog/are-64-of-features-really-rarely-or-never-used) traced it to four internal applications and a 2002 talk.
- **"Bugs cost 100 times more to fix later":** 171 projects showed no consistent rise in the effort. They all used the same development process ([Menzies and others, 2016](https://arxiv.org/pdf/1609.04886), *abstract*).
- **"Amazon loses 1% of sales for each 100 ms":** we found no published data, only a remark that others quote.

## What we did not grade

Backend, frontend, architecture, APIs, databases, cloud, AI features, mobile, ownership, teamwork, mentoring, domain knowledge, growth and business have no grade. They are parts of the job or habits, and we did not look for studies that test them one by one.
