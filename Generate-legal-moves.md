## C

```c
#include <stdio.h>
#include <stdlib.h>
#include <nshogi/c_api.h>

#define BUFFER_LENGTH 1024

int main() {
    nshogi_api_t* api = nshogiApi();
    nshogi_state_api_t* state_api = api->stateApi();
    nshogi_io_api_t* io_api = api->ioApi();

    char* buffer = malloc(BUFFER_LENGTH);

    // Set up the initial state.
    nshogi_state_t* state = io_api->createStateFromSfen("startpos");

    // Generate legal moves.
    nshogi_move_t moves[1024];
    int move_count = state_api->generateMoves(state, 1, moves);

    // Print all moves in sfen format.
    printf("move_count: %d\n", move_count);
    for (int i = 0; i < move_count; ++i) {
        io_api->moveToSfen(buffer, moves[i]);
        printf("%s\n", buffer);
    }

    // Destroy the state.
    state_api->destroyState(state);

    free(buffer);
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

  `  // Generate legal moves.
    auto moves = core::MoveGenerator::generateLegalMoves(state);

    // Print all moves in sfen format.
    std::cout << "moves.size(): " << moves.size() << std::endl;
    for (const auto& move : moves) {
        std::cout << io::sfen::move32ToSfen(move) << std::endl;
    }

    return 0;
}
```

## Python

```python
import nshogi

# Set up the initial state.
state = nshogi.io.sfen.make_state_from_sfen("startpos")

# Generate legal moves.
legal_moves = state.legal_moves

# Print all moves in sfen format.
for move in legal_moves:
    print(nshogi.io.sfen.stringify(move))
```

## Rust

```rust
use nshogi::state::State;
use nshogi::io::ToSfen;

fn main() {
    // Set up the initial state.
    let state = State::from_sfen("startpos").unwrap();

    // Generate legal moves.
    let moves = state.generate_legal_moves();

    // Print all moves in sfen format.
    for m in moves {
        println!("{}", m.to_sfen());
    }
}
```