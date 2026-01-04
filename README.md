# Song and Artist Identification Model

This project provides a simple text-identification model that predicts the Song Title and Artist from a snippet of lyrics using the Spotify Million Song Dataset.

## Key Features

Text preprocessing (cleaning, tokenization, stop-word removal)

TF-IDF–based feature extraction

Nearest Neighbor search for similarity matching

Predicts:

🎶 Song Title

👤 Artist Name

📏 Similarity Distance score

## Technologies Used
- Python
- pandas
- scikit-learn
- re

## Project Structure
├── search_song.ipynb
├── requirements.txt
├── Spotify Million Song Dataset_exported.csv
└── README.md
## Usage
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Open `search_song.ipynb` in Jupyter Notebook or VS Code.
3. Run all cells to load the model.
4. Enter a lyrics snippet when prompted to identify the song and artist.

## Sample Output
Enter a lyrics snippet:
Making somebody happy is a question of give and take

Predicted Song   : Make Somebody Happy
Predicted Artist : Santana
Similarity Score : 0.4096
```

## Dataset
  The model uses `Spotify Million Song Dataset_exported.csv` (not included due to size).

## Notes
- The model is based on text similarity and may not be perfect for very short or ambiguous snippets.
- For best results, use a distinctive line from the song lyrics.
