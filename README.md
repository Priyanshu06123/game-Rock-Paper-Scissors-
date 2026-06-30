# game-Rock-Paper-Scissors-
import random

while True:
    print("======Rock, Paper, Scissors GAME======")
    print("1. Rock")
    print("2. Paper") 
    print("3. Scissors")
    user_choice = input("Enter your choice (1, 2, 3):-")
    computer_choice = random.randint(1, 3)
    print("\n computer choice")
    if computer_choice == 1:
        print("Rock")
    elif computer_choice == 2:
        print("Paper")
    else:
        print("Scissors")
    
    print("\n result")
    if user_choice == computer_choice:
        print("It's a tie!")
    elif (user_choice == '1' and computer_choice == 3) or\
         (user_choice == '2' and computer_choice == 1) or\
         (user_choice == '3' and computer_choice == 2):
        print("You win!")
    else:
        print("Computer wins!")

    if not (user_choice in ['1', '2', '3']):
        print("Invalid input. Please enter a number between 1 and 3.") 

    retry = input("\n do you want to play again? (y/n):-")

    if retry.lower() == 'n':
        print("Thanks for playing!")
        break 
    if retry.lower() != 'y':
        print("Invalid input. Please enter 'y' or 'n'.")
        break    
