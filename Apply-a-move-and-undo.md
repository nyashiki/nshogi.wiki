```c++
#include <nshogi/core/initializer.h>
#include <nshogi/core/state.h>
#include <nshogi/core/statebuilder.h>
#include <nshogi/core/movegenerator.h>
#include <nshogi/io/sfen.h>

#include <iostream>

int main() {
    using namespace nshogi;

    // Initialize the library.
    core::initializer::initializeAll();

    // Set up the initial state.
    auto state = core::StateBuilder::getInitialState();

    // Construct a move from sfen.
    auto move = io::sfen::sfenToMove32(state.getPosition(), "2g2f");

    // Check if there is no piece on the square of 2f.
    std::cout <<
        (state.getPosition().pieceOn(core::Square::Sq2F) == core::PK_Empty ? "True" : "False")
        << std::endl;

    // Apply a move.
    state.doMove(move);

    // Check if a black pawn on the square of 2f.
    std::cout <<
        (state.getPosition().pieceOn(core::Square::Sq2F) == core::PK_BlackPawn ? "True" : "False")
        << std::endl;

    // Undo the move.
    state.undoMove();

    // Check if there is no piece on the square of 2f.
    std::cout <<
        (state.getPosition().pieceOn(core::Square::Sq2F) == core::PK_Empty ? "True" : "False")
        << std::endl;

    return 0;
}
```