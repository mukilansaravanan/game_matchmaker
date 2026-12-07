1. Visuals & Christmas Theme (<style>)
Winter Backdrop: A deep forest-green night sky gradient with white snowy hills, pine/Christmas trees along the bottom, and gently falling snowflakes.
Gift-Wrapped Cards: Face-down cards have a red-and-gold striped pattern (repeating-linear-gradient) with a gold border, flipping to reveal festive emojis and turning soft green when matched.
Win Popup: When you win, a red-and-gold modal pops up with Santa (🎅 ➡️ 🍺) and a gently rocking beer mug (🍺).

2. Page Structure (<body>)
Background Decor: Empty containers for the snowflakes, trees, and snowy ground.
Game Box: A title (🎄 Xmas Memory Match 🎄), a move counter, a New Game button, and the 4x4 card grid (#grid).
Win Modal (#winModal): Hidden until you match all pairs, displaying "Ho Ho Ho! You Won!", your total moves, Santa's beer gift, and a Cheers! Play Again button.

3. Game Logic (<script>)
createSnow(): Spawns 40 snowflakes with random sizes, horizontal positions, and fall speeds.
initGame(): Resets the board and score, duplicates 8 Christmas emojis (🎅, 🎄, ⛄, 🎁, 🦌, 🔔, 🍪, ⭐) into 16 cards, shuffles them, and creates the card elements.
flipCard(): Lets you flip up to two cards at a time, counts a move per pair attempt, and blocks extra clicks while cards are being checked or flipped back.
checkForMatch(): Locks matching cards in place; if two don't match, flips them back over after 800ms. Once all 8 pairs are found, opens Santa's beer reward modal.
