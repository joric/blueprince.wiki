## Solvers

* Web: https://theshiftingquiet.github.io/Blue-Prince-Parlor-Solver/
* Source code: https://github.com/TheShiftingQuiet/Blue-Prince-Parlor-Solver

## Rules

The solution is supposed to be logical. In case if two opposing statements on the boxes the remaining box has the prize.

1. There will be at least one box that displays only true statements.
2. There will be at least one box that displays only false statements.
3. Only one box has a prize within. The other two are always empty.

<details>
<summary>The cheat sheet (click to expand)</summary>

| Blue Box                                                         | White Box                                                  | Black Box                                                                                                       | Solution |
|------------------------------------------------------------------|------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|----------|
| The statement on the white box is true                           | There is a second wind-up key in this room                 | This box and the white box are both empty                                                                       | BLUE     |
| This box is the middle box                                       | The gems are in the middle box                             | This box is the middle box                                                                                      | WHITE    |
| You are in the parlor                                            | This box is empty                                          | The blue box is true                                                                                            | WHITE    |
| The gems are in a box with a statement containing the letter "B" | The blue box is true                                       | The gems are in a box with a statement containing the letter "U"                                                | BLUE     |
| The other two boxes are true                                     | The other two boxes are blue                               | The other two boxes are empty                                                                                   | BLACK    |
| There are three boxes in this room                               | Two boxes in this room are empty                           | This box is one of the two empty boxes                                                                          | BLACK    |
| This is the blue box                                             | The blue box is true                                       | The blue box is empty                                                                                           | BLUE     |
| The gems are not in the white box                                | The gems are not in this box                               | The gems are in this box                                                                                        | BLUE     |
| This box is the white box                                        | This box is the black box                                  | The blue box contains the gems                                                                                  | BLUE     |
| Every box is black                                               | Every box contains gems                                    | The statement on one of the other two boxes would be true if you replaced the word 'every' with the word 'this' | WHITE    |
| The black box contains the gems                                  | This box and the blue box are empty                        | All three boxes are empty                                                                                       | BLACK    |
| This box is the black box                                        | This box is the blue box                                   | The box that claims to be black has the gems                                                                    | BLUE     |
| The gems are on the desk                                         | The gems are in this box                                   | The gems are on the floor                                                                                       | WHITE    |
| This is the black box                                            | This is the black box                                      | The black box is not empty                                                                                      | BLACK    |
| This statement appears on another box                            | The blue box is empty                                      | This statement appears on another box                                                                           | BLUE     |
| The black box is black                                           | The black box is true.                                     | The black box is empty                                                                                          | BLACK    |
| There are four boxes in this room                                | There is only one box in this room                         | The gems are in the true box                                                                                    | BLACK    |
| A box next to this box contains gems                             | Both boxes next to this box contain gems                   | A box next to this box is true                                                                                  | WHITE    |
| The gems are in a box with a statement                           | (NOTHING)                                                  | The white box does not have a statement                                                                         | WHITE    |
| The gems are in the white box                                    | Statements with the word "white" are always true           | The statement on the white box is true                                                                          | WHITE    |
| This box and the white box are both empty                        | This box and the blue box are both empty                   | The other two statements have identical wording                                                                 | BLACK    |
| The gems are in the black box                                    | (NOTHING)                                                  | The gems are in a box with a statement                                                                          | BLUE     |
| Only one box is true                                             | Only one box contains the gems                             | The gems are in the white box                                                                                   | WHITE    |
| The statement on this box is true                                | The statement on this box is true                          | Boxes that claim to be true contain gems                                                                        | BLACK    |
| The black box is not empty                                       | The statement on the black box is true                     | A box with a false statement contains the gems                                                                  | BLUE     |
| The gems are in the black box                                    | The gems are in the white box                              | Only one box displays a true statement                                                                          | BLUE     |
| The gems are in this box                                         | The gems are in a box next to this box                     | The gems are in the blue box                                                                                    | BLACK    |
| This box is not blue                                             | Every statement with the word blue is false                | The black box and the blue box are empty                                                                        | WHITE    |
| The black box is false                                           | The black box is true                                      | A false box contains the gems                                                                                   | BLUE     |
| The gems are in the false box                                    | The gems are in the false box                              | Only one of the other boxes is false                                                                            | BLACK    |
| All three statements are false                                   | Two statements are false                                   | The gems are in a box with a false statement                                                                    | WHITE    |
| The gems are not in the box with a unique statement              | This statement is unique                                   | The gems are not in the box with a unique statement                                                             | WHITE    |
| The gems are in the white box                                    | A box with a false statement contains the gems             | The statement on the white box is true                                                                          | BLUE     |
| The gems are in another box                                      | The truth is on another box                                | The words "another box" are on another box                                                                      | BLUE     |
| The gems are not in this box                                     | The blue box is true                                       | The gems are in this box                                                                                        | WHITE    |
| A box with a false statement contains the gems                   | The statement on the blue box is true                      | The blue box contains the gems                                                                                  | BLACK    |
| The gems are in the white box                                    | The other two statements are both true                     | The gems are not in the blue box                                                                                | BLACK    |
| The gems are in the black box                                    | This statement is of no help at all                        | This box and the blue box are both false                                                                        | BLACK    |
| There is only one true statement                                 | A gems are in a box with a false statement                 | There are two true statements                                                                                   | BLUE     |
| Only one box is true                                             | The black box contains the gems                            | The blue box contains the gems                                                                                  | WHITE    |
| There are two true boxes                                         | There are two empty boxes                                  | This box is empty                                                                                               | BLACK    |
| A box next to this box contains gems                             | (NOTHING)                                                  | A box next to this box displays a false statement                                                               | WHITE    |
| The white box is true                                            | The other two boxes are false                              | The other two boxes are empty                                                                                   | BLACK    |
| The empty boxes both have true statements                        | The blue box has a true statement                          | This box contains the gems                                                                                      | BLACK    |
| The gems are not in a box with a true statement                  | The statement on the blue box is true as is this statement | The gems are not in a box with a true statement                                                                 | WHITE    |
| This is the only true box                                        | The gems are in the other box with a true statement        | One of the other boxes is true                                                                                  | BLACK    |
| One of the other boxes is false                                  | You will open this box and find it empty                   | The blue box is true                                                                                            | WHITE    |
| Gems are in both the black box and the white box                 | Gems are in both the blue box and the black box            | Gems are not in the white box or the blue box                                                                   | BLACK    |
| The black box is true                                            | The gems are in the true box                               | The blue box is true                                                                                            | WHITE    |
| The gems are in the box with the word "blue" on it               | (NOTHING)                                                  | The gems are in a box that is actually blue                                                                     | BLACK    |
| One of the other two boxes is false                              | You will open this box and find it empty                   | The blue box is true                                                                                            | WHITE    |
| The gems are in the only true box                                | Only one statement is true                                 | The blue box contains the gems                                                                                  | BLUE     |
| The gems are in the only box with a true statement               | One of the other boxes is true                             | The gems are in the only box with a false statement                                                             | BLUE     |
| This box is empty                                                | A box with a false statement is empty                      | There are two false statements                                                                                  | WHITE    |
| This box is empty                                                | This box is empty                                          | This puzzle is harder than it seems                                                                             | BLACK    |
| Boxes next to this box contain gems                              | Boxes next to this box contain gems                        | Boxes next to this box contain gems                                                                             | WHITE    |
| The gems are in a box with a false statement                     | The blue box is false                                      | The white box is false                                                                                          | WHITE    |
| The gems are in this box                                         | This statement is of no help of all                        | The gems are in the blue box                                                                                    | BLUE     |
| There are two false statements                                   | This is the only true statement                            | The white box is empty                                                                                          | WHITE    |
| Only one statement is false                                      | Only one statement is true                                 | The gems are in a box with a false statement                                                                    | WHITE    |

</details>

Bonus solutions:

| Blue Box                                                         | White Box                                                  | Black Box                                                                                                       | Solution | Day |
|------------------------------------------------------------------|------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|----------|:---:|
| The gems are in the only true box.                               | Only one statement is true.                                | The gems are in the blue box.                                                                                   | BLACK    |  -  |
| This box's statement is both true and false.                     | The blue box contains the gems if its statement is false.  | This statement is as true as the white box's statement                                                          | BLUE     |  -  |
| Only one box is true                                             | The black box contains the gems                            | The blue box contains the gems                                                                                  | WHITE    |  -  |
| The gems are in this box                                         | This statement is of no help at all                        | The gems are in the blue box                                                                                    | BLUE     |  43 |
| The gems are in the black box                                    | Every statement with the word black is false               | The gems are in the blue box                                                                                    | BLACK    |  44 |

## References 

* https://gamerant.com/blue-prince-parlor-game-solution-three-boxes-puzzle-white-blue-black-box/
* https://www.reddit.com/r/BluePrince/comments/1k45il6/guide_solve_every_parlor_puzzle_using_truth_tables/