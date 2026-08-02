<!-- Created: 2026-08-02 -->\n<!-- page-markers: unavailable-from-converter -->\n\n**Some ideas on income classification thresholds**

# Issues to be addressed

* Provide a conceptual foundation for the thresholds being used. The origins of current thresholds are vague.
* Split up the large group of middle-income countries; try to have thresholds which are more equally spaced and result in a similar number of countries across categories (with an absolute threshold we will see divergence over time and this is intentional).
* How do we propose updating the absolute standard over time? By definition, with an absolute threshold the number of low-income countries will go down over time, which is desirable as it measures progress (the same way as extreme poverty is declining to zero in many countries, which might still have substantial poverty at the LMIC/UMIC lines). We are probably leaning against a relative threshold, but we need to decide whether to rule it out altogether (problems: big departure from current approach; how to measure progress; lots of reranking every year). See below for some further ideas/comments.
* Is HIC threshold too low?

# What question are we trying to answer?

* Income classification, indicator of development or some hybrid measure: If we are just interested in an income classification, then the question becomes how the distribution of GNI across countries can be broken up – this could be a purely statistical exercise in trying to find modes in the distribution. Others have looked to define development more broadly (e.g. Sumner), which would include ranking countries along dimensions such as governance and democracy. This is a bit like a multi-dimensional poverty measure with the same advantages (accounting for joint deprivations) and disadvantages (mashup index). A hybrid approach would be to define an income threshold with reference to some non-income achievements (e.g. at what level of income have children completed primary schooling)? We suggest we follow the hybrid approach (it’s closely related to the current method; it’s simple; it can be easily updated every year once the thresholds are determined). We will need to justify why we don’t follow the multi-dimensional approach beyond pure convenience (before the Bank included the MPM, Ravallion used to make a similar argument for why monetary poverty also captures things beyond income).
* Are we interested in a relative, absolute or some other type of threshold? We likely don’t want to use a relative threshold: While countries are concerned with doing better than other countries, the achievement of a particular threshold is anchored on the idea of thresholds being absolute. Also, with relative thresholds, there would be a lot more re-ranking (that seems quite intuitive, but not sure if it’s true). Another approach would be to define the thresholds as fractions of the global median, e.g. countries below 20% of global median national income are defined as low income, similar to the Bank’s societal poverty line. In that case the measure essentially captures the inequality in the distribution of national income across countries and how far behind the low-income countries are. The main advantage of this threshold would be that it naturally updates over time. One issue is how to deal with episodes when the global median falls (not sure if this is actually happening). Yet another option is to anchor it to 20% of global median at a point in time and then keep it fixed in absolute terms (and update periodically).

# Outcome

* Analytical paper proposing a set of thresholds
* Method should be parsimonious and simple: The use of a single number (GNI per capita) by the current methodology is attractive.
* Update our own classifications every year in July to coincide with the official World Bank income/operational classifications. Label them as alternative, experimental classifications, do not try to change the official numbers, at least in the short run.

# Proposed approach

1. Choose which national accounts variable to use: GDP per capita (USD) or GNI per capita (USD - (Atlas or simple), or PPP. Probably have to consider various robustness checks, but need to pick one baseline. How do we choose? Some suggested criteria: Data availability, precedence, conceptual reasons to prefer GNI over GDP, ability to predict some outcome variable we care about (e.g. GNI performs somewhat better than GDP in some work we are doing on predicting poverty for countries without surveys). We will include different options/robustness checks, but we will need one baseline.
   1. Go “beyond income” to incorporate sustainability?
2. How deal with the deflation? The SDR deflator has issues – it’s complicated and unclear why it’s better than US inflation in practice. Two options to replace the SDR deflator: US deflator or fix the thresholds in real terms (and deflate each country using its GDP deflator). The second option may be a preferable one for several reasons: It’s closer to what we do on poverty measurement; we can look at real growth rates; it’s the relevant measure of inflation for a particular country, rather than deflating poor countries with the US deflator; it makes it possible to look at changes for a given country over time.
3. Look at the distribution of the chosen national accounts variable and see if there are natural groupings/local modes. Repeat in all years. We could use cluster analysis for this, but we’ve never used it. Also related to what Nielsen proposed (which seems complicated). Another issue with cluster analysis is that it’s completely atheoretical, and it might be desirable to have more of a conceptual basis for the thresholds (the entire point of the exercise is to provide thresholds which are more meaningful than the current ones). So it’s an option, but probably not preferred.
4. Run a machine learning algorithm to determine the variables that predict our chosen national accounts variable. The idea is to figure out the variables that matter. We could include all variables in WDI. We might want to differentiate by region or something for rich and poor countries (quantile regression?).
5. Look at the literature and see what other variables have been used to predict income status or incomes more generally. E.g. most kids complete primary schooling. Some ideas: Economic structure (share of agriculture or natural resources; informality); Education; Health (Dependency ratios; Mortality; Longevity; stunting); Poverty; ability to lift themselves out of poverty; safety nets (?); tax revenues (?). Also try to link to other corporate measures, e.g. Human Capital Index. Chandy in a recent [tweet](https://twitter.com/laurencechandy/status/1397284663790641153) (commenting on the release of the latest numbers): poverty rate; immunization rates; under-5 mortality.
6. Using the (say) five most important predictors from the machine learning and anything from the literature, examine the relationship between this variable and GNI per capita. Are there any natural break points (kinks) in these relationships? Or do we just look at what level of income countries achieve primary completion?
7. Some questions:
   1. How aggregate the different variables? Look at each separately?
   2. Look at predicted GNI, where all the variables are used to predict?
   3. How do we exploit the intertemporal dimension? E.g. look at countries with fast growth and long-run data to see at what level of income they have achieved (say) primary completion.
8. Average the different thresholds to come up with some round numbers. How many groups to target? We should probably name them differently from the current ones? )?
9. How do the thresholds compare with the relative poverty lines approach (e.g. 20% of the median etc.)?
10. Describe the different groups and their evolution over time.

# Lit review

## Methods:

* Cluster analysis: How does this work univariate vs. multi-variate?
* How to identify breaks in the relationship between (say) education and income? (Not sure how to do this, but related to regression-discontinuity or whatever Ravallion used in his original paper coming up with the 15 countries that go into the IPL.)
* What econometric methods? Just an ordered logit?

## Papers:

* Background: Fantom and Serajuddin
* Alternative approaches: Sumner, Nielsen
* Variables to predict income status:
  + [Ravallion](https://blogs.worldbank.org/developmenttalk/should-we-care-equally-about-poor-people-wherever-they-may-live) on ability to lift themselves out of poverty. How is Ceriani and Verme (2014) different?
  + Sumner: Although there are a lot of variables (e.g. governance/democracy) that we might not want to include.
  + UN classification uses a range of variables (see description in one of the review papers, either Fantom & Serajuddin or Nielsen)
  + Pritchett on levels of median income at which poverty gets reduced below some key thresholds. (Are there meaningful poverty thresholds, or is this just a way of replacing one arbitrary threshold with another? Also, which poverty line to choose?)
* What can be learnt from other literature? E.g. how are thresholds of BMI determined (we think they are related to risks of developing diabetes); defining the middle class in terms of the maximum risk of falling into poverty; how are bond ratings determined (some measure of default risk, the rest is very vague). Classifications happen all the time in various contexts, so maybe we can add value by broadening the net.
  + Middle class literature: [Anderson et al. (2016)](https://www-sciencedirect-com.libproxy-wb.imf.org/science/article/pii/S0304407615002821) propose a new approach using mixture models; the disadvantage is that it only creates probabilities of class membership.

# Questions

* Should we incorporate a forward-looking dimensions? E.g. emerging implies something about the growth rate over time. How many years would it take a given country to eliminate poverty at their current pace of poverty reduction?
* How to address volatility in the ranking from one year to the next?
  + Should we leave that up to the user, e.g. suggest they average income status over time?
  + Or we try to address it, e.g. put some error bounds or require transition for several years before getting reclassified (should moving up and down be treated symmetrically or not?)? Anything that can be learnt from the chronic/transient poverty literature? The UN classification appears to have something like this, but it’s been criticized for making it very difficult to leave the category.
  + Should we reflect the quality of data/statistical capacity? E.g. We probably have more confidence in classifying countries around the high-income threshold than the low-income threshold (e.g. the history of national accounts rebasing changing income classifications).
* How does the proposed approach compare with what’s used by IMF and UN?

# Potential critiques

* Too many poor people in middle income countries (e.g. Kanbur and Sumner): This might be partly addressed by splitting up the large middle-income group. But whenever India moves to the next threshold, this problem could re-emerge (i.e. even if India only has 3% poverty, this will still be a lot of people). We perhaps should argue that these measures should be tracked separately: If donors are interested in allocating funds to poor people, then PovcalNet publishes the relevant information.
* You are missing many dimensions by focusing only on income: This reminds me of the critique of the monetary poverty measures, and the multi-dimensional vs. dashboard approach in poverty measurement. We tend to see little value in trying to combine governance indicators with inequality and GNI per capita. We also think that governance indicators/democracy are not straightforward to justify (and we know very little about what cut-offs etc. to use): The Gulf states are surely rich countries with a high quality of life even though you cannot speak your mind. If we want, we could provide a dashboard of rankings with every update, e.g. each year when we update our classification, we also include the governance indicators, poverty rates etc. in the same file. Not sure if this is worthwhile, but it’s relatively little effort.
* Are we assuming away policy? There will be variation in the achievement of the non-income indicators at the same income level (e.g. some poor countries get their under-5 mortality to low levels because they really care about health care). We can probably counter that by arguing that we focus on broad/average cross-country patterns.