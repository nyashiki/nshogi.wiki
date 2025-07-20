## C

```c
#include <assert.h>
#include <nshogi/c_api.h>

#define BUFFER_LENGTH 1024

int main() {
    nshogi_api_t* api = nshogiApi();
    nshogi_state_api_t* state_api = api->stateApi();
    nshogi_position_api_t* position_api = api->positionApi();
    nshogi_io_api_t* io_api = api->ioApi();

    // Set up the initial state.
    nshogi_state_t* state = io_api->createStateFromSfen("startpos");

    // Construct a move from sfen.
    nshogi_move_t move = io_api->createMoveFromSfen(state, "2g2f");

    // Check if there is no piece on the square of 2f.
    assert(
        NSHOGI_PK_EMPTY ==
        position_api->pieceOn(state_api->getPosition(state), NSHOGI_SQUARE_2F)
    );

    // Apply the move.
    state_api->doMove(state, move);

    // Check if a black pawn on the square of 2f.
    assert(
        NSHOGI_PK_BLACKPAWN ==
        position_api->pieceOn(state_api->getPosition(state), NSHOGI_SQUARE_2F)
    );

    // Undo the move.
    state_api->undoMove(state);

    // Check if there is no piece on the square of 2f.
    assert(
        NSHOGI_PK_EMPTY ==
        position_api->pieceOn(state_api->getPosition(state), NSHOGI_SQUARE_2F)
    );

    // Destroy the state.
    state_api->destroyState(state);
    return 0;
}
```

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

## Python

```python
import nshogi

# Set up the initial state.
state = nshogi.io.sfen.make_state_from_sfen("startpos")

# Construct a move from sfen.
move = nshogi.io.sfen.move_from_sfen(state, "2g2f")

# Check if there is no piece on the square of 2f.
assert nshogi.Piece.EMPTY == state.position.get_piece_on(nshogi.Square.SQ2F)

# Apply the move.
state.do_move(move)

# Check if a black pawn on the square of 2f.
assert nshogi.Piece.BLACK_PAWN == state.position.get_piece_on(nshogi.Square.SQ2F)

# Undo the move.
state.undo_move()

# Check if there is no piece on the square of 2f.
assert nshogi.Piece.EMPTY == state.position.get_piece_on(nshogi.Square.SQ2F)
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