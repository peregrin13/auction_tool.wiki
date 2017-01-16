Welcome to the auction_tool wiki!

This tool is intended to provide a lightweight solution that works with Google Sheets to holding silent auctions.

Main Components:
* Utilities.gs - Provides a custom menu called Auction Tools.  Also hosts other methods that are called by various files.
* itemAdd.gs - Handles the information gathered by itemEnter.html.  Drops it into the Items tab.  Note that at least one Donor must exist before this may be used.
* itemEnter.html - HTML page to gather information relating to new items.
* donorAddScript.gs - Handles information gathered by donorEnter.html.  Drops it into the Donor tab.
* donorEnter.html - HTML page to gather information relating to new Donors.
* itemCloseScript.gs - Handles information gathered by itemCloseHTML.html to update items once they are sold.
* itemCloseHTML.html - HTML page to gather information on items once they close (e.g. final price, # bids).