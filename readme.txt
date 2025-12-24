Poster_Link: URL link to the official movie poster image.
Series_Title: Title of the movie.
Released_Year: Year when the movie was officially released.
Certificate:Age certification of the movie, indicating the appropriate audience.
Runtime: Duration of the movie in minutes.
Genre: Movie genre(s). A movie may belong to multiple genres (e.g. Action, Drama).
IMDB_Rating: Average IMDb user rating of the movie (scale from 0 to 10).
Overview: Short plot summary describing the movie storyline.
Meta_score: Metacritic score based on critics’ reviews (scale from 0 to 100).
Director: Name of the movie’s director.
Star1: Main leading actor/actress of the movie.
Star2: Second leading actor/actress.
Star3: Third leading actor/actress.
Star4: Fourth leading actor/actress.
No_of_Votes: Total number of user votes received on IMDb.
Gross: Total worldwide box office revenue of the movie (in US dollars).

Exploratory Data Analysis (EDA)

The following analyses were performed:

Dataset shape and structure

Missing values analysis

Distribution of IMDb ratings

Distribution of movie runtimes

Genre frequency analysis

Relationship between ratings, votes, and metascore

Visualization using histograms, bar charts, and correlation heatmaps

Data Cleaning

Data cleaning steps included:

Converting numeric columns to proper data types

Cleaning the Gross column by removing commas and converting to numeric

Handling missing values

Removing invalid or inconsistent values

Dropping unnecessary columns when required

Important note about Gross column
Missing values in the Gross column were not filled because revenue data is not missing at random. Filling such values could introduce bias into the analysis.

Feature Engineering

New features were created to enrich the dataset:

Movie runtime converted to numeric minutes

Genre count per movie

Indicator feature showing availability of gross revenue

Categorization of movies based on IMDb rating levels

These features help improve further analysis and potential machine learning tasks.

Conclusions

Most movies have IMDb ratings between 7 and 9

Drama is the most common genre

Movies with higher vote counts tend to have higher ratings

Gross revenue data is incomplete and should be used carefully

The dataset is suitable for exploratory analysis and basic modeling