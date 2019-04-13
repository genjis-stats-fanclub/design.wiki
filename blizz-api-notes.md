## Base Path

All routes listed below are based upon the base path **https://api.overwatchleague.com**.

## **/stats/players**

Returns all players depending on passed query params.

### **Request**

- Request Type: GET
- Query Params:
  - stage_id: "regular_season" | "postseason"
  - season: 2018 | 2019

### **Response**

```typescript
{
  data: [
    {
      playerId: number;
      teamId: number;
      role: "offense" | "support" | "tank";
      name: string;
      team: "ATL" | "BOS" | "CDH" | "DAL" | "FLA" | "GLA" | "GZC" | "HOU" | "HZS" | "LDN" | "PAR" | "PHI" | "SHD" | "SFS" | "TOR" | "VAN" | "WAS";
      eliminations_avg_per_10m: number;     // Decimal (ex. 19.802417240666667)
      deaths_avg_per_10m: number;           // Decimal (ex. 3.8020641102079997)
      hero_damage_avg_per_10m: number;      // Decimal (ex. 6786.806857094964)
      healing_avg_per_10m: number;          // Decimal (ex. 0.20422892074391497)
      ultimates_earned_avg_per_10m: number; // Decimal (ex. 2.6403222987555557)
      final_blows_avg_per_10m: number;      // Decimal (ex. 5.333451043486223)
      time_played_total: number;            // Decimal (ex. 22724.49845546484)
    }
  ]
}
```

## **/players/{playerId}**

Returns details for a specific player. This also returns the full info on player teams.

```typescript
{
    data: {
        player: {
            id: number;   // playerId
            availableLanguages: [
                "en",
                "ko",
                "zh-cn"
            ];
            handle: string; // name.number (i.e. "ado.1587")
            name: string;
            homeLocation: string; // city? (i.e. "Chungju")
            accounts: [
                {
                    id: number;
                    competitorId: number;   // playerId
                    value: string;          // Social media URL (i.e. https://twitter.com/OW_Ado)
                    accountType: "TWITTER" | "TWITCH";
                    isPublic: boolean;
                }
            ];
            game: "OVERWATCH",
            attributes: {
                heroes: string[];           // Hero names (i.e. ['doomfist', 'genji', 'pharah'])
                player_number: number;      // Jersey number
                preferred_slot: strig;      // A number in a string (i.e. "5")
                role: "offense" | "support" | "tank";
            },
            attributesVersion: "1.0.0";
            familyName: string;             // Last Name
            givenName: string;              // First Name
            nationality: "KR";
            headshot: string;               // URL of player portrait

            // TODO Team type matches structure of /teams/{team id} - create type?
            teams: [
                {
                    team: {
                        id: number;
                        availableLanguages: [
                            "en",
                            "ko",
                            "zh-cn"
                        ];
                        handle: string;         // name.number (i.e. "washington.8916")
                        name: string;           // Team name
                        homeLocation: string;   // Team city (i.e. "Washington, DC")
                        primaryColor: string;   // Hex color code (i.e. "990034")
                        secondaryColor: string; // Hex color code (i.e. "003768")
                        accounts: [
                            {
                                id: number;
                                competitorId: number; // team.id
                                value: string;        // Social media URL
                                accountType: "TWITTER" | "INSTAGRAM" | "FACEBOOK";
                                isPublic: boolean;
                            },
                        ],
                        game: "OVERWATCH";
                        attributes: {
                            "team_guid": "0x0D70000000000053"
                        };
                        attributesVersion: "1.0.0",
                        divisions: [
                            {
                                competitor: {
                                    id: number;   // team.id
                                };
                                division: {
                                    id: number;
                                }
                            }
                        ],
                        abbreviatedName: string;  // 3 letter team abbreviation (i.e. "WAS")
                        addressCountry: string;   // Country code (i.e. "US")
                        logo: string;             // URL
                        icon: string;             // URL
                        secondaryPhoto: string;   // URL
                        type: "TEAM"
                    },
                    player: {
                        id: number;   // playerId
                        type: "PLAYER"
                    },
                    flags: []
                }
            ],
            type: "PLAYER"
        }
    },
    meta: {}
}
```

### **Response**

## **/teams/{team id}**

### **Response**

```
	id: unique identifier (int)
	availableLanguages: ????
	handle: probably the ingame name of the team account
	name: team's name
	description: the team name again?????
	homeLocation: base city
	primaryColor: hex code for primary color
	secondaryColor: hex code for secondary color (i think this is away jersey cause valiant is white)
	accounts: list of various social medias for the team
	game: literally just "OVERWATCH"
	attributes: dic with 4 keys
		city: obvious
		hero_image: ???? (i've only seen null)
		manager: ???? (i've only seen null)
		team_guid: some id for the team? idk
	attributesVersion: ???? just seen "1.0.0"
	abbreviatedName: obvious LUL
	addressCountry: 2 letter country code i think?
	logo: link to .png of logo (not even transparent wtf)
	icon: link to .svg of logo
	players: list of players for team
		players are formatted like the player object before
		have additional attribute:
		hometown: null again???
		for some reason the heroes attribute includes link to logos for mobile?
	secondaryPhoto: another link to a .svg
	type: "TEAM"
	placement: 1 (int)
	advantage: 0 (int)
	ranking: dictionary
		matchWin
		matchLoss
		matchDraw
		matchBye
		gameWin
		gameLoss
		gameTie
		gamePointsFor: ???
		gamePointsAgainst: ???
		comparisons: list of tie breakers
			0:
				key: "MATCH_DIFFERENTIAL"
				value: matchWins minus matchLoss and maybe matchDraw?(int)
			1:
				key: "MATCH_GAME_DIFFERENTIAL"
				value: gameWin minus gameLoss (int)
			2:
				key: "GAME_HEAD_TO_HEAD_DIFFERENTIAL"
				value: ???? all the ones i've seen say null
			3:
				key: "MATCH_HEAD_TO_HEAD_DIFFERENTIAL"
				value: ???? more null
			4:
				key: "ADVANTAGE"
				value: i assume the above advantage variable
		streak: string for example "W2" for 2 win streak or "L3" for 3 loss streak
		streakNum: the number from the above streak (int)
	schedule: list of the matches
		matches formatted like matches below
	aboutUrl: link to overwatchleague.com/teams ????


/players/{player id}
	data: (dictionary)
		id
		availableLanguages
		handle
		name
		homeLocation
		accounts
		game (LUL)
		attributes:
			player_number: jersey number (int)
			heroes: list of signature heroes
			preferred_slot: i assume where the show up in the UI
			role: offense,support,flex?,tank
		attributesVersion: "1.0.0"???
		familyName: last name
		givenName: first name
		nationality: two digit country code
		headshot: link to headshot
		type: "PLAYER"
		flags: [] (literally that's it for sbb)
		teams: list of teams
			each team formatted like above
			for some reason this one includes more info????
			divisions: list
				0: dic
					competitor: dic
						id: team id
					division:
						id: division id? outlaws is 80
				1:
					competitor:
						id: team id
					division:
						id: a different id? outlaws is 61
			player:
				id: this players id?
				type: "PLAYER" thank you blizzard, very cool
			flags: empty list?
		type: "PLAYER" thank you blizzard, very cool
	meta: empty dic?


/matches (these are only concluded matches i think?)
	content: massive list of matches
	totalElements: number of matches? int
	last: ???? true????
	totalPages: ???? 1??? int
	numberofElements: i assume per page int
	size: page size? 500 int
	number: ???? 0??? int
	sort: ???? null???
	first: ???? true???
match data:
	id: match id
	competitors: list of teams with no new information
	scores: list [first team above wins, second team above wins]
	THE FOLLOWING ARE PLAYOFF MATCHES ONLY
	round: (i assume for playoffs) int
	ordinal: no clue?? int
	winnersNextMatch: match id for next match
	winnerRound: round for next match
	winnerOrdinal: i think this is bracket position?
	bestOf: how many its out of int
	OK NOW WE'RE BACK TO NORMAL
	conclusionValue: number of matches without tie breaker? int
	conclusionStrategy: "BEST_OF" or "MINIMUM"
	winner: team that won (as under /teams/{team id})
	home: ???? null???
	state: "CONCLUDED" or "PENDING" probably a "LIVE" as well?
	status: "CONCLUDED"
	statusReason: ???? "NORMAL"???
	attributes: {}
	games: list of games
		game data:
			id: i have no idea where this is used? but its different for each game
			number: if its first or second or third...
			points:
				0: number of points for team 0
				1: number of points for team 1
			attributes:
				build: OW version number? int
				instanceID: not a fucking clue
				map: map name
				mapGuid: some id for the game
				mapScore: dic
					team1: team 0 above
					team2: team 1 above
			attributesVersion: '0.5.0'?????? why is this behind??????
			players: a dumb list i don't want to describe
			state: this is only important if you're tracking a live match
			status: same as above
			statusReason: not a clue
			stats: null???
			handle: i have no idea what this is
			match:
				id: match id
	clientHints: []?????
	bracket: fuck it here's an example
		id	4671
		matchConclusionValue	4
		matchConclusionStrategy	"MINIMUM"
		winners	8
		teamSize	6
		repeatableMatchUps	0
		stage	THIS THING IS DUMB AS FUCK WHY IS THERE SO MUCH HERE
		type	"OPEN_MATCH"
		clientHints	[]
		advantageComparing	"AFTER_MATCH"
		thirdPlaceMatch	false
		allowDraw	false
	dateCreated: epoch date for when match was added
	flags: []?????
	handle:
	competitorStatus:list where both say normal idk
	timeZone: obvious
	actualStartDate: epoch for start
	actualEndDate: epoch for end
	startDate: i assume approximate epoch
	endDate: approximate epoch
	showStartTime: true?
	showEndTime: true?

/schedule
```
