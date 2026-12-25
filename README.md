# dahype-aiml-task
# Dahype AI/ML Intern Task

Submission by Vatsal.

- `Task1_Submission.md`: how Twitter/X's For You feed works (write-up and architecture diagram).
- `Dahype_AI_ML_Task.ipynb`: Task 1 summary plus Task 2, a sphere recommender built on MovieLens latest-small.

Task 2 in short: movies are spheres and ratings are joins. I compare a popularity baseline, item-item collaborative filtering, ALS matrix factorisation, a content-based model and a blend, using a per-user time split. On the test set the blend gets about 50% higher NDCG@10 than popularity. The notebook also covers new users, new spheres and friends, and lists the limitations.

The notebook runs top to bottom in 2 to 3 minutes and downloads the data itself.
Open in Colab: https://colab.research.google.com/github/vatsal-creator/dahype-aiml-task/blob/main/Dahype_AI_ML_Task.ipynb
