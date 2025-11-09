# Rock Paper Scissors Game 🎮
# Author: <your name>
# Description: A simple Python program where the user plays Rock, Paper, Scissors against the computer.

import random  # Importing random module for computer's random choice

# Step 1: Computer randomly chooses a number between 0–2
computer = random.randint(0, 2)

# Step 2: User inputs their choice
user = input("Enter choice (R for Rock, P for Paper, S for Scissors): ").upper()

# Step 3: Mapping letters to numbers for easy comparison
choice = {'R': 0, 'P': 1, 'S': 2}
# Reverse mapping to show what the computer chose
revchoice = {0: 'R', 1: 'P', 2: 'S'}

# Step 4: Fetch choices
cchoice = revchoice[computer]  # Convert computer's number to letter
fchoice = choice[user]         # Convert user's letter to number

# Step 5: Display both choices
print(f"User's choice: {user}")
print(f"Computer's choice: {cchoice}")

# Step 6: Compare and decide the winner
if computer == fchoice:
    print("Draw, Try Again :)")
else:
    # Rock(0) vs Paper(1)
    if computer == 0 and fchoice == 1:
        print("User won")
    elif computer == 0 and fchoice == 2:
        print("Computer won")
    
    # Paper(1) vs Rock(0) or Scissors(2)
    if computer == 1 and fchoice == 0:
        print("Computer won")
    elif computer == 1 and fchoice == 2:
        print("User won")
    
    # Scissors(2) vs Paper(1) or Rock(0)
    if computer == 2 and fchoice == 1:
        print("Computer won")
    elif computer == 2 and fchoice == 0:
        print("User won")
