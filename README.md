# 🎮 GameFinder

My app helps gamers on a budget decide which Steam games to purchase by comparing prices, ratings and playtime to find the best value.

> A course project for **MIST 4600: Computer Programming in Business** at the University of Georgia's Terry College of Business (Fall 2026).

## 🎯 Problem
With so many choices at so many price points, it can be hard for budget gamers to know what Steam games are worth picking up. GameFinder lets them compare game ratings, prices and playtime to find the games that offer the most value.

## 🕹️ What it does
My app answers three questions: 
1. **Genre and budget:** Which highly rated games fit the genre and budget the gamer types in?

   GameFinder sorts games by their genre and price and then ranks them based on positive reviews.
   
2. **Playtime value:** Which games offer the most hours of play for their price?

   GameFinder divides the average playtime by price to find games that give you more playtime for your money.
   
3. **Positive reviews:** Which games have the highest percentage of positive reviews within the gamer's budget?

   GameFinder finds affordable games and sorts them from the highest percentage of positive reviews to the lowest percentage of positive reviews.

### 🏅GameFinder's Final Picks

This feature takes into account the genre, budget, good reviews, and value for time played, thereby suggesting three games to the gamer. In this way, there is no need to consider all the factors individually, but one can easily make the right choice using this feature.


### ⭐️ GameFinder at a Glance
| Feature | What it helps you find |
|---|---|
| 💰 Budget Filter | Games that fit your budget |
| ⭐️ Positive Reviews | Games with high ratings from players |
| ⏱️ Playtime Value | Additional gameplay for your money |
| 🎮 Genre Search | Games that match your preference |
| 🛒 CheapShark Deals | Recent sales and discount prices |

## 📊 Data
The [Steam Games Dataset](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset) on Kaggle, collected in March 2025. The dataset is shared under the MIT License by its creator, artermiloff. This repo uses `steam_games.csv`, a smaller file made for the course: the 1,000 games with the most reviews.

The dataset contains details about game titles, costs, genres, favorable reviews, and average playtime. Using this data, I was able to compare games and assist people in locating reasonably priced choices with high ratings and worthwhile playtime.

## 🛠️ Built with
- Python: To set up the class and functions.
- Pandas: For sorting, filtering, and comparing game data
- Google Colab: To develop and execute my code
- GitHub: To save and share my work
- CheapShark API: To compare sale prices and find more recent game discounts.

## 🚀 How to run it
1. Go to Google Colab and open GameFinder.ipynb
2. Confirm that steam_games.csv is uploaded to your Google Drive.
3. Click **Runtime** → **Run all**
4. When requested, grant access to Google Drive.
5. Check the results for recommendations for genres, playtime, and good reviews.
6. The CheapShark API will show Batman game discounts of $20 or less.

## 🏆 Example output
Here are a few of the actual results from my GameFinder notebook using a **$20 budget**

⭐️ **Highest Positive Reviews**

This function displays the five games that have the highest percentage of positive reviews that are in my budget.

| Game | Price | Positive Reviews |
|---|---|---|
| HoloCure – Save the Fans! | Free | 99% |
| People Playground | $9.99 | 98% |
| Vampire Survivors | $4.99 | 98% |
| OneShot | $9.99 | 98% |
| VPet-Simulator | Free | 98% |

**This shows some of the highest-rated games are affordable or even free!**

⏱️ **Best Playtime For Your Money** 

| Game | Price | Hours per Dollar |
|---|---|---|
| Killing Floor 2 | $2.99 | 182.68 |
| Age of History II | $4.99 | 70.12 |
| Cookie Clicker | $4.99 | 61.86 |

**This shows that a cheaper game can give a lot of gameplay for time the money spent**

🏎️ **Highest-Rated Sports Games Under $20**
| Game | Price | Positive Review |
|---|---|---|
| CarX Drift Racing Online | $14.99 | 95% |
| SpeedRunners | $14.99 | 94% |
| Football Manager 2021 | Free | 93% |
| Assetto Corsa | $19.99 | 92% |
| Golf It! | $8.99 | 90% |

**I found that out of the five sport games displayed, CarX Drift Racing Online received the highest percentage of positive reviews.**

🛒 **CheapShark API: Game Deals**

I used the CheapShark API to find Batman games that were on sale for $20 or less.

| Game | Sale Price |
|---|---|
| Batman: Arkham Bundle | $16.45 |
| LEGO Batman: The Videogame | $3.00 |
| LEGO Batman 2: DC Super Heroes | $3.29 |

**I discovered that I can find more recent game deals that meet my budget thanks to the API**

*Note: The historical prices for my Steam dataset are from March 2025. Prices offered through CheapShark sales fluctuate through time.*

### 🏅 GameFinder's Final Picks
Below are my top 3 Sports game recommendations for a $20 budget, displaying games with at least 80% positive reviews.

| Game | Price | Hours per Dollar |
|---|---|---|
| CarX Drift Racing Online | $14.99 | 1.92 |
| DiRT Rally 2.0 | $19.99 | 1.01 |
| Riders Republic | $7.99 | 0.93 |


## 🤖 AI Use Disclosure 
I used ChatGPT to help with parts of my code such as troubleshooting errors and when asking how I should make the tables for README. I reviewed and tested my code in Google Colab to make sure all my code was executed correctly.

## Author
Lakshmi Lokesh

University of Georgia - Terry College of Business

MIST 4600 | Fall 2026

