# Netflix Content Recommendation using Clustering

A "more like this" recommender for the Netflix catalogue. It groups about 8,800 movies and TV shows into
clusters of similar titles, then suggests the closest titles from the same cluster. It uses only
information about the titles (genre, description, rating, country, length, age), not user ratings.

Built as a mini project for the Business Intelligence course (DSC402C-5) at Christ University, Bengaluru.

---

## Why I did this

Netflix has thousands of titles. Most people only see what is on their home screen, so a lot of good
content is never found. Big platforms solve this with user data (who watched what), but a new platform,
or a new title with no views yet, has no such data. That is the **cold-start problem**.

So the question we asked was: **can we recommend similar titles using only what we know about the titles
themselves?** Clustering suits this, because it finds groups without needing any labels. Two titles in
the same group should feel similar to a viewer.

We also wanted to compare two clustering methods, K-Means and Hierarchical clustering, and pick the
better one with numbers instead of picking one at random.

## The idea in one line

> Turn every title into a row of numbers that describes it → group similar rows → when someone picks a
> title, show the most similar titles from its group.

---

## What we did, step by step

| Step | Notebook | What happens |
|---|---|---|
| 1. Clean | `data_preprocessing.ipynb` | Fixed 3 rows where the duration had slipped into the rating column. Filled missing director, cast and country with "Unknown". Dropped 10 rows with no date added. Result: **8,797 titles**. |
| 2. Build features | `data_preprocessing.ipynb` | Turned each title into **124 numbers** (see below). |
| 3. Check | `processed_data_validation.ipynb` | Confirmed there are no missing values, no text columns and no infinite values. |
| 4. K-Means | `kmeans.ipynb` | Tried K = 2 to 14 with the elbow method and silhouette score. Chose **K = 12**. |
| 5. Hierarchical | `hierarchical_model.ipynb` | Ward linkage, dendrogram and silhouette score for K = 2 to 14. The best silhouette was at **K = 2**. |
| 6. Compare | `comparison.ipynb` | Compared both methods on cluster sizes, silhouette, genre purity and agreement (ARI, NMI), and picked the winner. |
| 7. Recommend | `demo.ipynb` | Working recommender: pick a title and get the 5 most similar titles from its cluster. |

### How a title becomes numbers (124 features)

| Feature group | Columns | Why |
|---|---|---|
| Description text | 50 | **TF-IDF** turns the plot description into word weights (5,000 words and word pairs). **Truncated SVD** squeezes that down to 50 columns, so the text does not swamp everything else. |
| Genres | 42 | One column per genre (a title can have several). |
| Age rating | 14 | One-hot: TV-MA, PG-13, and so on. |
| Main country | 11 | The top 10 countries plus "Other". |
| Numbers | 6 | Length compared with other titles of the same type, years since release, days since added, number of genres, number of countries, cast size. All scaled to the same range. |
| Type | 1 | Movie or TV show. |

Movies are measured in minutes and shows in seasons, so length is compared **within each type**. A 3-season
show and a 150-minute film both count as "long".

### How the recommendation works

1. Find the cluster of the title the user picked.
2. Take only the other titles in that cluster.
3. Rank them by **cosine similarity** (how closely their 124 numbers point the same way).
4. Return the top 5.

The cluster narrows the search to the right kind of content. The similarity score then picks the closest titles inside it.

---

## Results

| | K-Means (K = 12) | Hierarchical, Ward (K = 2) |
|---|---|---|
| Cluster sizes | 144 to 2,883 titles | 1,772 and 7,025 titles |
| Silhouette score | 0.029 | 0.064 |
| **Genre purity** (share of a cluster with its main genre) | **42%** | 31% |
| Agreement between the two (ARI / NMI) | 0.045 / 0.109 | |

**K-Means was chosen for the recommender.** Its clusters are more about one kind of content (higher genre
purity), and 12 groups are a usable size. Hierarchical scored higher on silhouette, but only because it
made two huge groups. "One of two halves of Netflix" is not a useful recommendation.

Some K-Means clusters are clearly themed. Cluster 9 is 91% documentaries. Cluster 1 is 80% TV shows,
mostly docuseries and comedies. Cluster 10 leans towards action and adventure. Others are broad
"international dramas and comedies" groups.

Sample output from `demo.ipynb`:

| You watched | We suggest |
|---|---|
| Secret Superstar | Dangal, Sakhi, Kuch Bheege Alfaaz, Jhankaar Beats, Luck by Chance |
| Black Mirror | Creeped Out, Social Distance, COMEDIANS of the world, Slasher, Dolly Parton's Heartstrings |
| Dino Hunt | Chef's Table: France, Behind Enemy Lines, NOVA: Eclipse Over America, Generation Iron 2, Trevor Noah: Afraid of the Dark |

<p>
<img src="images/1_kmeans_elbow.png" width="49%">
<img src="images/2_kmeans_silhouette.png" width="49%">
</p>

![Cluster sizes](images/4_cluster_sizes.png)
![PCA view of both clusterings](images/5_pca_comparison.png)
![Dendrogram](images/3_dendrogram.png)

### Being honest about the limits

- **The silhouette scores are low** (under 0.07). Real content does not form neat, separate groups:
  a "romantic comedy drama" sits between three genres. The elbow plot has no clear bend for the same reason.
- **Some recommendations are off.** "Dino Hunt" (a documentary) gets a stand-up special at number 5,
  because both sit in the big documentary and stand-up cluster. The features describe titles, not taste.
- **No real users tested it**, so we cannot say how many people would click the suggestions.
- **A new title needs the full pipeline** (clean, build features, scale) before it can be placed in a cluster.

---

## How to run it

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook
```

Run the notebooks in this order: `data_preprocessing` → `processed_data_validation` → `kmeans` →
`hierarchical_model` → `comparison` → `demo`. All outputs are already saved in `dataset/`, so you can
also open `demo.ipynb` straight away. Change `MY_TITLE` in it to try any title.

## Folder structure

```text
├── dataset/
│   ├── netflix_titles.csv                          # raw data (Kaggle)
│   ├── netflix_metadata.csv                        # cleaned titles, for display
│   ├── netflix_processed_features.csv              # 8,797 × 124 feature matrix
│   ├── netflix_clustered_results.csv               # titles + K-Means cluster
│   └── netflix_hierarchical_clustered_results.csv  # titles + hierarchical cluster
├── notebooks/
│   ├── data_preprocessing.ipynb
│   ├── processed_data_validation.ipynb
│   ├── kmeans.ipynb
│   ├── hierarchical_model.ipynb
│   ├── comparison.ipynb
│   ├── demo.ipynb
│   ├── kmeans_model.pkl, hierarchical_model.pkl, hierarchical_linkage_matrix.npy
├── images/                                         # charts used in this README
├── requirements.txt
└── README.md
```

## What I would do next

- Add viewing or rating data to make it a **hybrid** recommender (content + user behaviour).
- Use sentence embeddings for the descriptions instead of TF-IDF, so "detective" and "investigator" count as close.
- Try clustering methods that allow odd-shaped groups, such as DBSCAN or Gaussian Mixture Models.
- Put the demo in a small web app so anyone can try it without Jupyter.

## Tools

Python, pandas, NumPy, scikit-learn (TF-IDF, Truncated SVD, K-Means, Agglomerative Clustering, silhouette, ARI, NMI), SciPy (dendrogram), Matplotlib, Seaborn, Jupyter.

## Dataset

[Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) by Shivam Bansal on Kaggle:
8,807 titles listed on Netflix up to September 2021.

## Team

Built as a team course project. Repository maintained by **Tushaal Gadiya**, B.Sc. Data Science,
Christ University, Bengaluru ([GitHub](https://github.com/tushaalgadiya-hue)).
