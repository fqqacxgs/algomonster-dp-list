# AlgoMonster DP List: What Problems Are On It, How the 5 DP Categories Work, and Is Pro at $99/Year Worth It? (Full Plan and Price Comparison Inside)

The AlgoMonster DP list is the platform's official dynamic programming practice index, sitting under "Additional Practices" on algo.monster. It's organized by DP sub-type rather than difficulty, and every sub-type starts with an Introduction lesson before the problems. If you're deciding whether to use it, here's the short version: you can browse the list and start learning for free, full access runs through the Pro plan at **$99/year** (billed annually, shown as roughly $8.25 a month) or a **$189 lifetime** one-time payment, and there is no monthly option as of late 2026.

> **Quick take:** If DP is a recurring weak spot and you have weeks rather than days, Pro Yearly at $99 is the sensible pick. If your interview is days away, AlgoMonster's own advice (covered below) is to master a handful of classic DP problems and move on. 👉 [Browse the AlgoMonster DP practice list](https://algo.monster/problems/dp-list?fpr=li69)

## What's actually on the AlgoMonster DP list

The list is not a flat dump of 50 problems. It groups dynamic programming into sub-types, each taught lesson-first:

**Dual-Sequence DP** — where `dp[i][j]` tracks the best value ending at index i in one string and index j in another:
- Longest Common Subsequence
- Edit Distance
- Delete String
- Distinct Subsequences
- Shortest Common Supersequence

**Non-constant Transition DP** — where `dp[i]` depends on a variable number of earlier states rather than a fixed one or two:
- Longest Increasing Subsequence
- Partition Array for Maximum Sum
- Largest Divisible Subset
- Divisor Game

**Knapsack DP** — split into 0/1 and unbounded variants:
- Knapsack Introduction, Weight-Only Knapsack
- Partition Equal Subset Sum
- Target Sum
- Unbounded Knapsack: Coin Change II, Coin Change (Optimization), Perfect Squares

**Topological Sort DP** — DP over a dependency order instead of a simple array:
- Longest Increasing Path in a Matrix
- Longest String Chain

Beyond the list page itself, there are two **Speedrun** drills for DP (Part 1 and Part 2), which are rapid-recall checks designed for the week before an interview, when you already know the patterns and just want to confirm they've stuck.

A handful of problems that most people consider "DP" live elsewhere in the curriculum. Word Break and Decode Ways sit under the Memoization/Partition section of the main roadmap, because AlgoMonster treats them as top-down DFS + memoization problems first. If you search the DP list expecting them, check the memoization track instead.

👉 [See the current DP list with all linked lessons](https://algo.monster/problems/dp-list?fpr=li69)

## How the list is organized: the six-type logic behind it

AlgoMonster's own taxonomy (from their published breakdown of DP question types) sorts dynamic programming into six families, and the DP list is essentially a curated walk through the ones that matter most:

| Type | State definition | Typical problems |
| --- | --- | --- |
| Sequence | `dp[i]` = best value ending at index i | House Robber, Coin Change |
| Grid | `dp[i][j]` = best value ending at cell (i, j) | Unique Paths, Min Path Sum, Maximal Square |
| Dynamic number of subproblems | `dp[i]` depends on a variable number of prior states | LIS, Stock with at most K transactions |
| Partition | Top-down DFS + memoization, state-space tree | Decode Ways, Word Break, Triangle |
| Two Sequences | `dp[i][j]` across two strings | Edit Distance, LCS |
| Game Theory | States that hand a losing position to the opponent | Divisor Game, Stone Game, Coins in a Line |

The practical value of this framing: the two hardest parts of DP, in AlgoMonster's own words, are "to know it's a dynamic programming question to begin with" and "to find the subproblem." Recognizing which family a problem belongs to usually answers the second question automatically. If you see two strings, you're almost certainly in Two Sequences territory and `dp[i][j]` is the state. If the problem asks "how many ways" on a grid, it's Grid DP.

So the DP list is a tutorial-plus-problem hybrid, not a bare problem list. Each section opens with an Introduction that defines the state and transition before you touch code, which makes it usable even if your DP fundamentals are shaky.

## Free vs Pro: what you actually get

A free tier exists (the site shows a "Student" level), with limited AI assistant usage and community support. The DP list page itself doesn't publish which individual problems are gated, so the honest answer is: create a free account, open a few problems from the list, and see where the paywall lands before deciding.

Pro unlocks the full library: 500+ lessons across six courses, a curated problem set of around 300 problems, roughly 48 reusable code templates, the Flowchart (a decision map from any problem to its pattern), Speedrun drills, an inline IDE with an AI teaching assistant, and a company-specific question bank. The subscription also bundles newer courses on low-level design, LLM fundamentals, and AI-assisted interview formats.

## AlgoMonster pricing: every plan on the official page

| Plan | What's included | Price | Billing | Get it |
| --- | --- | --- | --- | --- |
| Free | Limited content, limited AI Assistant usage, community support | $0 | — | [Start with the free tier](https://algo.monster/subscribe?fpr=li69) |
| Pro – Yearly | Full library: lessons, 300-problem set, templates, Flowchart, Speedrun, AI tools, company question bank | $99/year (~$8.25/mo equivalent, shown 50% off) | Annual | [Get Pro Yearly at $99](https://algo.monster/subscribe?fpr=li69) |
| Pro – Lifetime | Same access as Pro, permanently | $189 one-time (discounted from a $378 list price) | One-time | [Get Pro Lifetime at $189](https://algo.monster/subscribe?fpr=li69) |

Things worth knowing before you click buy:

- **There is no monthly plan.** Full access means committing to at least a year up front. If you only need four weeks of prep, that's the single biggest factor against subscribing.
- **The 50% discount has no stated end date.** Both paid plans are labeled "limited-time offer," but the page gives no deadline. Treat it as the standing price until it changes.
- **Prices have moved recently.** Third-party breakdowns earlier in 2026 quoted Pro Yearly anywhere from $119 to $299 and Lifetime at $459, and one of AlgoMonster's own blog posts listed $119 while the pricing page showed $99. The numbers above are from the official subscribe page as of October 2026, but confirm the live figure when you land on it.
- **Refund terms are thin.** When checked in October 2026, the Terms and Conditions page had no refund, cancellation, or renewal section, and the pricing page says only "Cancel or upgrade anytime." Users on AlgoMonster's own forum have reported unexpected yearly renewals, with mixed results when emailing support@algo.monster for refunds. If you buy Pro Yearly, set a calendar reminder a few days before the renewal date.

👉 [Check the current pricing and plans on AlgoMonster](https://algo.monster/subscribe?fpr=li69)

## Who the DP list is for, and who should skip it

**Good fit:** you freeze when an interviewer says "dynamic programming" because you can't find the subproblem; you learn better from illustrated text than video; you want DP taught as patterns rather than as 50 disconnected solutions.

**Think twice if:**

- **You're short on time.** AlgoMonster's own study advice says that when time is tight, DP only requires the classic problems (House Robber, robot unique paths) and your hours are better spent on higher-ROI areas. Buying a full year subscription two weeks before an interview to grind a DP list is a bad trade by the platform's own logic.
- **You learn from video.** AlgoMonster is deliberately text-first; its homepage FAQ says the team considers videos suboptimal for learning algorithms. If video walkthroughs are how concepts click for you, free options built around video explanations cover their problem lists at no cost, and you'd be paying $99 for a format that fights your learning style.
- **You write Kotlin.** A September 2024 forum request to add Kotlin support to the practice editor went unanswered with zero replies. That's dated evidence, not proof the gap persists, but check the supported languages in the editor before paying if Kotlin is your interview language.

One free companion worth pairing with the list: AlgoMonster's 2023 YouTube video titled "The Last Dynamic Programming Video You'll Need to Watch." It walks the same progression in long form, from Climbing Stairs (`ways[i] = ways[i-1] + ways[i-2]`, with base cases at 0 and 1 steps) through Min Cost Climbing Stairs, Unique Paths (including why the dummy row and column are filled with zeros), LCS, Longest Palindromic Subsequence, LIS, and Knapsack. Search the title on YouTube; it costs nothing and covers the reasoning the written intros compress.

## The decision, in one paragraph

If DP is your known weak spot and you have a month or more: Pro Yearly at $99, work the DP list section by section (Dual-Sequence and Knapsack first, since those patterns dominate real interviews), then use the Speedrun drills in your final week. If you're already solid on patterns and just want spaced repetition before interviews, the $189 Lifetime makes sense only if you expect to job-hop again within a few years. If your interview is imminent or you're unsure the text-first format works for you, start free, do the introductions and any unlocked problems, and only upgrade once you've confirmed the format clicks. And regardless of which plan you pick: screenshot the price you saw, note the renewal date on your calendar, and email support@algo.monster with any billing questions before the charge lands rather than after.

👉 [Open AlgoMonster and start with the DP list](https://algo.monster?fpr=li69)
