# Fuzzy Clubs

A family trick-taking card game for 3 to 7 players. Play it against computer opponents at https://sammy-koch.github.io/fuzzy-clubs/

- **Learning mode** explains card roles and tells you which cards win or lose each trick.
- **Playing mode** is faster, with no hints.
- **Play with friends**: one person taps *Play with friends* → *Create a lobby* and shares the 4-letter code (or the `?join=CODE` link). Friends join with the code, the host picks 0 to 6 bots for the empty seats (3 to 7 players in all), and deals. Each person picks Learning or Playing for their own screen.

### How multiplayer works

No accounts or servers to run. The host's browser runs the whole game, bots included, and friends connect to it peer to peer over WebRTC using [PeerJS](https://peerjs.com/) and its free public broker. Each friend only receives their own hand. If a friend drops (phone locked, app switched), a bot plays their seat, and they get it back by reopening the link and joining with the same code. The host needs to keep the page open; if the host leaves, the game ends.

The whole game is a single file, `index.html`, with no build step.

## Lab (for plugging in your own AI)

Open https://sammy-koch.github.io/fuzzy-clubs/#lab (or tap the faint ♣ under the side panel). It adds:

- **Instant speed**: no delays or animations, so a full game takes about a second.
- **Let a bot play my seat**: watch bots play every seat.
- **`window.FuzzyClubs`**, a control hook for code running in the page:
  - `state()` returns the table as JSON: your hand, `legal` moves, the current trick, bids, scores, and `waitingFor` (`suit`, `trump`, `bid`, `play`, `handEnd`).
  - `act(move)` plays for you: a card like `"QC"` or `"10H"`, `"pass"`, a trump `"S" | "H" | "C" | "D" | "NT"`, a bid `{bid: 2, mode: "fuzzy"}`, or `"next"`.
  - `onTurn(fn)` calls `fn(state)` on each of your turns. A `fuzzyclubs:turn` event also fires on `window`.
  - `newGame({players: 3..7})`, `setInstant(true)`, `setAutoSeat(true)`.

Each computer player gets a random personality per game (skill, risk appetite, trump-leading habit, exact vs fuzzy lean), and every decision is a weighted random choice, so no two games play the same.
