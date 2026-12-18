# 🤖 AgentX — Intelligent Agent for AgentWars

<p align="center">
  <strong>A strategic Python game-playing agent built for IEEE BIT CIS AgentWars: Isolation Arena.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Protocol-WebSocket-green" />
  <img src="https://img.shields.io/badge/Status-Active%20Development-orange" />
  <img src="https://img.shields.io/badge/Game-Isolation%20Arena-purple" />
</p>

## 📌 Overview

**AgentX** is an intelligent game-playing agent developed in Python for the AgentWars: Isolation Arena competition.

The agent makes strategic decisions by analysing the game board, evaluating possible movements, predicting opponent responses, and identifying opportunities to survive longer and control more territory.

It combines board-state tracking, tactical decision-making, opponent modelling, and bomb-based strategies to make efficient decisions under strict execution time limits.

## ✨ Key Features

- **Strategic Movement:** Evaluates available moves to maximise survival and preserve future escape routes.
- **Opponent Prediction:** Considers plausible simultaneous opponent actions before selecting a move.
- **Collision Awareness:** Detects contested destinations and evaluates their consequences.
- **Bomb Strategy:** Identifies tactical opportunities to trap opponents while maintaining a safe escape route.
- **Board Analysis:** Tracks visible cells, remembered trails, obstacles, and opponent positions.
- **Adaptive Strategy:** Classifies starting maps into corridor, territory, and balanced profiles.
- **Fallback Mechanism:** Uses a precomputed legal move if strategy evaluation fails or exceeds its time budget.
- **Local Match Viewer:** Provides a visual representation of the game board, match progress, and events.
- **Episode Logging:** Records match observations, selected actions, and rewards for future strategy analysis.

## 🧠 How It Works

AgentX follows a structured decision-making process:

1. **Match Initialization:** Reads the starting position, obstacles, and match configuration.
2. **Board Analysis:** Processes visible and remembered game information.
3. **Legal Move Generation:** Identifies valid movements and available actions.
4. **Strategic Evaluation:** Evaluates possible moves against plausible opponent responses.
5. **Tactical Decision:** Considers escape routes, territory, collisions, and bomb opportunities.
6. **Action Execution:** Returns the selected legal action to the game server.
7. **Episode Recording:** Saves match information for later analysis.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.11+ | Core programming language |
| WebSockets | Communication with the AgentWars server |
| Python Data Structures | Board-state and strategy management |
| JSON / JSONL | Match information and episode storage |
| HTML / JavaScript | Local match visualisation |

## 📂 Project Structure

```text
agentx/
│
├── client/              # AgentWars SDK and client utilities
│
├── tests/               # Test cases
│
├── training/            # Match and training-related data
│
├── agent_state.py       # Persistent board-state tracking
│
├── play.py              # Main agent entry point
│
├── strategy.py          # Strategic decision-making engine
│
├── training_data.py     # Training and episode data utilities
│
├── requirements.txt     # Python dependencies
│
├── AGENTS.md            # Agent development instructions
│
└── README.md            # Project documentation
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/star-mod/agentx.git
cd agentx
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
```

Activate it:

**Windows:**
```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure your team token

The agent requires a valid `TEAM_TOKEN` supplied for your competition team slot.

**Windows PowerShell:**
```powershell
$env:TEAM_TOKEN="your-team-token"
```

**Linux / macOS:**
```bash
export TEAM_TOKEN="your-team-token"
```

### 5. Run AgentX

```bash
python play.py
```

The agent connects to the configured AgentWars WebSocket server.

## 🔧 Configuration

The following environment variables are supported:

| Variable | Default | Description |
|---|---|---|
| `TEAM_TOKEN` | Required | Authentication token for the team slot |
| `SERVER_URL` | `ws://localhost:8080/ws/agent` | AgentWars WebSocket server |
| `TEAM_NAME` | `MyPythonAgent` | Display name of the agent |
| `VIEWER_PORT` | `3000` | Local match viewer port; `0` disables it |

To connect to a different server:

```bash
SERVER_URL=ws://<host>:8080/ws/agent python3 play.py
```

## 🎮 Agent Decision System

The agent implements three primary lifecycle functions:

- `setup_match()` — Initialises match-specific state and configuration.
- `on_turn()` — Evaluates the current board and selects a legal action.
- `on_match_end()` — Processes match results and records the completed episode.

### Strategic Techniques

**1. Worst-case Opponent Evaluation**

Evaluates plausible simultaneous opponent responses to avoid risky moves.

**2. Escape Route Preservation**

Prioritises moves that retain multiple future movement options instead of entering fragile corridors.

**3. Territory Evaluation**

Compares reachable areas and available exits to select safer positions.

**4. Bomb-Based Trapping**

Uses trail-aware searches to identify safe bomb traps when the opponent has limited escape opportunities.

**5. Adaptive Map Profiles**

Adjusts strategy weights according to the initial map classification without compromising survival checks.

## ⏱️ Performance and Reliability

AgentX is designed to operate within the competition's execution constraints.

- Event deadline: 3 seconds.
- Strategy evaluation budget: 2.3 seconds.
- Reserved response-handling time: 150 milliseconds.
- Uses a precomputed legal fallback action.
- Applies deadline-aware strategy evaluation.

These mechanisms help prevent invalid or delayed actions from interrupting match execution.

## 📊 Local Match Viewer

AgentX includes a local visualisation tool that automatically opens when the agent starts.

It provides:

- 9×9 game board visualisation.
- 5×5 fog-of-war vision window.
- Remembered trails and cells.
- Turn-by-turn navigation.
- Match status and bomb information.
- Live event logs.

If the browser does not open automatically, visit:

```text
http://127.0.0.1:3000
```

## 📚 Episode Logging

Completed matches are stored locally in:

```text
training/episodes.jsonl
```

Each recorded episode contains:

- Agent-visible board information.
- Available legal actions.
- Selected actions.
- Turn-level rewards.
- Final match outcome.

The final reward is recorded as:

- `+1` for a win.
- `0` for a draw.
- `-1` for a loss.

**Note:** Episode logging collects data for analysis; it does not automatically train or update the agent's strategy.

## 🧪 Validation

Run a Python syntax and compilation check:

```bash
python3 -m py_compile play.py client/*.py
```

Profile agent execution:

```bash
TEAM_TOKEN=<your-team-token> python3 -m client.profile --matches 5 --server ws://localhost:8080/ws/agent
```

## 🔮 Future Enhancements

Potential areas for further development include:

- Reinforcement learning using recorded match episodes.
- Improved opponent behaviour prediction.
- More advanced pathfinding and territory analysis.
- Automated strategy evaluation across different map configurations.
- Performance optimisation and improved tactical decision-making.
- Detailed match statistics and visual analytics.

## 👨‍💻 Repository

**GitHub:** https://github.com/star-mod/agentx

---

<p align="center">
  <strong>AgentX — Think Strategically. Move Intelligently. Survive Longer.</strong>
</p>
