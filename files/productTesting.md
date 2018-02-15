##### Create Game :-
	Appearance : Page
	Should contain :  1.Heading “Create Game”
                      2.Dropdown (of numbers from 3-6)
                      3.Create game button (leads to enrolling game)
	Should be provided : Number of players

##### Join Game :-
	Appearance : Page (in create game page)
	Should contain :  1.Heading “Join Game”
		          2.Input box (for Game Id)
		          3.Join game button (leads to enrolling game)
	Should be provided : Game id (should be valid)

##### Enrolling Game :-
	Appearance : Popup (on create game page)
	Should contain :  1.Input box (for player game)
	       	          2.proceed button (leads to waiting)
	Should be provided : 1.Player name
		    2.Should lead to waiting page for every player

##### Waiting :-
	Appearance : Page
	Should contain : Game id or Game link
	Should be provided : Game id or Game link needs to take to join game page

##### Show number of players joined :-
	Appearance : Page (on waiting page)
	Should contain : Number of players joined of total
	Should be provided :Total is the number of players that is given while creating game and joined players are the players that joined till that time


##### Board :-
	Appearance : Page
	Should contain : Board with rooms,path and starting positions of characters
