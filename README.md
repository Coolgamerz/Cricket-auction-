# Cricket-auction-

# Royal Gold Cricket Auction Pro
# COOL ARMY vs MANNUAL ARMY
# Made by Cool gamerz 93

import random

TEAMS = {
    "COOL ARMY": {
        "budget": 250,
        "squad": []
    },
    "MANNUAL ARMY": {
        "budget": 250,
        "squad": []
    }
}

PLAYERS = [
    {"name": "Rohit Sharma", "role": "Batter", "price": 2},
    {"name": "Virat Kohli", "role": "Batter", "price": 2},
    {"name": "Jasprit Bumrah", "role": "Bowler", "price": 2},
    {"name": "Hardik Pandya", "role": "All-rounder", "price": 2},
    {"name": "Rishabh Pant", "role": "Wicket-Keeper", "price": 2},
    {"name": "Suryakumar Yadav", "role": "Batter", "price": 2},
    {"name": "Rashid Khan", "role": "Bowler", "price": 2},
    {"name": "Ravindra Jadeja", "role": "All-rounder", "price": 2},
    {"name": "KL Rahul", "role": "Wicket-Keeper", "price": 2},
    {"name": "Shubman Gill", "role": "Batter", "price": 2},
]

players_left = PLAYERS.copy()
current_player = None
current_price = 0
highest_bidder = None

def next_player():
    global current_player, current_price, highest_bidder
    if not players_left:
        print("Auction finished!")
        return
    current_player = random.choice(players_left)
    players_left.remove(current_player)
    current_price = current_player["price"]
    highest_bidder = None
    print("\nPLAYER:", current_player["name"])
    print("ROLE:", current_player["role"])
    print("BASE PRICE:", current_price, "Crore")

def bid(team, amount):
    global current_price, highest_bidder
    if current_player is None:
        print("Select a player first!")
        return
    if team not in TEAMS:
        print("Invalid team!")
        return
    if len(TEAMS[team]["squad"]) >= 15:
        print("Squad full!")
        return
    if TEAMS[team]["budget"] < amount:
        print("Not enough budget!")
        return
    if amount <= current_price:
        print("Bid must be higher than current price!")
        return
    current_price = amount
    highest_bidder = team
    print(team, "bids", current_price, "Crore")

def sold():
    global current_player, highest_bidder
    if current_player is None:
        return
    if highest_bidder is None:
        print("No bids! Player remains unsold.")
        return
    team = TEAMS[highest_bidder]
    team["budget"] -= current_price
    team["squad"].append({
        "name": current_player["name"],
        "role": current_player["role"],
        "price": current_price
    })
    print(current_player["name"], "SOLD to", highest_bidder)
    current_player = None
    highest_bidder = None

def show_squads():
    for name, team in TEAMS.items():
        print("\n", name)
        print("Budget:", team["budget"], "Crore")
        print("Players:", len(team["squad"]), "/15")
        for player in team["squad"]:
            print(player)

def show_menu():
    print("""
===== ROYAL GOLD CRICKET AUCTION PRO =====
1. Next Player
2. COOL ARMY Bid
3. MANNUAL ARMY Bid
4. SOLD / CONFIRM
5. Show Squads
6. Exit
""")

while True:
    show_menu()
    choice = input("Choose: ")

    if choice == "1":
        next_player()
    elif choice == "2":
        amount = float(input("CO bid amount (Crore): "))
        bid("COOL ARMY", amount)
    elif choice == "3":
        amount = float(input("MA bid amount (Crore): "))
        bid("MANNUAL ARMY", amount)
    elif choice == "4":
        sold()
    elif choice == "5":
        show_squads()
    elif choice == "6":
        break
    else:
        print("Invalid choice!")
        
