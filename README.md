import datetime

class History:
    def __init__(self):
        self.logs = []

    def add(self, action):
        timestamp = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        self.logs.append(f"[{timestamp}] {action}")

    def show(self):
        for entry in self.logs:
            print(entry)

# Example usage
history = History()

history.add("User logged in")
history.add("Opened settings page")
history.add("Changed password")

print("\n--- User History ---")
history.show()
 allthingsbeautiful
Manufacturing Company, Deco and events
