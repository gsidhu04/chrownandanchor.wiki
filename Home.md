

Assignment 4
Debugging



 

The URL to the repository: https://www.assembla.com/spaces/chrownandanchor/git/source
	
Directories; 	src    :   codes for the program.
		docs :   User Acceptance Test document.
		tests :  Unit tests demonstrating each bug.	


Bug 1: Game does not pay out at correct level. 
When player wins on 1 match, balance does not increase.  
Test case
Steps	Test steps	Expected result	Actual result	Status
1	Run the program	For each winning the balance will increase by the winning amount plus bet amount. For each loss the balance will decrease by the bet amount.	For each winning the balance is increased by the winning amount. For each loss the balance is decreased by the bet amount.	FAIL

Output from the automated test
 

Hypothesis
	In case of a win, the difference of the actual balance and expected balance is equal to the bet amount. This leads to the assumption that when the player wins, the bet amount is reduced from the actual balance incorrectly.
	In the program we can observe that when a turn started the bet amount minuses from the balance ( takeBet() method in the Player class). When the player wins a turn the winnings amount calculated as number of winnings * bet amount (if player wins for one dice; winnings = 1*bet,   if player wins for two dice; winnings = 2*bet and if player wins for all three dice winnings = 3*bet) . Then this winnings will be added to the balance of the player (recieveWinnings() method in Player class).
Suppose, the bet = 5 and balance = 100; then at first turn ,
	balance = balance – bet
		 = 100 – 5
		 = 95;
If the player wins for one dice,
	winnings  = 1*5
	    	    = 5;
Then   balance 	= balance + winnings
	          	= 95 + 5
		= 100;
That is when the player wins on one match the balance is not increasing. The bet amount that is reduced from the balance during the game start should be added back to the balance in case the player wins the game.

Debug results
At first, sets the breakpoint in the first line of receiveWinnings(int winnings) method in the Player class.
 


The call stack is as shown below
 
The current values of the variables in the current stack frame,
 
Here the value of variable balance is 95, the initial value of balance was 100 now it is 95 by reducing the bet amount 5. The value of limit is 0 and winnings is 5.
In the next step the winnings is added to the balance, now the balance is 100.
 


The output is as shown below
 
The output shows buggy behavior in different turns,
 
Resolution
The reason of this bug is that the bet amount is not added to the balance when a winning happens. So for resolving this bug the bet amount should added to the winnings when calling the method receiveWinnings(int winnings).
 
Output after bug fix
 
Output from the automated test after bug fix
 

Test case after bug fix
Steps	Test steps	Expected result	Actual result	Status
1	Run the program	For each winning the balance will increase by the winning amount plus bet amount. For each loss the balance will decrease by the bet amount.	For each winning the balance will increase by the winning amount plus bet amount. For each loss the balance will decrease by the bet amount.	PASSED



 
Bug 2: Player cannot reach betting limit: 
Limit set to 0, but game ends with player still with 5 (dollars) remaining.  

Test case

Steps	Test steps	Expected result	Actual result	Status
1	Run the program	Limit set to 0, game ends when balance is less than or equal to the limit.	Limit set to 0, but game ends with player still with 5 (dollars) remaining.	FAIL

Output from the automated test
 
Hypothesis
When the minimum limit set to 0, the game ends when the player has a balance of 5 instead of 0. Since 5 is the bet amount, there is a possibility that the program is incorrectly checking the balance against bet amount + limit instead of limit.

In the while loop in the main class have two conditions, when one of them fails the execution comes out of the while loop.
	while (player.balanceExceedsLimitBy(bet) && player.getBalance() < 200)
In the first condition, the bet amount is reduced from the balance and then it checks balance greater than limit and true or false is returned.
	public boolean balanceExceedsLimitBy(int amount) {
		return (balance - amount > limit);
	}
So, when the (balance – bet) is zero the function returns false and the program execution comes out of the while loop.
That is even the player has the balance equal to the bet amount the game ends.


Debug results
The break point is placed at inside the method balanceExceedsLimitBy().
 

After this line is executed, the program returns to the while condition;

 

 
Then the program execution comes out of the while loop;

 

The execution history is as shown below
 
The current values of the variables in the current stack frame,
 


Output
 
Resolution
The reason of this bug is that when the balance and bet amount are equal, in the method balanceExceedsLimitBy(amount) the return value is false, and then execution comes out of while loop. So for resolving this bug, in the method the comparison greater than should be replaced by greater than or equal to. 
 









Output after bug fix
 


 
Output from the automated test after bug fix
 
Test case after bug fix
Steps	Test steps	Expected result	Actual result	Status
1	Run the program	Limit set to 0, game ends when balance is less than or equal to the limit.	Limit set to 0, game ends when balance is less than or equal to the limit.	PASSED


 
Bug 3: Odds in the game do not appear to be correct. 
Crown and Anchor games have an approximate 8% bias to the house. So the win : (win+lose) ratio should approximately equal 0.42. This does not appear to be the case.
Test case
Steps	Test steps	Expected result	Actual result	Status
1	Run the program and press ‘q’.	The win : (win+lose) ratio should approximately equal 0.42	The win : (win+lose) ratio is not approximately equal 0.42	FAILED

Output
 
In the output we can observe that, the output is same in all case of the roll of the three dice. That is in every turn the dice shows CLUB, HEART and DIAMOND. So the random selection of the value of the dice is not happening in the program. This is the reason of the bug.
In this output we can observe that there is no SPADE in any of the instance of the game. And the win:(win+lose) ratio is not approximately equal to 0.42.



Output from the automated test
 
Hypothesis
From the output, it is clear that the rolls in a program execution always produce the same dice value. It means that the value produced by the roll is not random.
Another observation is that Spade is never appeared as the player’s selection of the dice value or in any rolls. That hints that the random selection of dice value does not include spade.
Debug results
The break point is placed in the calling roll() method of dice.
 
In the roll() method the random value is returned. But that value is not assigned to the variable value.
 
In next step, the comparison is done by calling getValue() method of dice. But the value was not changed, so it returns the same value which the dice get when the object was created.

 
 
Resolution
This bug can be resolved by assigning the generated random value to the variable value inside the roll() method in the Dice class. 
 
And one more thing is that, in the getRandom() method uses java.util.RANDOM.nextInt() method, it returns a pseudorandom, uniformly distributed int value between 0 (inclusive) and the specified value (exclusive), drawn from this random number generator's sequence. The argument to this method should have been one more than the number of possible outcome of the dice, in order to randomly get any outcome during a roll.

    





Output after bug fix
 
Output from the automated test after bug fix
 
 
Test case after bug fix
Steps	Test steps	Expected result	Actual result	Status
1	Run the program and press ‘q’.	The win : (win+lose) ratio should approximately equal 0.42	The win : (win+lose) ratio is approximately equal 0.42	FAILED

