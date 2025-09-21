* **New!** [Max difficulty puzzle box challenges & computer analysis](https://www.reddit.com/r/BluePrince/comments/1mf7cn6/max_difficulty_puzzle_box_challenges_computer/)

![TradingPostBox2_BP](https://github.com/user-attachments/assets/ce6a5779-74b8-44c5-9a92-6023a36f4b43)
<br>_Trading Post puzzle. You have to set the corner tiles to the specific colors using the shapes as clues._

<details>
<summary>More pictures (click to expand)</summary>

![Screenshot 2025-05-13 022255](https://github.com/user-attachments/assets/6d5a1f4e-8d87-4c32-9017-539f6fbbd45c)
<br>_Mora Jai Box ad (behind the first sanctum door)_

![blue-prince-all-sanctum-sigil-puzzle-solutions-arch-aries-map](https://github.com/user-attachments/assets/af05ac29-dbb8-4cb7-88a8-3149168d202f)
<br>_4th Grade Classroom tests showing countries (including Mora Jai) that are named and labeled with each symbol._

![furnace](https://github.com/user-attachments/assets/ecd9d53a-83c8-4107-92d6-9bb6abcc154e)
<br>_Blueprints Maze H5 box (Furnace room, contains the word TRUTH). You can get there if you take a wrong path._

</details>

Mora Jai is the fictional country from which these box puzzles originate (Sanctum Door 6). In order to solve the puzzle you must set the colors of the corner tiles. If you can't find clues, just try pressing the corners (wrong color resets the puzzle). The corner shapes may differ, e.g. in the Atelier Maze (namely Blueprints i1-i5) opposing corners have different symbols.

## Solvers

### joric

Select color from palette, click on the tiles to toggle color. Click on the play button to toggle between edit and play modes.

* Web: https://joric.github.io/blueprince/
* Source code: https://github.com/joric/blueprince/
* Reddit: https://www.reddit.com/r/BluePrince/comments/1kefpbv/i_made_a_puzzle_box_solver

You can also press Ctrl+C/Ctrl+V anywhere to copy/paste board colors (or base64-encoded patterns from eestsoftware).

### eestsoftware

* Web: https://eestsoftware.github.io/MoraJaiBox/
* Source code: https://github.com/eestsoftware/MoraJaiBox/
* Reddit: https://www.reddit.com/r/BluePrince/comments/1lawalp/i_made_a_website_where_you_can_create_and_share/

### zuk310

* Web: https://zuk310.github.io/mora-jai-solver/
* Source code: https://github.com/zuk310/mora-jai-solver/
* Reddit: https://www.reddit.com/r/BluePrince/comments/1lmp6bx/create_the_longest_box/

### zzAIMoo

Uses a mix of BFS (Breadth First Search) up to 7 steps, if that doesn't solve it then uses IDDFS.

* Web: https://zzaimoo.github.io
* Source code: https://github.com/zzAIMoo/zzaimoo.github.io
* Reddit: https://www.reddit.com/r/BluePrince/comments/1kmgu66/i_have_created_a_solver_for_one_of_the_puzzle/

### kkawabat

Not a solver, but rather a simulator. Includes a lot of original Mora Jai Box puzzles and solutions.

* Web: https://kkawabat.github.io/MoraJaiBox/
* Source code: https://github.com/kkawabat/MoraJaiBox
* Reddit: https://www.reddit.com/r/BluePrince/comments/1jwyu8z/late_game_puzzle_help_box/msg16y9/

### tehalexf

Supports text import (lowercase color names) and simulation mode.

* Web: https://tehalexf.github.io/mora-jai-solver/
* Source code: https://github.com/tehalexf/mora-jai-solver/

### louislourson

Python script only, no GUI.

* Source code: https://www.online-python.com/OBbh7oa60v
* Reddit: https://www.reddit.com/r/BluePrince/comments/1kefpbv/i_made_a_puzzle_box_solver

## Rules

Each symbol has its own color corresponding to the specific "realm". In order of Sanctum doors: Plate - Orinda Aries (Black), Pentagon - Fenn Aries (Red), Mountain - Arch Aries (Yellow), Hourglass - Eraja (Purple), Heart - Corarica (Orange), Cap - Mora Jai (White), Jigsaw - Verra (Pink), Diamond - Nuance (Green), Door - Mansion (Blue).

* Gray   - Acts as an empty space and has no function.
* Black  - Moves all of the tiles in the row one to the right.
* Red    - Turns all white tiles black and all black tiles red <sup>1</sup>.
* Green  - Swaps positions with a tile in the opposite position.
* Yellow - Moves up one position.
* Pink   - Rotates every adjacent tile one clockwise position.
* Purple - Moves down one position.
* Orange - Changes colors to match the majority of its adjacent tiles. If they are evenly split, the color stays the same.
* White  - Expands outwards if there are any adjacent gray tiles. If there are none, the tile disappears.
* Blue   - Copies the ability of the tile in the middle of the 3x3 grid.

1. The blue rule apparently overrides red color of the red rule with blue, see [c8e666bb](https://github.com/joric/blueprince/commit/c8e666bb5e74e24a9060cd9a3bf09ac10e96062c).

## References

* https://steamcommunity.com/sharedfiles/filedetails/?id=3465565584
* https://gamerant.com/blue-prince-all-sanctum-mora-jai-puzzle-box-solutions/
* https://gamerant.com/blue-prince-lost-and-found-room-mora-jai-puzzle-box-answer-solution/

