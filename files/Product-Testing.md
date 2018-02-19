##### Create Game[[#1]](../issues/1) :- (Done)
	Appearance : Page
	Should contain :  1.Heading “Create Game”
                      2.Dropdown (of numbers from 3-6)
                      3.Create game button (leads to enrolling game)
	Should be provided : Number of players (integers)

##### Join Game[[#2]](../issues/2) :- (reopened)
	Appearance : Page (in create game page)
	Should contain :  1.Heading “Join Game”
		          2.Input box (for Game Id)
		          3.Join game button (leads to enrolling game)
	Should be provided : Game id (should be valid)
	Need : should be in join game tab while showing message to player

##### Enrolling Game[[#4]](../issues/4) :- (Done)
	Appearance : Popup (on create game page)
	Should contain :  1.Input box (for player game)
	       	          2.proceed button (leads to waiting)
	Should be provided : 1.Player name (should be valid)
	Need : 1.To lead to waiting page for every player
	       2.Should show player name

##### Waiting[[#3]](../issues/3) :- (Done)
	Appearance : Page
	Should contain : Game id and Game link and player name
	Need  : Game id (should be assigned to that game) and Game link (should lead to join page of game)

##### Show number of players joined[[#26]](../issues/26) :- (Done)
	Appearance : Page (on waiting page)
	Should contain : Number of players joined of total

##### Board[[#5]](../issues/5) :- (Done)
	Appearance : Page
	Should contain : Board with rooms, path and starting positions of characters, player name and character name

##### Restrict extra players to join game[[#27]](../issues/27) :-(Done)
	Appearance : Page (on create game page)
	Should contain : message (to player that "expected number of players joined and ask to create new game")

##### Restrict to join again[[#28]](../issues/28) :- (Done)
	Appearance : current page
	Need : should redirect the player to current page that user in

##### Player details [[#30]](../issues/30) :- (Done)
	Appearance : board page
	Should contain : names of the all players(should be according to turn), assigned character and token color assigned to the player

##### Show player's turn [[#9]](../issues/9) :- (Done) (recheck after completion of `pass player’s turn`)
	Appearance : board Page
	Need : should highlight current player and should give message about turn

##### Show board status [[#8]](../issues/8) :- (Done) (recheck after completion of `move token` and `roll dice`)
	Appearance: board page
	Should contain : current position of every player

##### Select murder combination [[#23]](../issues/23) :- (Done)
	Appearance : None
	Need : should select one from each type and should store it for feature use

##### Roll dice [[#6]](../issues/6) :-
	Appearance: Board page
	Should contain : Dice for current player and should not for other players
	Need :1.Should show dice value to current player
		  2.Should allow only once to roll dice
