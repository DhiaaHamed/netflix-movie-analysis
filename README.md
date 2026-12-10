# Netflix Movie Duration Analysis


A Python exploratory data analysis project investigating movie duration by release year, with genre highlighting to help interpret shorter films.


[![Validate notebook](https://github.com/DhiaaHamed/netflix-movie-analysis/actions/workflows/validate.yml/badge.svg)](https://github.com/DhiaaHamed/netflix-movie-analysis/actions/workflows/validate.yml)


[Open in Google Colab](https://colab.research.google.com/github/DhiaaHamed/netflix-movie-analysis/blob/main/notebook.ipynb) · [View notebook](notebook.ipynb)


**Author:** Dhiaa Hamed  
**Tools:** Python, pandas, Matplotlib, Jupyter Notebook


## Project overview


Do movies in this Netflix dataset appear to be getting shorter? This notebook filters the catalogue to movies, identifies titles shorter than 60 minutes, and visualises duration against release year. Children's films, documentaries and stand-up titles are highlighted separately.

## Key findings

- The catalogue has **7,787 entries**, of which **5,377 are movies**. **420 movies** run under 60 minutes.
- **330 of those 420 short movies (79%)** are Documentaries (151), Children (107) or Stand-Up (72). The chart highlights these genres separately.
- **The scatter plot alone does not show that movies are getting shorter.** It does not account for genre mix, the uneven number of titles per year or which films Netflix chose to carry.
- **Next step:** compare yearly medians and sample sizes, look at trends within each genre, and quantify the uncertainty.
