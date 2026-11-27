# Distributed Chess with RabbitMQ

An event-driven chess platform: each component is an independent Python service that communicates only through JSON events published on a shared RabbitMQ exchange (`chess.events`).

## Design

- **One authoritative service.** `validation_service` is the only service that changes the official game state; every other service only listens and reacts.
- **Loose coupling.** Services can be started or stopped independently without breaking the game in progress.

## Services

| Service | Role |
|---|---|
| `producer/producer_human.py` | Human player (White), moves entered in UCI format |
| `producer/producer_ai.py` | AI player (Black) |
| `consumers/validation_service.py` | Validates moves with python-chess and publishes the official state |
| `consumers/analysis_service.py` | Position analysis with Stockfish |
| `consumers/explanation_service.py` | Plain-language explanation of moves with an LLM (OpenAI API) |
| `consumers/spectator_service.py` | Live board for spectators (Tkinter) |
| `consumers/storage_service.py` | Persists every game event to JSON |

## Events

`game_started`, `move_proposed`, `move_validated`, `analysis`, `move_explained`, `game_ended`

## Running

1. Start RabbitMQ.
2. Start `validation_service.py`.
3. Start any passive services (analysis, explanation, spectator, storage).
4. Start `producer_human.py`, then `producer_ai.py`.

## Stack

Python, RabbitMQ, python-chess, Stockfish, OpenAI API, Tkinter.
