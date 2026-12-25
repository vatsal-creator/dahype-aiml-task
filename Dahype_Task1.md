# Task 1: How Twitter/X's "For You" Feed Works

Dahype AI/ML Intern Task, submitted by Vatsal

## 1. Introduction

The goal of this task is to understand how a large social platform decides which posts to show each person. I read the public `twitter/the-algorithm` repository (code, READMEs and the signals document), then used the official engineering blog and research papers to fill gaps the code does not explain.

Evidence labels used below:

- **[Repo]**: checked directly in the GitHub repository or its READMEs.
- **[Source]**: stated in an official blog post or research paper, not verifiable from the code.
- **[Inference]**: my own reading, not stated by any source.

## 2. Recommendation Architecture

The For You feed is built by a service called Home Mixer, which runs a fixed sequence of stages on every request **[Repo: `home-mixer/README.md`]**.

**1. Signals and foundation models.** User actions such as likes, replies, retweets, clicks, video watches, bookmarks, "not interested" and reports are logged. They are used as model features or training labels in each retrieval component **[Repo: `RETREIVAL_SIGNALS.md`]**. On top of these sit shared models: Real Graph (predicts how likely one user is to interact with another, using a gradient boosted tree classifier), SimClusters, TwHIN and tweepcred (a PageRank-style user reputation score) **[Repo]**.

**2. Candidate generation.** Retrieval narrows roughly 1 billion posts down to a few thousand **[Repo]**. The 2023 blog puts this at about 1,500 candidates per request, split about 50/50 between in-network and out-of-network on average, though it varies by user **[Source]**. Candidates come from several sources:

- *In-network:* the Earlybird search index, which ranks posts from followed accounts with a light ranker, a logistic regression model **[Repo]**. The blog calls Real Graph the most important component here **[Source]**.
- *Out-of-network, graph traversal:* UTEG builds an in-memory user-to-post engagement graph (last 24 to 48 hours) and uses collaborative filtering, for example posts liked by people you follow **[Repo]**. The blog says graph heuristics served about 15% of Home Timeline posts in 2023 **[Source]**.
- *Out-of-network, embeddings:* SimClusters and TwHIN place users and posts in a shared vector space so that similarity stands in for relevance **[Repo, Source]**. The blog describes embedding approaches as the larger out-of-network source **[Source]**.
- *Account recommendations:* the Follow Recommendations Service also supplies posts from accounts the user may want to follow **[Repo]**. CR-Mixer is a coordination layer for candidate sources and light ranking **[Repo]**.

**3. Feature hydration.** About 6,000 features are fetched for ranking **[Repo]**.

**4. Ranking.** The heavy ranker is a neural network (a parallel MaskNet) that outputs one probability per engagement type, such as like, retweet and reply **[Repo: `the-algorithm-ml`]**. Home Mixer turns these into one score by taking a weighted sum of the predicted probabilities. The weights are configuration parameters, and negative-feedback predictions (such as reports) are part of the sum **[Repo: `NaviModelScorer.scala`]**. The blog adds that the model has about 48M parameters, predicts ten labels, and scores all candidates equally regardless of source **[Source, 2023]**. I did not find the real weight values or trained model in the public code, so I do not make claims about them.

**5. Filters and heuristics.** After ranking, rules shape the feed: author diversity, balance between in-network and out-of-network content, feedback fatigue, removal of duplicates and already-seen posts, and visibility filtering for blocked or muted accounts and NSFW settings **[Repo: Home Mixer README]**. The visibility library notes that part of its code was removed and not shared **[Repo]**.

**6. Mixing and serving.** Posts are blended with non-post content (ads, who-to-follow modules, prompts), then packaged with conversation modules, pagination and logging **[Repo]**. The blog reports about 5 billion pipeline runs per day with an average completion time under 1.5 seconds **[Source, 2023]**.

### Two components in more detail

**SimClusters.** Followers and followed accounts form a bipartite graph. Producers (followed accounts) with similar followers are grouped into communities using cosine similarity and Metropolis-Hastings sampling, giving a sparse "Known For" matrix. A user's "InterestedIn" vector is their follow matrix multiplied by Known For. A post starts with an empty embedding, and each like adds the liker's InterestedIn vector to it **[Repo: SimClusters README]**. The README reports about 145,000 communities in production **[Repo]**, refreshed every three weeks according to the blog **[Source]**.

**TwHIN.** Twitter is modelled as a heterogeneous graph with many node types (users, posts, advertisers) and edge types (follow, like, reply and others). Knowledge graph embedding methods learn dense vectors for the nodes, and the paper reports gains in ads ranking, follow recommendations, offensive content detection and search ranking **[Source: El-Kishky et al., KDD 2022]**. The repo lists it as dense embeddings for users and posts **[Repo]**.

### Caveats

- The repository I inspected (cloned December 2026, latest commit September 2025) is not a frozen March 2023 snapshot. It contains later additions, for example filters and scorers with Grok and Phoenix in their names. I therefore treat blog numbers (1,500 candidates, 48M parameters, 50/50 split, 15%) as 2023 claims, not as facts about the current code.
- The public code is not the full production system. Training data, trained weights, live configuration values and part of the visibility code are not published **[Repo]**.
- A separate newer repository, `xai-org/x-algorithm`, describes a transformer-based ranker and an in-memory store for followed-account posts. I only read its README and did not analyse it.
- I read the code and documentation but did not run it.

## 3. Architecture Diagram

```mermaid
flowchart TD
    A["User request: open For You"] --> B["Home Mixer: query hydration<br/>(engagement history, follows, blocks, mutes)"]

    B --> C1["In-network<br/>Earlybird search index + light ranker"]
    B --> C2["Out-of-network graph<br/>UTEG / GraphJet collaborative filtering"]
    B --> C3["Out-of-network embeddings<br/>SimClusters, TwHIN via ANN"]
    B --> C4["Follow Recommendations Service<br/>and CR-Mixer"]

    SIG["Signals and models<br/>likes, replies, clicks, follows<br/>Real Graph, SimClusters, TwHIN, tweepcred"] -.-> C1
    SIG -.-> C2
    SIG -.-> C3
    SIG -.-> C4

    C1 --> D["Merged candidates<br/>(about 1,500 in the 2023 blog)"]
    C2 --> D
    C3 --> D
    C4 --> D

    D --> E["Feature hydration<br/>(about 6,000 features)"]
    E --> F["Heavy ranker (MaskNet)<br/>predicts probability of each engagement"]
    F --> G["Weighted sum of predicted probabilities<br/>(positive and negative feedback)"]
    G --> H["Filters and heuristics<br/>author diversity, seen posts, feedback fatigue,<br/>visibility rules"]
    H --> I["Mixing<br/>ads, who-to-follow, prompts"]
    I --> J["Serve For You timeline"]
```

## 4. What I Learned

A real social feed is a funnel, not one model. Retrieval first cuts about a billion posts down to a few thousand using cheap methods: the follow graph, collaborative filtering over recent engagements, and embeddings such as SimClusters, which represent users and posts as overlapping communities. A heavy neural ranker then predicts the probability of each kind of engagement for each candidate, and the final score is a weighted sum of those probabilities, with negative feedback counted against a post. Rules for diversity, repetition and safety are applied after ranking, so the model decides relevance and the heuristics shape the feed. The design also shows practical details I had not considered before: explicit and implicit actions both act as signals, a new post builds its embedding only from the people who like it, and the weights on each engagement type are configuration choices, not something the model learns by itself. The public code is a partial and later-updated view, so I treat it as a design reference, not a description of today's production system.

## 5. Relevance to Dahype

These are my own inferences about Dahype, not claims about how Dahype works today.

- **Same funnel for Spheres.** Use cheap candidate generation first (popular spheres, spheres with friends in them, embedding neighbours), then rank a small set with a richer model. This keeps the heavy model affordable.
- **Friends as a signal.** UTEG recommends what the people you follow engaged with, and the graph feature service computes pair features such as how many of a user's followed accounts liked a post by a given author **[Repo]**. For Dahype, the number of Circle friends already in a sphere is a natural candidate source and ranking feature.
- **New spheres.** SimClusters starts a post with an empty vector and builds it from the people who like it **[Repo]**. A new sphere could start from its creator's and first members' embeddings, plus text or topic features for the cold start.
- **New users.** With no joined spheres, there is no InterestedIn vector. Reasonable fallbacks are popular spheres, campus or interest choices at sign-up, and similarity to friends once Circle connections exist. This is the part Task 2 asks me to explore.
- **Ranking targets and filters.** Predict several outcomes (join, stay active, post) and include negative ones (leave, mute) in the score. Add filters for diversity and for privacy, so that Inner Circles are never suggested to people outside them.

## 6. References

**Primary: repository**

1. Twitter / X, `the-algorithm` repository. https://github.com/twitter/the-algorithm
2. Home Mixer README (stages, filters, pipeline structure). https://github.com/twitter/the-algorithm/blob/main/home-mixer/README.md
3. Signals for Candidate Sources (`RETREIVAL_SIGNALS.md`). https://github.com/twitter/the-algorithm/blob/main/RETREIVAL_SIGNALS.md
4. SimClusters README. https://github.com/twitter/the-algorithm/blob/main/src/scala/com/twitter/simclusters_v2/README.md
5. User Tweet Entity Graph (UTEG) README. https://github.com/twitter/the-algorithm/blob/main/src/scala/com/twitter/recos/user_tweet_entity_graph/README.md
6. Real Graph README. https://github.com/twitter/the-algorithm/blob/main/src/scala/com/twitter/interaction_graph/README.md
7. Earlybird Light Ranker README. https://github.com/twitter/the-algorithm/blob/main/src/python/twitter/deepbird/projects/timelines/scripts/models/earlybird/README.md
8. CR-Mixer README. https://github.com/twitter/the-algorithm/blob/main/cr-mixer/README.md
9. Follow Recommendations Service README. https://github.com/twitter/the-algorithm/blob/main/follow-recommendations-service/README.md
10. Twitter / X, `the-algorithm-ml` repository, Heavy Ranker README. https://github.com/twitter/the-algorithm-ml/blob/main/projects/home/recap/README.md

**Official blog and papers**

11. Twitter Engineering, "Twitter's Recommendation Algorithm" (31 March 2023). https://blog.twitter.com/engineering/en_us/topics/open-source/2023/twitter-recommendation-algorithm
12. El-Kishky et al., "TwHIN: Embedding the Twitter Heterogeneous Information Network for Personalized Recommendation", KDD 2022. https://arxiv.org/abs/2202.05387
13. "SimClusters: Community-Based Representations for Heterogeneous Recommendations at Twitter", KDD 2020 (linked from the SimClusters README). https://www.kdd.org/kdd2020/accepted-papers/view/simclusters-community-based-representations-for-heterogeneous-recommendatio

**Context on later changes**

14. xAI / X, `x-algorithm` repository (newer For You code, README only skimmed). https://github.com/xai-org/x-algorithm
