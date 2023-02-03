HandID together with Seat is the primary key of this table. The columns give totals for the 4 secured pots in a hand of holdem. PreFlop, PreTurn, PreRiver and Post River, The naming prefix for these segments is "PF_","PT_","PR_", and "PoR_" respectively.

<p>	HandID	: A unique identifier for each hand of cards</p>
<p>	TourneyID : An identifier of the tournament that the hand belongs to	</p>
<p>	Seat	: the numerical value of the seat a player is in [1-9]</p>
<p>	Player : The handle of the player playing cards	</p>
<p>	Button : The dealer button seat for the hand	</p>
<p>	Ante : the amount of ante in play chips for the hand.	</p>
<p>	Flp_ID: The sequence number of the flop transaction.	</p>
<p>	Trn_ID: The sequence number of the turn transaction.	</p>
<p>	Rvr_ID: The sequence number of the river transaction.	</p>
<p>	End_ID: The maximum sequence number of the hand.	</p>
<p>	PF_Running: Table holding place for active transactions.	</p>
<p>	PF_Comit: Amount of play chips secured in the pot for the next round of betting	</p>
<p>	PF_Rse	: Amount of raise in play chips by player.</p>
<p>	PF_AllIN: Indicator value for if a player is all-in.	</p>
<p>	PF_Fold	: Indicator value for if a player folds.</p>
<p>	PF_Award : Amount of play chips awarded to a player.	</p>
<p>	PF_Uncalled : Amount of uncalled bet returned to a player	</p>
<p>	PT_Running	</p>
<p>	PT_Comit	</p>
<p>	PT_Rse	</p>
<p>	PT_AllIN	</p>
<p>	PT_Fold	</p>
<p>	PT_Award	</p>
<p>	PT_Uncalled	</p>
<p>	PR_Running	</p>
<p>	PR_Comit	</p>
<p>	PR_Rse	</p>
<p>	PR_AllIN	</p>
<p>	PR_Fold	</p>
<p>	PR_Award	</p>
<p>	PR_Uncalled	</p>
<p>	PoR_Running	</p>
<p>	PoR_Comit	</p>
<p>	PoR_Rse	</p>
<p>	PoR_AllIN	</p>
<p>	PoR_Fold	</p>
<p>	PoR_Award	</p>
<p>	PoR_Uncalled	</p>