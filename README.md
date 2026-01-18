# Rock Paper Scissors Game
# Create a player and computer variable

import random

player = 0
computer = 0

print("-------------------")
print("Rock, Paper, Scissors")
print("-------------------")

print("Round Nr.1\n")

print("1) ✊ ")
print("2) ✋ ")
print("3) ✌️ ")

print("\nPick a number: ")

answer = int(input("\nEnter answer: "))

computer = random.randint(1, 3)

if answer == 1:
    print("You chose: ✊")
elif answer == 2:
    print("You chose: ✋")
elif answer == 3:
    print("You chose: ✌️")
else:
    print("Wrong number! Try again!")

if computer == 1:
    print("CPU: ✊")
elif computer == 2:
    print("CPU: ✋")
elif computer == 3:
    print("CPU: ✌️")
else:
    print("Wrong number! Try again!")

if answer < computer:
    print("You lost!")
elif answer == computer:
    print("Oh it's a tie!")
else:
    print("You won!")
