## C++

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

## Rust

```rust
use nshogi::state::State;
use nshogi::types::Move;
use nshogi::types::Piece;
use nshogi::types::Square;

fn main() {
    // Set up the initial state.
    let mut state = State::from_sfen("startpos").unwrap();

    // Construct a move from sfen.
    let m = Move::from_sfen(&state, "2g2f").unwrap();

    // Check if there is no piece on the square of 2f.
    assert_eq!(Piece::EMPTY, state.get_position().piece_on(Square::SQ_2F));

    // Apply the move.
    state.do_move(m);

    // Check if a black pawn on the square of 2f.
    assert_eq!(
        Piece::BLACK_PAWN,
        state.get_position().piece_on(Square::SQ_2F)
    );

    // Undo the move.
    state.undo_move();

    // Check if there is no piece on the square of 2f.
    assert_eq!(Piece::EMPTY, state.get_position().piece_on(Square::SQ_2F));
}
```