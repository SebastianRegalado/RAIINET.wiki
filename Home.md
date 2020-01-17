**The Game of RAIINET**

In this project, your group will work together to produce the video game RAIInet, a game similar
in style to Stratego. RAIInet is a game played between two opposing players, who take on the role
of computer hackers. Each player controls eight pieces, called links. There are two different kinds
of links: viruses and data. Each player has two goals:
1. Download four data
2. Make the opponent download four viruses

Upon achieving either goal, the player wins the game. A game of RAIInet consists of an 8 * 8 board on which players secretly place links face down. In this way, only the player who placed the link knows whether it is data or a virus.
The layout of a turn is as follows:
1. Optionally, use a single ability.
2. Move one of your links in any cardinal direction.

After a legal movement, the turn passes to your opponent, and the game continues.
There are two ways to achieve your goals. Moving a link off the opponent's edge of the board
causes you to immediately download the moved link. There are two ways to force your opponent
to download your links: either by moving them onto the opponent's server ports or by losing to
their link in a battle. By keeping which links are viruses and which links are data hidden, you can
keep your opponent guessing as to what your game plan is!

**Links**

There are two kinds of links: data, and viruses. If at any point a player has downloaded four
data, they win the game. Conversely, if they have downloaded four viruses, they lose the game. In
addition to being viruses or data, links have a strength between 1 and 4, with 1 being the weakest
and 4 being the strongest. Initially, players are given viruses and data of each possible strength,
for a total of 8 links.

**Movement and Capturing**

Each turn you must move a single link you control one space in a cardinal direction. This movement
is subject to a few conditions:
1. You cannot move a link on top of another link you control (but can on top of an opponent's
link; see below).
2. You cannot move a link on top of your own server ports.
3. You cannot move a link o the edge of the board, except off the edge upon which your
opponent's links started. When you move a link o the edge in this way, you download that
link.
4. If a link moves into the opponent server port, it is downloaded by the opponent.
5. When a link is moved on top of a link controlled by an opposing player, both links are revealed
to all players and they battle; the winner is the player whose link had higher strength. In the
event of a tie, the initiating player wins the battle. After the battle, the winner downloads
the link of the loser.

After moving one link, your turn ends. This is the only way a turn can be ended; there is no
"pass" option.

**Abilities**

In addition to the basic movements, each player has a set of ve ability cards available to them at
the start of the game. Each card can only be used once per game; however, players select which
cards they wish to use, and can take up to 2 of each kind. For example, player 1 may decide to
start the game with two copies of the card Firewall, two copies of the card Download, and one copy
of the card Polarize. In this case, player 1 would be able to download two of player 2's links, by
using both their download cards.
The ve abilities your game must support are as follows:
1. Link boost modifies a link you control by making it move one additional square in each
direction when it moves. This allows the link to "jump over" obstacles. A link with a link
boost equipped may be unable to reach the opponent server port. This effect remains active
until the link is downloaded.
2. Firewall is played targeting any empty square on the board. When passing through this
square, opponent links are revealed and, if they are viruses, immediately downloaded by their
owner. A square with a firewall with it must be printed somehow on the display (e.g. with a
m for a firewall by player 1 and a w for a firewall by player 2) Links owned by the player who
placed firewall are unaffected by this ability.
3. Download immediately downloads an opponent link. It does not need to be revealed.
4. Polarize changes a data to a virus of the same strength, or vice versa.
5. Scan reveals the type and strength of any link on the eld.

On every turn, you may play one ability card you have not already used in the current game.
After doing so, its effects resolve and you cannot play any other abilities on that turn. After moving,
the turn will end.

**Winning and Losing**

When you have downloaded four data, regardless of their strength or who they belonged to originally, you win the game. Conversely, if you ever have downloaded four viruses, you immediately
lose the game.
Your program need not have a game over screen, but it must be clear that the program stopped
because a player won the game, and it must indicate which player won.

**Command Interpreter**

You interact with the system by issuing text-based commands. The following commands are supported:
1. move <A> <dir> moves the link A (where this can be any link you control) in the direction
dir, which can be any of up, down, left, right.
2. abilities displays the ability cards you have, together with an ID (from 1-5) and some
indication if the ability card has been used or not.
3. ability <N> uses the ability card with ID N. Some ability cards will require additional information, such as a target for Link Boost, or a square of the board for Firewall. Your program
must support giving links as targets using the alphabetical code shown in the display section;
so if ability 1 is Link Boost, ability 1 b attaches a Link Boost to the link b. Squares, such
as for Firewall, must be specified by row and then a column, where the top left corner is (0; 0).
For example, to place a firewall directly below one of player 1's server ports, one would use
ability 1 1 3 or ability 1 1 4, assuming that ability 1 is Firewall.
4. board displays the board in the format shown in the Display section.
5. sequence <file> Executes the sequence of commands found in file. This is to facilitate
the construction of test cases.
6. quit quits the game.

End-of-le (EOF) terminates the game.

**Command-line Interface**

Your program should support the following options on the command line:
1. -ability1 <order> specifies the abilities for player 1 (this is a list of the 5 abilities player
1 will use). If not specified, use the default set of abilities (Link boost, Firewall, Download,
Scan, Polarize in that order). The abilities are given by a string consisting of the first letter
of each ability. For example, the default order is -ability1 LFDSP. Ensure that when you
add new abilities, they start with dierent letters.
2. -ability2 <order> is as above but for the second player.
3. -link1 <order> species the order of links player 1 receives. The string <order> should
list what each link a, b, ..., h should be. For example, the example board in the display
section can be made with -p1order V1D4V3V2D3V4D2D1. If this argument is not specified,
your program should use the ordering V1V2V3V4D1D2D3D4.
4. -link2 <order> is as above but for the second player.
5. -graphics should enable your graphical interface.