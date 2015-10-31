TournamentMango currently only supports two scoring functions: Simple and ELL.

# Simple
Simple scoring is, well, simple. It's calculated like so: `(wins - losses)`.

# ELL
ELL scoring is a bit more complex. It takes into account every match the player has ever played. The formula is as follows: `(400 * (wins - losses) + x) / y`. `x` is the point total of every opponent ever played, and `y` is the number of opponents ever played.