# Before the Eclipse/Delumination 🌑
**Role:** Gameplay Programmer | **Engine:** Unreal Engine 5 | **Language:** C++

A narrative-driven game developed with a multidisciplinary team. My primary focus was designing a modular Quest System and managing persistent game data.

## ⚙️ Key Technical Features

### 📜 Data-Driven Quest System
Designed a flexible quest architecture to decouple logic from content, allowing designers to iterate without code changes.
* **Data Tables:** Utilized UE5 Data Tables to define quest parameters, stages, and rewards.
* **Modular C++ Architecture:** Created a base Quest class that handles state transitions (Active, Completed, Failed) dynamically.
* **Blueprint Integration:** Exposed core C++ functions to Blueprints, enabling seamless designer integration for quest triggers.

5 mins walkthrough: https://www.youtube.com/watch?v=CIDZJq330Pw 

### 💾 Game Progression Manager
Implemented a robust system to handle persistent data across sessions.
* **State Management:** Tracked complex player stats (Courage, Charm, Cleverness) and inventory items.
* **Serialization:** Managed saving/loading of quest states and dialogue choices to ensure narrative continuity.

### 🐛 Collaborative Debugging
* Resolved complex cross-system dependencies during the integration phase (UI <-> Gameplay <-> Inventory).
