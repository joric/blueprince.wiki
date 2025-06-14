![puzzle-box-examples-1](https://github.com/user-attachments/assets/dad8ea7b-cb6f-4b56-9967-ca0367cf1935)
<br>_Courtesy of [dualshockers.com](https://www.dualshockers.com/blue-prince-how-to-solve-the-three-box-puzzle/). The answer is BLUE._

The solution is supposed to be logical. In case if two opposing statements on the boxes the remaining box has the prize.

1. There will be at least one box that displays only true statements.
2. There will be at least one box that displays only false statements.
3. Only one box has a prize within. The other two are always empty.

See [[Walkthrough#parlor]] for known solutions. Also see https://redd.it/1l7806z for solutions ripped from the game.

## Solvers

### Divadop

Uses JS/JEXL logical expressions to define statements on the boxes.

* Web: https://theshiftingquiet.github.io/Blue-Prince-Parlor-Solver/
* Source code: https://github.com/TheShiftingQuiet/Blue-Prince-Parlor-Solver
* Steam community: https://steamcommunity.com/sharedfiles/filedetails/?id=3481682257

There is even a built-in OCR, see https://youtu.be/5BayAGZtNHc

Examples (click on the solution to go to the pre-filled solver):

Blue Box | White Box | Black Box | Solution | 
|---|---|---|---|
|This bos is the black box|This box is the blue box|The box that claims to be black has the gems|[BLUE](https://theshiftingquiet.github.io/Blue-Prince-Parlor-Solver/?data=eyJibHVlIjp7ImNvdW50IjoxLCJzdGF0ZW1lbnRzIjpbeyJ0cnVlIjp7ImxhYmVsIjoiVEhJUyBCT1ggSVMgVEhFIEJMQUNLIEJPWC4iLCJqZXhsX2NvZGUiOiJ0aGlzLmNvbG9yID09ICdibGFjaycifSwiZmFsc2UiOnsibGFiZWwiOiIiLCJqZXhsX2NvZGUiOiIhKCB0aGlzLmNvbG9yID09ICdibGFjaycgKSJ9fV19LCJ3aGl0ZSI6eyJjb3VudCI6MSwic3RhdGVtZW50cyI6W3sidHJ1ZSI6eyJsYWJlbCI6IlRISVMgQk9YIElTIFRIRSBCTFVFIEJPWC4iLCJqZXhsX2NvZGUiOiJ0aGlzLmNvbG9yID09ICdibHVlJyJ9LCJmYWxzZSI6eyJsYWJlbCI6IiIsImpleGxfY29kZSI6IiEoIHRoaXMuY29sb3IgPT0gJ2JsdWUnICkifX1dfSwiYmxhY2siOnsiY291bnQiOjEsInN0YXRlbWVudHMiOlt7InRydWUiOnsibGFiZWwiOiJUSEUgQk9YIFRIQVQgQ0xBSU1TIFRPIEJFIEJMQUNLIEhBUyBUSEUgR0VNUy4iLCJqZXhsX2NvZGUiOiJibHVlLnN0YXRlbWVudHNbMF0gPT0gJ1RISVMgQk9YIElTIFRIRSBCTEFDSyBCT1guJyAmJiBjb250ZXh0LmJveFdpdGhHZW1zLmNvbG9yID09IGJsdWUuY29sb3IifSwiZmFsc2UiOnsibGFiZWwiOiIiLCJqZXhsX2NvZGUiOiIhKCBibHVlLnN0YXRlbWVudHNbMF0gPT0gJ1RISVMgQk9YIElTIFRIRSBCTEFDSyBCT1guJyAmJiBjb250ZXh0LmJveFdpdGhHZW1zLmNvbG9yID09IGJsdWUuY29sb3IgKSJ9fV19fQ)|
| The statement on the white box is true | There is a second wind-up key in this room | This box and the white box are both empty | [BLUE](https://theshiftingquiet.github.io/Blue-Prince-Parlor-Solver/?blueCount=1&Blue_s1_true_label=&Blue_s1_true_code=white.isTrue&Blue_s1_false_label=&Blue_s1_false_code=%21%28+white.isTrue+%29&whiteCount=1&White_s1_true_label=&White_s1_true_code=false&White_s1_false_label=&White_s1_false_code=%21%28+false+%29&blackCount=1&Black_s1_true_label=&Black_s1_true_code=black.isEmpty+%26%26+white.isEmpty&Black_s1_false_label=&Black_s1_false_code=%21%28+black.isEmpty+%26%26+white.isEmpty+%29) |
| * This box has at least two true statements.<br>* The Black Box has at least two true statements.<br>* The gems are in this box | * Every statement on the blue box is false<br>* Every statement on the black box is true<br>* The gems are in this box | * This is a true statement<br>* This is a true statement<br>* The gems are in this box | [BLUE](https://theshiftingquiet.github.io/Blue-Prince-Parlor-Solver/?blueCount=3&Blue_s1_true_label=always+true&Blue_s1_true_code=true&Blue_s1_false_label=impossible&Blue_s1_false_code=false&Blue_s2_true_label=The+Black+Box+has+at+least+two+true+statements.+%28always+true%29&Blue_s2_true_code=true&Blue_s2_false_label=impossible&Blue_s2_false_code=false&Blue_s3_true_label=The+gems+are+in+this+box&Blue_s3_true_code=blue.hasGems&Blue_s3_false_label=The+gems+are+in+white+or+black&Blue_s3_false_code=blue.isEmpty&whiteCount=3&White_s1_true_label=Every+statement+on+the+blue+box+is+false&White_s1_true_code=blue.isAllFalse&White_s1_false_label=Blue+has+at+least+one+true+statement&White_s1_false_code=%21blue.isAllFalse&White_s2_true_label=Every+statement+on+the+black+box+is+true&White_s2_true_code=black.isAllTrue&White_s2_false_label=Black+has+at+least+one+false+statement&White_s2_false_code=%21black.isAllTrue&White_s3_true_label=The+gems+are+in+this+box&White_s3_true_code=white.hasGems&White_s3_false_label=The+gems+are+in+blue+or+black&White_s3_false_code=white.isEmpty&blackCount=3&Black_s1_true_label=This+is+a+true+statement&Black_s1_true_code=true&Black_s1_false_label=paradox%2C+impossible&Black_s1_false_code=false&Black_s2_true_label=This+is+a+true+statement&Black_s2_true_code=true&Black_s2_false_label=paradox%2C+impossible&Black_s2_false_code=false&Black_s3_true_label=The+gems+are+in+this+box&Black_s3_true_code=black.hasGems&Black_s3_false_label=The+gems+are+in+blue+or+white&Black_s3_false_code=black.isEmpty) | 


## References 

* https://gamerant.com/blue-prince-parlor-game-solution-three-boxes-puzzle-white-blue-black-box/
* https://www.reddit.com/r/BluePrince/comments/1k45il6/guide_solve_every_parlor_puzzle_using_truth_tables/
* https://www.reddit.com/r/BluePrince/comments/1kpns4v/my_parlor_experience_on_later_days/