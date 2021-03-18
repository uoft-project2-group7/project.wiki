# Main Concept

- Fantasy NHL app - draft players for fun!
- Select from a pool of players for each position
- Everyone picks their team of 6, fill all positions
- Track stats and assigns points based on players' results
- Track each player's rankings in a global leaderboard

# APIs


- Player information and stats: https://github.com/dword4/nhlapi
- Player headshots: https://www.reddit.com/r/hockey/comments/f4d361/nhl_api_player_images/

# Handlebar Templates

- header
- nav
- footer
- aside
  - upcoming games
  - ads?

# Pages
![Rough mockup of how our pages will look like.](https://user-images.githubusercontent.com/11519585/111709562-32f14080-881e-11eb-8f06-96592e792835.png)

## Main

- explanation on what the app does
- top fantasy teams
- call to action (to sign up!)

## Login

- username / email / password
- fantasy name
  - team image (if we have time)

## Team Creation

- headshots and names to pick for each position

## Leaderboard

- classic leaderboard with fantasy team name, player, and points (in descending order)

## Profile

- how many points
- who they picked (if they're logged in)
- historical information (past five games)
- rotating score changes (marquee gang)

# Database

User

- username
- email
- password
- team_id

Fantasy Teams

- id
- teamName
- pos1_id
- pos2_id
- pos3_id
- pos4_id
- pos5_id
- goalie_id

Player

- id
- fullName
- position
- goals
- assists
- points

Goalie

- id
- fullName
- wins (+3)
- goalsAgainst (-1)
- saves (+0.2)
- shut-outs (+2)