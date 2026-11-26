# RSCA — Rich-State Cellular Automata

**[Open the game selector](https://simsim314.github.io/RSCA-Rich-State-Cellular-Automata/)** · **[Play Tic-Tac-Toe](https://simsim314.github.io/RSCA-Rich-State-Cellular-Automata/tiktaktoe.html)**

RSCA explores **rich-state (large-alphabet) cellular automata**. Each logical cell has a 24-bit state, giving up to 16,777,216 states, and evolves according to the same deterministic rule applied to its own state and its immediate **3×3 Moore neighborhood**. Complex behavior is implemented through locally interacting state, not a distant look-up during the game.

## Site structure

- **`index.html`** — a regular HTML/CSS game-selection page. It contains no cellular-automaton engine.
- **`tiktaktoe.html`** — the standalone interactive **CA Tic-Tac-Toe** simulation.
- **`.nojekyll`** — bypasses Jekyll for static GitHub Pages publishing.

The Tic-Tac-Toe demo demonstrates coordinate-encoded drawing pixels, touch-injected signals, a strategy representation stored in the initial CA configuration, local query/response propagation, and color effects derived from CA signal state. JavaScript initializes the grid, injects touches, advances local transitions, and renders cells; the landing page does not perform game logic. The angular-gradient strike is decorative rendering of active CA state, not another computational layer.

## Play

Open **`index.html`**, then select **Tic-Tac-Toe**. The game asks for fullscreen where supported (browser policies may block it). Tap an empty square to draw **X**; the reply **O** arrives after the memory-return signal. Use **CLEAR / RESET** to restart.

You can also open `tiktaktoe.html` directly from your local filesystem.

## Publish with GitHub Pages

1. Commit the **three files at repository root** to the `main` branch.
2. In your GitHub repository, select **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose **`main`** and **`/(root)`**, then **Save**.
5. Open **https://simsim314.github.io/RSCA-Rich-State-Cellular-Automata/** for the selector and click **Tic-Tac-Toe** to start.

No build tooling or third-party JavaScript dependencies are required.
