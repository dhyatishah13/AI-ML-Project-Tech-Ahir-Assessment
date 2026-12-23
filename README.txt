# Duplicate Listing Finder

## Project Overview
This project identifies duplicate product listings from a dataset of 500 product listings.

The main objective is to group listings that belong to the same product while avoiding incorrect matches between different product models and variants.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- TF-IDF Vectorization
- Cosine Similarity
- Google Colab

## Methodology
1. Loaded and explored the product listing dataset.
2. Combined brand, category, title, and product details.
3. Extracted product features such as model numbers, specifications, colors, sizes, and variants.
4. Applied TF-IDF vectorization to convert text into numerical features.
5. Calculated cosine similarity between product listings.
6. Used conflict checks to avoid matching products with different models or specifications.
7. Grouped duplicate listings and generated unique group IDs.

## Output
The project generates a CSV file named `groups.csv` containing:
- `id`: Product listing ID.
- `group_id`: Group assigned to the listing.

Listings belonging to the same product are assigned the same group ID.

## Project Files
- `Duplicate_Listing_Finder.ipynb` – Python implementation.
- `groups.csv` – Final duplicate grouping output.
- `README.md` – Project documentation.

## Conclusion
This project uses text similarity and product feature matching to identify and group duplicate product listings while reducing false matches.
