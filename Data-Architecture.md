# The Pipeline Flow
We use a decoupled architecture to ensure that a failure in one stage doesn't corrupt the entire system.
1. Raw Layer (Bronze): fetcher.py pulls immutable JSON from the Football-Data.org API.
2. Processed Layer (Silver): transformer.py cleans the data, handles nulls, and flattens nested JSON.
3. Curated Layer (Gold): The final CSV is stored in AWS S3, ready for SQL analysis.

# Transformation Logic
We calculate the "Top 4 Probability" using a simple weighted formula:

$$P = \frac{(Points \times 0.7) + (GoalDifference \times 0.3)}{GamesPlayed}$$

