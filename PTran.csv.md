ID: This is an integer counter that is unique to each record and is a sequential increment for each poker record
HandID: A unique value for each poker hand, start to finish
TourneyID: A unique value for each tourney
Player: The name of the poker player
Seat: The seat number that the poker player is acting from. [1-9]
PType: The identifying transaction for the record. For list of values see [[PTrans.csv|PTrans.csv]]
Amount: The amount of poker chips in the transaction
Final: In the case of a raise, the total amount of all the action.
Scrape: A pull of the unparsed data from the record.
Button: The dealer button in the hand. [1-9]
Flp: The ID of the flop transaction in the hand. 0 is default value for no flop.
Trn: The ID of the Turn transaction in the hand. 0 is default value for no turn.
Rvr: The ID of the River transaction in the hand. 0 is default value for no river.
Seg: The segment of the hand transactions. 1 is to flop, 2 is to turn, 3 is to river, and 4 is post river