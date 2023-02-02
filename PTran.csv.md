<p>ID: This is an integer counter that is unique to each record and is a sequential increment for each poker record</p>
<p>HandID: A unique value for each poker hand, start to finish</p>
<p>TourneyID: A unique value for each tourney</p>
<p>Player: The name of the poker player</p>
<p>Seat: The seat number that the poker player is acting from. [1-9]</p>
<p>PType: The identifying transaction for the record. For list of values see [[PTrans.csv|PTrans.csv]]</p>
<p>Amount: The amount of poker chips in the transaction</p>
<p>Final: In the case of a raise, the total amount of all the action.</p>
<p>Scrape: A pull of the unparsed data from the record.</p>
<p>Button: The dealer button in the hand. [1-9]</p>
<p>Flp: The ID of the flop transaction in the hand. 0 is default value for no flop.</p>
<p>Trn: The ID of the Turn transaction in the hand. 0 is default value for no turn.</p>
<p>Rvr: The ID of the River transaction in the hand. 0 is default value for no river.</p>
<p>Seg: The segment of the hand transactions. 1 is to flop, 2 is to turn, 3 is to river, and 4 is post river</p>