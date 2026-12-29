# Product engineer roadmap

A product engineer writes code and helps decide what to build. After the release, they check whether it worked.

We read six other roadmaps and skill maps for this job. None of them shows evidence for its choice of topics. So we counted what 41 job ads ask for, compared that with 25 guides, and then looked for studies that test each practice.

![Roadmap: four steps in a loop (find the problem, build, ship and run, measure) plus work with people. Each step lists skills to learn first, next, and when you need them. The tables below have the same content.](roadmap.svg)

## How to read it

- **Job ads set the level.** "Learn first" means that at least 50% of the ads ask for the skill. "Learn next" means 25% to 49%. The rest can wait until your work needs it.
- **Ads** is the share of the 41 ads. The sample is small, so the true share can be up to 15 points higher or lower. Cloud (49%) and Performance (51%) are equal in practice.
- **Proof** shows how well studies support the practice:
  - **A**: several strong studies agree.
  - **B**: one strong study, or several weaker ones that agree.
  - **C**: no strong study. We found a small or indirect one, company stories or expert advice.
  - **Mixed**: good studies disagree.
  - **–**: we did not grade it.
- **We moved one skill by hand: accessibility.** No ad asked for it, but EU law requires it for many products and services.

The "You know enough when you can" column is our own judgment. So is the split into steps.

## Learn first

| Skill | Ads | Proof | You know enough when you can | Start with |
|---|---|---|---|---|
| Backend | 90% | – | build and deploy a service that other people use | [Full Stack Open](https://fullstackopen.com/en/about), parts 3 and 4 |
| Frontend | 85% | – | build a form that handles loading, errors and empty states | [MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development), then [React](https://react.dev/learn) |
| Ownership | 83% | – | take a feature from a vague problem to production, and look after it there | [The Product-Minded Software Engineer](https://blog.pragmaticengineer.com/the-product-minded-engineer/) |
| Product discovery | 76% | B | write the problem and your riskiest assumption in two sentences | [Opportunity Solution Trees](https://www.producttalk.org/opportunity-solution-trees/) |
| Architecture | 73% | – | explain two designs and why you chose one | [A Philosophy of Software Design](https://web.stanford.edu/~ouster/cgi-bin/book.php) (paid) |
| Teamwork | 73% | – | agree on the scope with a designer and a product manager | [Dealing with Pushback to Product Engineering](https://dev.to/epilot/dealing-with-pushback-to-product-engineering-431o) |
| Talking to users | 66% | B | run an interview about what the person did last time | [GOV.UK guide to interviews](https://www.gov.uk/service-manual/user-research/using-in-depth-interviews), then [The Mom Test](https://www.momtestbook.com/) (paid) |
| APIs | 66% | – | change an API without breaking its clients | [Google API Improvement Proposals](https://google.aip.dev/) |
| Databases | 66% | – | design the tables and explain why a query is slow | [Use The Index, Luke](https://use-the-index-luke.com/) |
| UX design | 61% | C | find the main usability problems on your own screen | [10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) |
| Small, fast releases | 61% | B | split a week of work into changes that ship every day | [Shape Up](https://basecamp.com/shapeup) |
| AI features | 51% | – | measure whether a prompt change made the answers better | [AI Evals FAQ](https://hamel.dev/blog/posts/evals-faq/) |
| Performance | 51% | A | find the slowest step for your users and make it faster | [Learn Performance](https://web.dev/learn/performance) |

## Learn next

| Skill | Ads | Proof | You know enough when you can | Start with |
|---|---|---|---|---|
| Cloud | 49% | – | explain where your app runs and what happens if a server stops | [The Twelve-Factor App](https://12factor.net/) |
| AI coding tools | 41% | Mixed | review, fix and reject code that an agent wrote | [Agentic Engineering Patterns](https://simonwillison.net/guides/agentic-engineering-patterns/) |
| Observability | 37% | C | see that your feature broke before a user tells you | [Observability Engineering, 2nd edition](https://www.honeycomb.io/blog/the-second-edition-is-here) (free from a vendor) |
| Product analytics | 37% | B | answer "do people use it?" with a query | [PostHog product analytics docs](https://posthog.com/docs/product-analytics) |
| Automated tests | 34% | C | change old code and trust the result | [MIT 6.102: Testing](https://web.mit.edu/6.102/www/sp26/classes/02-testing/) |
| Security | 34% | C | check on the server who may read or change each record | [Web Security Academy](https://portswigger.net/web-security) |
| Prototypes | 32% | C | show two or three cheap versions before you polish one | [GOV.UK guide to prototypes](https://www.gov.uk/service-manual/design/making-prototypes) |
| CI/CD | 32% | B | release and undo a change without help | [DORA delivery metrics](https://dora.dev/guides/dora-metrics/) |
| Prioritisation | 29% | C | say what you will not build, and why | [RICE](https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers) |
| Code quality | 27% | B | improve the files that change often and break often | [Software Engineering at Google](https://abseil.io/resources/swe-book) |
| Accessibility ↑ | 0% | B | use your feature with only a keyboard, then with a screen reader | [W3C foundations course](https://www.w3.org/WAI/courses/foundations-course/) |

## When you need it

| Skill | Ads | Proof | Learn it when | Start with |
|---|---|---|---|---|
| Domain knowledge | 22% | – | you join a product in a field you do not know | your users and the support inbox |
| On-call | 22% | C | your team runs a service at night | [Being On-Call](https://sre.google/sre-book/being-on-call/) |
| Writing | 22% | C | a decision affects people who are not in the room | [Google technical writing courses](https://developers.google.com/tech-writing/overview) |
| Mentoring | 20% | – | a new engineer joins your team | – |
| Customer support | 15% | C | you do not know what annoys your users | [Should engineers do customer support?](https://inngest.com/blog/should-engineers-do-customer-support) |
| Code review | 15% | Mixed | you work with at least one other engineer | [Google's code review guide](https://google.github.io/eng-practices/review/) |
| A/B tests | 10% | B | you have tens of thousands of users | [Trustworthy Online Controlled Experiments](https://experimentguide.com/) (chapter 1 is free) |
| Business and pricing | 10% | – | you choose between features that cost money and features that earn it | [Startup School](https://www.startupschool.org/) |
| Mobile | 7% | – | your users are on phones and the web is not enough | the official iOS, Android or React Native docs |
| Usability tests | 7% | C | you want to see where people get stuck | [GOV.UK guide to usability tests](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing) |
| Growth | 7% | – | people like the product but few find it or stay | [The North Star Playbook](https://amplitude.com/books/north-star) (from a vendor) |
| Feature flags | 2% | C | a bad release would hurt many users at once | [Feature Toggles](https://martinfowler.com/articles/feature-toggles.html) |

## Start with one small loop

You do not need the whole list to start. Take one real problem and go around the diagram once.

1. Ask five people about the last time they had the problem. Do not ask what they would like. What people say they will do can differ from what they do.
2. Write down the problem, your idea, and the number that should change.
3. Build the smallest version that can change that number.
4. Release it, and record how people use it.
5. After two weeks, look at the number. Keep the feature, change it or remove it.

Be ready to remove it. In published numbers from large companies, only about 8% to 33% of tested ideas improved the target metric.

## How to study

- **Stay with one system long enough to know it well.** In 14 years of data on one telecom product, experience with the same system raised the productivity of individual developers the most.
- **Start a new topic with worked examples.** Use fewer as you improve. Beginners learn more with a lot of guidance, and people with experience learn more with less.
- **Test yourself.** It works better than reading again. Come back after a few days, then after a few weeks.
- **Use a real project, and study too.** At university level, project-based teaching was only a little better than normal teaching.
- **Ask AI to explain, not only to write.** In a trial with 52 developers, the group with AI scored lower on a quiz about the library they had just used. The few who asked for explanations seemed to do better than those who handed over the work, but these groups were very small.

## Popular claims we do not use

- **"64% of features are rarely or never used."** The number comes from four internal applications, shown in a 2002 talk.
- **"Five users find 85% of usability problems."** This is an average. In one study, some groups of five found only 55%.
- **"Code review is how you catch bugs."** At Microsoft, only about 14% of review comments were about defects.
- **"High test coverage means high quality."** In 100 open-source Java projects, coverage had no clear link to bugs after release.
- **"AI makes developers 55% faster"** and **"AI makes developers 19% slower."** Both come from real trials. The first used one small task, and the second used tools from early 2025.
- **"RICE finds the best ideas."** We found no study that tests this.

## Limits

- The ads come mostly from startups and technology companies, and all of them are in English. They show what companies ask for, which can differ from the daily work.
- Ads can leave out things that companies take for granted, such as code review and tests.
- We found no study of this exact list or its order.
- AI agents read the ads and the studies. Scripts and other agents checked their work, but mistakes are possible.

[EVIDENCE.md](EVIDENCE.md) has the method, the counts, the 25 guides and the studies. [job-ads.csv](job-ads.csv) has the ads and the skills we found in each one.

Do you see a mistake, or know a better study? Open an issue with a link.
