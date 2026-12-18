# Letterboxd Watchlist Randomizer

## Description
A Python application that helps users choose movies from their Letterboxd watchlist. The program randomly selects a movie, allows users to record ratings and comments, and keeps track of watched and unwatched movies.

## Features
- Import movie watchlists from CSV files.
- Randomly select a movie from the watchlist.
- Rate watched movies on a 1–5 star scale.
- Write personal comments and reviews.
- Separate watched and unwatched movies.
- Keep track of movie selections and ratings.

## Technologies Used
- Python
- CSV file handling
- Git and GitHub

## How to Run
1. Download or clone the repository.
2. Make sure Python is installed.
3. Place your exported Letterboxd watchlist CSV file in the project folder.
4. Run the main Python program.

## Project Structure
    letterboxd-randomizer/
    ├── main.py
    ├── movies.py
    ├── test_movies.py
    ├── watchlist.csv
    └── README.md

## Basic Claims
- **B1.** This README explains the program, its data, how to run it, and its claims.
- **B2.** The menu features described above work with both Letterboxd exports. Ratings and comments are still there after restarting.
- **B3.** Pending. The Python modules and functions have docstrings. A clean `ruff check` run still needs verification.
- **B4.** Functions such as `load_csv()`, `list_remaining()`, and `random_pick()` take arguments and return results.
- **B5.** `random_pick()` uses an `if` statement to check whether any unwatched movies are available.
- **B6.** The `while` loop in `main()` keeps the menu running until the user exits.
- **B7.** `load_csv()` reads movie data and `save_csv()` writes it to `movies.csv`.
- **B8.** `display_movies()` prints a numbered list with titles and years. It displays ratings and comments when they are available.
- **B9.** Each movie dictionary lets functions look up and update fields such as `watched`, `rating`, and `comment`.
- **B10.** Pending. All eight tests in `test_movies.py` passed when run directly in Python. A passing `pytest` run still needs verification.
- **B11.** Accident with losing laptop made commits more difficult to do, but attempts were made.
- **B12.** The movie collection is a list of dictionaries, one for each movie.

## Intermediate Claims
- **I13.** `choose_movie()` and `review_movie()` use `int()` to convert typed input to numbers.
- **I21.** `review_movie()` lets the user retry an invalid rating, and `main()` can start without a saved `movies.csv`.
- **I23.** `random_pick()` calls `list_remaining()` before choosing a movie.
- **I34.** `random_pick()` uses `random.choice()` to select an unwatched movie.
- **I38.** `choose_movie()` uses `.strip()` to remove surrounding spaces from the search input.
- **I42.** `list_watched()` and `list_remaining()` use list comprehensions to filter movies.
- **I45.** `load_csv()` reads rows with `csv.DictReader`.
- **I47.** `main()` combines the data from `watchlist.csv` and `watched.csv` into one movie list.
- **I49.** `save_csv()` uses `csv.writer()` to save the collection.
- **I50.** `test_movies.py` has a test for each of the eight functions in `movies.py`.
- **I51.** The tests cover normal inputs and edge cases, including an empty watchlist, a single unwatched movie, and ratings outside 1 to 5.
- **I52.** The tests use short lists and small CSV samples written in the test file.

## Future Improvements
- Add a graphical user interface.
- Include additional movie filtering options.
- Allow users to view statistics about their watched movies.
- Improve movie recommendation functionality.

## Author
Matias Corvalan
