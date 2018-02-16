##### Create Game[[#1]](../issues/1) :-
	Appearance : Page
	Should contain :  1.Heading “Create Game”
                      2.Dropdown (of numbers from 3-6)
                      3.Create game button (leads to enrolling game)
	Should be provided : Number of players (integers)

##### Join Game[[#2]](../issues/2) :-
	Appearance : Page (in create game page)
	Should contain :  1.Heading “Join Game”
		          2.Input box (for Game Id)
		          3.Join game button (leads to enrolling game)
	Should be provided : Game id (should be valid)

##### Enrolling Game[[#4]](../issues/4) :-
	Appearance : Popup (on create game page)
	Should contain :  1.Input box (for player game)
	       	          2.proceed button (leads to waiting)
	Should be provided : 1.Player name (should be valid)
	Need : 1.To lead to waiting page for every player
	       2.Should not allow joined player to join again

##### Waiting[[#3]](../issues/3) :-
	Appearance : Page
	Should contain : Game id and Game link and player name
	Need  : Game id (should be assigned to that game) and Game link (should lead to join page of game)

##### Show number of players joined[[#26]](../issues/26) :-
	Appearance : Page (on waiting page)
	Should contain : Number of players joined of total

##### Board[[#5]](../issues/5) :-
	Appearance : Page
	Should contain : Board with rooms, path and starting positions of characters, player name and character name
