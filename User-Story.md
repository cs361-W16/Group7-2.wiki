Card:  
As a User, I want to be able to choose which deck to play with, so that I feel the game is worth paying for.  
  
Conversation:  
-The user should have the chance to choose which deck they want to play with at the beginning of the game.  
-The US deck option should have the deck as currently exists  
-The Spanish deck option should support a standard Spanish Deck  
    The deck consists of 40 cards, divided into 4 suits: Coins, Cups, Swords and Clubs.  
    Each Suit consists of 1-7, Jack, Knight, and King. The "Ace" is 1, and is low.  
-The game logic (such as remove and move) should work for both decks.  
  

Confirmation:  
Have a button or something related to choose the deck and check to see if any errors occur in the game (for example an 8 or a 9 card shows up in the Spanish deck). Unit tests will be implemented to test the game logic with our new Spanish deck model to ensure that the existing functionality (move, remove, deal) will continue to work. Our current test suite will ensure that our existing American deck functionality will continue to work with our new added changes.