# Fun Runs 2K15 Technical Wiki

## NBA API

For the final phase, we were required to exercise the API of another group in a 'useful' way. The group's API we had to exercise was the NBA's. The NBA group created a database of all the teams and players for the respective seasons of 2012, 2013 and 2014. In their database they have the stats of every player, and team, for every season. These stats include the average points, blocks, assists, field goals, etc. per game. After doing some research, we stumbled upon the individual John Hollinger, Vice President of Basketball Operations for the NBA team, the Memphis Grizzlies. John Hollinger is also known for developing the player efficiency rating (PER), but due to its complex nature he later developed a simpler extension of it known as the Hollinger game score. The Hollinger game score attempts to quantify how impressive a player's performance was in a given game. We decided to exercise the API of the NBA team by calculating the Hollinger game score of every player for every season, and list the top five players of each team for every season, based on their score. However, after fiddling with the NBA API, we realized that accessing players of a specific team was much more complicated than the API illustrated and we decided to instead calculate the Hollinger game score for each team in every season, and then list the top 5 teams of each season.

## Hollinger Game Score
The formula to calculate the game score is as follows:
PTS + 0.4 * FG - 0.7 * FGA - 0.4*(FTA - FT) + 0.7 * ORB + 0.3 * DRB + STL + 0.7 * AST + 0.7 * BLK - 0.4 * PF - TOV

In order to calculate the score for every team we had to make a request to the API for the list of teams with `http://nbadb.ddns.net/api/teams`. We then created a JSON object using json.loads for that request. This object contains the team ID and the name only. We had to iterate through every season using a while loop and inside the while loop we iterated through every team in the JSON object. For every team we had to make a new API request to `http://nbadb.ddns.net/api/team/' + str(teamID) + '/season/'+ str(season)` and load that into a new JSON object. This new JSON object contained the stats required to calculate the score. After calculating the score we stored it into a dictionary that contained the team name as the key and the score as the value. This dictionary was then converted into a list of tuples that were sorted by the score. We then got the top 5 teams from this list and created a graph for every season.

## Critique of NBA API Website
<li><strong>What did they do well?<strong></li>
The team working on this API did a very good job of presenting the large amounts of data in an organized fashion. It was relatively easy to retrieve the needed data and encapsulate it as desired for our renovated exercise of this API.
<li><strong>What did we learn from their website?</strong></li>
Going to a team page prompts you to choose a season in order to pull the player list corresponding to that season. After doing so you are able to select another season without going back to the previous page and load another player list. We learned that it is doable to efficiently load different sets of data without having the user refresh the page

<li><strong>What can they do better?</strong></li>
The reason we had to rethink our first approach at how to exercise this API was due to how difficult and time consuming it was to correctly retrieve the players in a team for a specific season. The player objects have an attribute, team_id, but the team objects have no way of indicating which players belong to that team. In order to correctly match a player to a team, we had to first retrieve the list of all players and teams. Then we had iterate first through the players, then trough the teams in a nested loop, and check if the team_id in the player object matched the the team_id in the team object. This could have been avoided if the team object contained a list of all the id's for the players that belong to that team.

<li><strong>What puzzles us about their website?</strong></li>
From the main page, selecting a season will take you to a page that lists every team that played that season. However, selecting a team will then make you select a season again. The expected behavior is that choosing a team after selecting a season will take us to the team's player list for that season rather than have us select a season again.
