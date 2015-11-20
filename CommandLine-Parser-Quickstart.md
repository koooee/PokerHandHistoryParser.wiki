# Command Line Parser

Step 1.  Clone the Repo and Build the Code in Visual Studio

     git clone git.github.com/koooee/PokerHandHistoryParser

<open .sln file with visual studio>

<make sure the CommandLineParser project in the solution explorer is "set as startup project" >

Ctrl+Shift+b to build the code

Step 2.
        CommandLineParser.exe DirectoryWhereRawLogFilesLive

Step 3.  
        cd DirectoryWhereRawLogFilesLive

Step 4.  New files with *.csv ending are created with the following schema and definition:


DateOfHandUtc -- Date and Time when the hand was delt

HandId -- unique identifier for the "hand" collection of action that happened leading upto a pot winner

DealerButtonPosition -- Seat number which has the dealer button for the hand

TableName -- Name of table being played on as defined by the 888 UI 

GameDescription -- Description of the type of game being played

NumPlayersActive -- Players activly involved in the hand

NumPlayersSeated -- Players seated at the table

Rake -- House rake for the handid

ComumnityCards -- Cards visible to all players

TotalPot -- Aggregate of all bets, antes, and blinds in the hand.  Winner receives this, or a portion there of if 
it is a split pot.

PlayerName -- userid of the player involved in the hand

HoleCards -- Cards only visible to the player holding them

StartingStack -- Amount of money the player has before the hand begins

SeatNumber -- Players seat position at the table 

ActionNumber -- Sequential Number depicting what order the action happened in

Amount -- Total dollars bet for the action

HandActionType -- type of action

Outs -- number of outs the player has at current action

CardOuts -- the cards which are being considered players outs relative to the information the player can see.

CurrentHandRank -- Numerical hand rank of the players hand sequence 'handrank.kickers' is the format of the 
decimal number

currentPostSize -- size of pot at the current action

Street -- Current state the hand is in

IsAggressiveAction

IsAllIn

IsAllInAction

IsBlinds

IsGameAction

IsPreFlopRaise

IsRaise

IsWinningsAction
