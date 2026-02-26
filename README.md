# Book-Recommendation-System
A robust and scalable hybrid recommendation engine that combines Collaborative Filtering (SVD, Item-KNN) with Content-Based Filtering to deliver highly personalized book suggestions. This system is designed to overcome common challenges like the Cold-Start problem and Data Sparsity.

## Dataset 
- Combine [Goodreads-Books](https://www.kaggle.com/datasets/khanhdnguyen/goodreadss-books) dataset and the [Book-Crossing](https://www.kaggle.com/datasets/somnambwl/bookcrossing-dataset) dataset

## Architecture 
Hybrid Ensemble Architecture: Integrates three distinct algorithms:
- SVD (Singular Value Decomposition): Captures latent factors of users and items via Matrix Factorization.
- Item-Based KNN: Identifies similar items based on community rating patterns.
- Content-Based Filtering: Analyzes book metadata (Title, Author, Description, Genres) using TF-IDF and Cosine Similarity.
  ![download](https://github.com/user-attachments/assets/5e3043b0-ad7e-4dfc-8e9b-b4758da838f3)
