import random

hp = 3
gold = 0

print("=== GLÜCKS-DUNGEON ===")
print("Ziel: 10 Gold sammeln. Du hast 3 Leben.\n")

while hp > 0 and gold < 10:
  print(f"Status -> ❤️ Leben: {hp} | 🪙 Gold: {gold}")
  choice = input("Wähle eine Tür (1/2/3): ").strip()

  if choice not in ["1", "2", "3"]:
    print("Bitte nur 1, 2 oder 3 eingeben.\n")
    continue

  event = random.randint(1, 3)

  if event == 1:
    found = random.randint(1, 4)
    gold += found
    print(f" Du findest {found} Gold!\n")
  elif event == 2:
    print("Nichts passiert... langweilig.\n")
  else:
    hp -= 1
    print("💥 Falle! Du verlierst 1 Leben.\n")

if gold >= 10:
  print("🏆 GEWONNEN! Du hast genug Gold gesammelt!")
else:
  print("💀 VERLOREN! Keine Leben mehr.")
