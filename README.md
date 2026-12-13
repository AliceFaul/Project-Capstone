# Blob Friends

**An Isometric Hack & Slash Action RPG developed with Unity.**

Blob Friends is a single-player isometric action RPG where players take control of a creature from a fallen tribe and begin a journey across a mysterious land inhabited by strange creatures. Fight enemies, complete challenging levels, collect equipment, and strengthen your character to overcome increasingly difficult encounters.

This project was developed as a graduation capstone project by **BCG Team** at VTC Academy.

---

## Gameplay Showcase

### Core Gameplay

![Blob Friends Gameplay](docs/images/gameplay-combat.png)

Explore the environment, engage enemies, and use your character's abilities to survive combat encounters.

### Player HUD

![Player HUD](docs/images/player-hud.png)

The in-game HUD provides access to essential player information, consumables, artifact slots, and gameplay shortcuts.

### Level Selection

![Level Selection](docs/images/level-selection.png)

Choose a level and difficulty before starting a run. Each difficulty setting provides a different challenge.

### Route Map

![Route Map](docs/images/route-map.png)

Navigate through a branching node-based route containing different encounter types, including Combat, Elite Combat, Reward, Event, Rest, Shop, and Boss nodes.

### Lobby

![Game Lobby](docs/images/lobby.png)

The lobby serves as the central area where players can interact with NPCs and access level selection.

### Combat Abilities

![Combat Ability](docs/images/combat-ability.png)

Use combat abilities and area-based effects to engage multiple enemies.

### Combat Effects

![Combat Effects](docs/images/combat-effects.png)

Visual effects provide feedback during combat interactions.

### Authentication

![Login Screen](docs/images/login-screen.png)

The game includes account authentication through PlayFab, with Facebook Login integration.

---

## Key Features

- **Isometric Hack & Slash Combat** — Engage enemies through melee and ranged combat.
- **Character Movement** — Click-to-move controls with sprinting and rolling mechanics.
- **Character Progression** — Develop character attributes and improve overall combat performance.
- **Inventory & Equipment** — Manage collected items and customize character equipment.
- **Rune System** — Enhance character capabilities through equippable runes.
- **Artifact System** — Equip and activate special abilities through artifact slots.
- **Level Progression** — Complete levels and select routes through a branching node-based map.
- **Difficulty Selection** — Choose between Normal, Hard, and Nightmare difficulties.
- **Lobby & Shop** — Interact with NPCs and access game progression features.
- **Player Authentication & Cloud Data** — Use PlayFab for authentication and player data management.

---

## Controls

| Input | Action |
|---|---|
| Left Mouse Button | Move / Attack / Interact |
| Right Mouse Button | Ranged Attack |
| Left Shift | Sprint |
| Space | Roll |
| E | Heal |
| 1 / 2 / 3 | Use Artifact Slots |
| B | Toggle Inventory |
| Tab | Toggle Minimap |
| Esc | UI Action |

---

## Technology Stack

| Technology | Usage |
|---|---|
| Unity 6.3 | Game Engine |
| C# | Gameplay and system programming |
| Universal Render Pipeline (URP) | Rendering pipeline |
| Cinemachine 3 | Camera management |
| Unity Input System | Player input handling |
| AI Navigation / NavMesh | Navigation and movement |
| Addressables | Asset management |
| UGUI | User interface |
| Shader Graph | Shader development |
| Unity Toon Shader (UTS3) | Toon-style rendering |
| Visual Effect Graph | Visual effects |
| PlayFab | Backend services, authentication, player data, and version checking |
| Facebook SDK | Facebook Login integration |

**Additional integrations:** Firebase SDK is included in the project, but is not used for player data storage.

---

## My Contributions

**Role: Main Programmer & Game Designer**

I was primarily responsible for designing and implementing the majority of the game's core systems, including:

- **Player Controller, Movement & Combat** — Implemented player controls, movement mechanics, combat interactions, and character actions.
- **Inventory & Equipment Systems** — Developed inventory management, equipment handling, rune integration, and artifact systems.
- **Player Stats & Character Progression** — Implemented character attributes and progression-related systems.
- **UI/HUD & Interactive Interfaces** — Developed gameplay HUD, inventory interfaces, and other interactive UI components.
- **Map Generation & Level Flow** — Implemented node-based map progression and level flow management.
- **Startup & Backend Integration** — Developed startup processes and integrated PlayFab authentication, player data, and version checking.
- **Audio, VFX & Shader Integration** — Integrated audio services, visual effects, and rendering-related features.

AI tools were used as development assistance throughout implementation and problem-solving. System integration, project-specific adjustments, and implementation decisions were handled as part of my development responsibilities.

Enemy Combat & AI were handled outside my primary responsibilities and are therefore not listed as my individual contributions.

---

## Team

**BCG Team — 4 Members**

| Role | Responsibility |
|---|---|
| Main Programmer & Game Designer | Core gameplay systems, system integration, and game design |
| Programmer | Gameplay and supporting system development |
| Programmer | Gameplay and supporting system development |
| Level Designer | Level and environment design |

---

## Project Structure

The Unity project is organized into the following main directories:

```text
Capstone Project/
├── Assets/
│   ├── Project/
│   │   ├── Animations/
│   │   ├── Arts/
│   │   ├── Audios/
│   │   ├── Editor/
│   │   ├── Localization/
│   │   ├── Prefabs/
│   │   ├── Render Textures/
│   │   ├── Scriptable Object/
│   │   ├── Scripts/
│   │   ├── Shaders/
│   │   └── VFX/
│   ├── Scenes/
│   ├── Plugins/
│   ├── Resources/
│   └── Settings/
├── Packages/
├── ProjectSettings/
└── UserSettings/
```

The main custom gameplay and system scripts are located under:

`Assets/Project/Scripts/`

---

## Getting Started

### Requirements

- Unity Hub
- Unity **6000.3.1f1 (Unity 6.3)**
- Git

### Opening the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/AliceFaul/Project-Capstone.git
   ```

2. Open Unity Hub.
3. Select **Add Project from Disk**.
4. Choose the `Capstone Project` directory inside the cloned repository.
5. Open the project using Unity 6000.3.1f1.

**Note:** The repository is primarily intended to showcase the project's development work and technical implementation. A standalone playable build is not currently provided through this repository.

---

## Future Development

Potential future directions include:

- Multiplayer gameplay.
- Android platform support.
- Additional levels, enemies, and gameplay content.
- Further improvements to character progression and combat systems.

These are future expansion ideas, not features currently represented as completed releases.

---

## Credits & Acknowledgements

- Developed by **BCG Team** as a VTC Academy graduation capstone project.
- Third-party assets are sourced from free assets available on the Unity Asset Store.
- Some custom assets were created with AI-assisted workflows.
- Technologies and integrations are credited to their respective developers and providers.

Third-party assets remain subject to their original licenses and terms of use.

---

## Repository

**GitHub:** https://github.com/AliceFaul/Project-Capstone

---

*Blob Friends — BCG Team | VTC Academy Capstone Project*
