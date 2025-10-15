import json
import os
from datetime import datetime

FILENAME = "journal.json"

def load_entries():
    if os.path.exists(FILENAME):
        with open(FILENAME, "r", encoding="utf-8") as f:
            return json.load(f)
    return []

def save_entries(entries):
    with open(FILENAME, "w", encoding="utf-8") as f:
        json.dump(entries, f, indent=4, ensure_ascii=False)

def add_entry(entries):
    print("\n📝 New Journal Entry")
    mood = input("💬 How do you feel today? (happy/sad/stressed/calm...): ").capitalize()
    highlight = input("🌟 What was the highlight of your day?: ").strip()
    challenge = input("⚡ What was challenging today?: ").strip()
    gratitude = input("🙏 One thing you’re grateful for today: ").strip()

    entry = {
        "date": datetime.now().strftime("%Y-%m-%d %H:%M"),
        "mood": mood,
        "highlight": highlight,
        "challenge": challenge,
        "gratitude": gratitude
    }
    entries.append(entry)
    save_entries(entries)
    print("✅ Entry saved successfully!")

def view_entries(entries):
    if not entries:
        print("📭 No entries yet.")
        return
    
    print("\n=== 📔 Your Journal Entries ===")
    for e in entries:
        print(f"\n📅 {e['date']}")
        print(f"🧠 Mood: {e['mood']}")
        print(f"✨ Highlight: {e['highlight']}")
        print(f"⚡ Challenge: {e['challenge']}")
        print(f"🙏 Gratitude: {e['gratitude']}")
        print("-" * 40)

def mood_stats(entries):
    if not entries:
        print("📭 No data for stats.")
        return
    
    mood_count = {}
    for e in entries:
        mood_count[e["mood"]] = mood_count.get(e["mood"], 0) + 1
    
    print("\n📊 Mood Statistics:")
    for mood, count in mood_count.items():
        print(f"{mood}: {'💚' * count} ({count} days)")

def main():
    entries = load_entries()
    while True:
        print("\n=== SMART JOURNAL ===")
        print("1️⃣ Add new entry")
        print("2️⃣ View journal entries")
        print("3️⃣ View mood statistics")
        print("4️⃣ Exit")

        choice = input("👉 Choose an option: ").strip()
        if choice == "1":
            add_entry(entries)
        elif choice == "2":
            view_entries(entries)
        elif choice == "3":
            mood_stats(entries)
        elif choice == "4":
            print("👋 Take care of yourself. See you tomorrow!")
            break
        else:
            print("⚠️ Invalid choice.")

if __name__ == "__main__":
    main()

