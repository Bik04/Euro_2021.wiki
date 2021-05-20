My goal for this project is to build a model that will be able to predict the winner of the 2021 UEFA Euro tournament. More than that, this model will be flexible in design. The model will allow us to compare any two countries, and it will tell us which country has the best chance to win that game.
Data science in sports is an ever growing field. Betting websites use data science to predict the outcome of every game. The bookies calculate the odds in such a way that they will always make more money than the gamblers on average over time. I will attempt to build my own model for the upcoming international tournament. Variations of this project have been done for a variety of different sporting events. The goal is the same, although the methods used vary greatly.
The three datasets that I used for this project are:
- UEFA-euro-2020-games.csv
- results.csv
- Euro_teams.csv
- country_coefficients.csv
The first two datasets I found from Kaggle. The third and fourth datasets I found on footystats.

I spend a lot of time on data exploration. I did some data data exploration where I looked at the relationship between goals scored and possession, and I found that the relationship was quite dodgy and it would be difficult to build a definitive model on that. Also, possession is not the best indicator of team strength because some teams have more effective forwards than others. I also looked at the historical results of a few teams like Belgium and Germany, and sorted them by wins, losses and ties.
	
The next step is data processing. I excluded all football games that happened prior to 1960. My reason for this was because football was a very different sport before 1960, and certain countries who used to be powerhouses (Sweden and Hungary) are no longer powerhouses. Also, if you look at football data prior to the World Wars, many countries like Austria-Hungary no longer exist. The first Euros tournament also took place in 1960. Likewise, 1960 was enough time for a new generation of young men to grow up into prime athletes after many young men across Europe were killed in the battlefields of WWII. That was my reason for picking 1960 as the cut-off date.

The next step is feature engineering. I created a join to merge the FIFA coefficient with every statistic about a team’s performance in the qualifiers. This was done to calculate the overall strength of a team. The formula I decided upon was multiplying the average expected goal difference by the points scored per game, and multiplying that value by the UEFA coefficient. With this formula, I took everything into account when measuring the strength of a team. Their performance in the qualifiers based on both the quality of their play and the quality of their results, as well as their overall performance over the last four years. Then I gave each country a binary rating of 0 or 1. If their ranking in my formula was high enough, I gave them a 1, and otherwise I gave them a zero. I then added that 1 onto all their historical results where they were located in the home game column. This was to boost the historical statistics of teams who performed well in my performance index. Although my ranking appeared to be binary (0 or 1), it was actually a float which I converted into an integer, which then rounded to either 1 or 0.

The model I decided upon was a logistical regression. My reasoning was that logistic regression performs well on smaller dimensionality datasets without overfitting. My sample size is smaller than most. Also, according to numerous sources and articles online, logistic regression is the preferred model used in sports data science.
	
**Round of 16**
* Belgium defeats Switzerland
* Italy defeats Austria
* France defeats Russia
* Croatia defeats Sweden
* Spain defeats Czech Republic
* Portugal defeats England
* Netherlands defeats Germany
* Switzerland defeats Denmark

**Quarter Finals**
* Belgium defeats Italy
* France defeats Croatia
* Spain defeats Portugal
* Netherlands defeats Denmark

**Semi Finals**
* Belgium defeats France
* Spain defeats Netherlands

**Final**
* Belgium defeats Spain

In my original presentation, my prediction was a final between Italy and England, with Italy as the winner. However, since then I have adjusted my parameters and came to the conclusion that Belgium will win. The reason is that my adjusted model puts more weight on recent form and qualifying performance, and less weight on historical results. Belgium is historically a small footballing nation, but they are currently on top of the FIFA coefficient rankings, and have some of the best performance score in the qualifiers (with a very high expected goal difference and points per game average).  On the other hand, historical giants like Germany and Italy have not gone as far in the tournament as one would expect because their current form (particularly Germany) has not been very good. In the case of Italy, they were unlucky to face Belgium in the quarter finals. In general, in general the countries with the better teams are expected to go further in my model, which is about what you would expect.

How can the model be improved in the future? It is very difficult to accurately predict the results of an international tournament. I looked at several data science projects on the 2018 World Cup. All predicted a winner of either Brazil or Germany, but the actual winner was France. Germany fell apart in the group stage and had a shocking tournament. There are too many factors that cannot be taken into consideration: form, luck, injuries, etc…

I believe that league seasons, a competition where each team tries to gather the most amount of points over a 38 game campaign, are significantly easier to predict than international tournaments. An aberration is significantly less likely to occur if the winner is decided by the best performance over 38 games instead of a single, do or die knockout game. That is why for the future direction of this model I have created, I will use it to predict league winners instead of tournament winners. A model like this, if designed properly, can be very effective in betting on sports. The bookies also use data science to regulate their odds, so it is up to the player to create a model that is better and more accurate than the models the bookies use.