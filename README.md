# What Makes an Influencer Post Work?
### Regression analysis of a 600-post influencer marketing campaign

A Customer & Marketing Analytics case study analyzing Pulse Digital's **#RealResults**
influencer campaign — 600 sponsored posts across Instagram and TikTok — to identify
which caption content, platform choices, and influencer characteristics actually
drove engagement, click-throughs, and comment volume.

![Engagement rate coefficients](./engagement_rate_coefficients.png)

## The business question

Pulse Digital ran a large-scale sponsored-content campaign with 600 influencers on
behalf of client brands in Beauty & Skincare, Fashion & Apparel, and Tech & Gadgets.
The campaign had three commercial objectives — engagement, click-through conversion,
and comment volume — and the goal of this analysis is to identify which post
characteristics, influencer attributes, and caption content choices drove each
outcome, in order to inform the agency's next campaign brief.

## Data

600 posts, one row per post. Caption content had already been processed by an NLP
pipeline into structured features (sentiment score, standardized caption length, and
four topic-mention dummies: Product Features, Promotional Deals, Lifestyle/Values,
and Call-to-Action). Post/influencer background variables (platform, post format,
influencer tier, follower count, product category, age, gender) and three outcome
variables (Engagement Rate, Click-Through, Comment Count) complete the dataset.

## Methodology

Three separate regression models, one per outcome, using only the predictor set
described above (`ZCaption_Length`, four topic dummies, `Platform`, `Post_Type`,
`Influencer_Gender`, `Influencer_Age`, `Influencer_Tier`, `Follower_Count_K`,
`Caption_Sentiment`, and product-category dummies):

- **Engagement Rate** (continuous, % of followers who interacted) → **OLS regression**
- **Click-Through** (binary) → **Logistic regression**, interpreted via odds ratios
- **Comment Count** (non-negative, right-skewed count) → OLS as a baseline, with a
  discussion of why a **negative binomial model** is the more statistically
  appropriate choice for overdispersed count data
- **Interaction effects** (Q4) — a `Topic_CTA × Platform` interaction term added to
  the Comment Count model to test whether the effect of a call-to-action differs by
  platform, compared against the main-effects-only model via adjusted R² and AIC/BIC.

## Results

### Q1 — Engagement Rate (OLS, R² = 0.671, Adj. R² = 0.663)

| Driver | Coefficient | p-value |
|---|---|---|
| Platform (TikTok vs. Instagram) | **+2.44** | <0.001 |
| Post Type (Video/Reel vs. Photo) | **+1.93** | <0.001 |
| Topic: Call-to-Action | +1.02 | <0.001 |
| Product category: Beauty & Skincare | +1.39 | <0.001 |
| Topic: Lifestyle/Values | +0.75 | <0.001 |
| Topic: Promo/Deal | +0.66 | <0.001 |
| Influencer Tier (Macro vs. Micro) | **−0.97** | <0.001 |
| Caption length (standardized) | −0.059 | <0.001 |

TikTok and video content are the strongest engagement drivers by far. A CTA,
lifestyle framing, and promo/deal content all help — but **longer captions hurt**
engagement, and **macro-influencers underperform micro-influencers** on a
per-follower engagement basis, consistent with typical micro-influencer audience
intimacy effects.

### Q2 — Click-Through (Logistic regression, Pseudo R² = 0.079)

| Driver | Coefficient | Odds ratio | p-value |
|---|---|---|---|
| Topic: Call-to-Action | +1.13 | **3.11×** | <0.001 |
| Topic: Promo/Deal | +0.49 | 1.63× | 0.008 |
| Post Type (Video/Reel) | +0.44 | 1.56× | 0.011 |

A clear CTA more than **triples the odds** of a tracked click-through — by far the
single strongest lever for conversion. Most other variables (platform, follower
count, sentiment, demographics) are not statistically significant predictors of
click-through in this dataset.

### Q3 — Comment Count (OLS baseline, R² = 0.565, Adj. R² = 0.554)

| Driver | Coefficient | p-value |
|---|---|---|
| Platform (TikTok) | **+35.7** | <0.001 |
| Influencer Tier (Macro) | +32.2 | <0.001 |
| Post Type (Video/Reel) | +27.5 | <0.001 |
| Topic: Lifestyle/Values | +19.5 | <0.001 |
| Topic: Call-to-Action | +18.2 | <0.001 |
| Caption length (standardized) | +0.92 | <0.001 |
| Influencer Gender (Male) | −7.40 | 0.005 |
| Topic: Product Features | −5.46 | 0.028 |

Interestingly, **caption length flips sign** compared to engagement: longer captions
are associated with *more* comments even though they reduce the engagement-rate
metric — suggesting longer captions invite discussion even if they don't move the
broader like/share audience.

`Comment_Count` is a non-negative, right-skewed count variable, so **OLS is used
here as an interpretable baseline**, but a **negative binomial regression** is the
more statistically defensible choice: Poisson's equidispersion assumption
(`Var(Y) = E(Y)`) doesn't hold for social comment data, where a small number of posts
go viral and drive strong overdispersion. The negative binomial model relaxes that
assumption and would be the recommended production model.

![Comment count coefficients](./comment_count_coefficients.png)

### Q4 — Interaction effects: does a CTA work differently by platform?

Adding a `Topic_CTA × Platform` interaction to the Comment Count model:

| Model | Adj. R² | AIC | BIC |
|---|---|---|---|
| Main effects only | 0.5545 | 5797.8 | 5863.7 |
| **+ CTA × Platform interaction** | **0.5570** | **5795.4** | 5865.7 |

The interaction term is significant (**coef = +10.36, p = 0.038**) and improves AIC,
indicating a real (if modest) effect: **a call-to-action drives more comments on
TikTok than on Instagram**, beyond what the platform and CTA main effects predict on
their own — i.e. the two levers reinforce each other rather than acting
independently.

## Marketing implications

- **Prioritize TikTok and video/short-form content** — the single largest lever
  across engagement and comment volume.
- **Always include a clear call-to-action** — it's the strongest driver of
  click-throughs (3× the odds) and pairs especially well with TikTok for comments.
- **Keep captions short for engagement, but longer captions can help spark
  discussion** — the two outcomes trade off, so campaign briefs should state which
  outcome is the priority.
- **Micro-influencers deliver stronger per-follower engagement** than macro-influencers,
  even though macro-influencers generate more raw comment volume — the right choice
  depends on whether the objective is engagement rate or absolute reach/discussion.

## Repository structure

```
.
├── notebook.ipynb                       # Full analysis: data prep, all 4 regression models, diagnostics
├── data.csv                             # Campaign dataset (600 posts)
├── engagement_rate_coefficients.png
├── click_through_odds_ratios.png
└── comment_count_coefficients.png
```

## Tech stack

`pandas` · `NumPy` · `statsmodels` (OLS, Logit) · `Matplotlib`

## Course context

Team Assignment 1 — Customer & Marketing Analytics, Bologna Business School (2026).

## Team

Ece Selin Kavakli, Akosua Ayewa Ofori-Karikari, Emily Norris, Jacopo Pecchini

My role: I wrote the Python code for the analysis.
