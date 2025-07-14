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

    const char* sfen =
        "startpos moves "
        "7g7f 8c8d 7i6h 3c3d 6g6f 7a6b 5g5f 5c5d 3i4h 3a4b 4i5h 4a3b 6i7h 5a4a 5i6i "
        "6a5b 6h7g 4b3c 8h7i 2b3a 3g3f 4c4d 5h6g 7c7d 4h3g 3a6d 7i6h 5b4c 6i7i 4a3a "
        "7i8h 3a2b 3g4f 6b5c 2i3g 9c9d 1g1f 1c1d 2g2f 6d7c 2h3h 3c2d 1i1h 9d9e 6f6e "
        "8d8e 3g2e 5c4b 3f3e 2d3e 4f3e 3d3e 1f1e S*3g 3h3i 1d1e 6e6d 7c6d 1h1e 1a1e "
        "S*6e 3g2f+ 6e6d 6c6d 3i3e S*2d 2e1c+ 2a1c P*1d 2d3e 6h3e P*1b 1d1c+ 1b1c B*7a "
        "2f2e 3e4d 4c4d 7a4d+ 4b3c N*3d 2b1b 4d3c 3b3c G*2b 8b2b 3d2b+ 1b2b R*8b P*3b 8b8a+";

    // Construct a state from sfen.
    nshogi_state_t* state = io_api->createStateFromSfen(sfen);

    // Get the sfen format from the state.
    io_api->stateToSfen(buffer, BUFFER_LENGTH, state);
    printf("%s\n", buffer);

    // If you want the sfen format at the current position,
    // you can get it via Position.
    io_api->positionToSfen(buffer, BUFFER_LENGTH, state_api->getPosition(state));
    printf("%s\n", buffer);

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

    auto sfen =
        "startpos moves "
        "7g7f 8c8d 7i6h 3c3d 6g6f 7a6b 5g5f 5c5d 3i4h 3a4b 4i5h 4a3b 6i7h 5a4a 5i6i "
        "6a5b 6h7g 4b3c 8h7i 2b3a 3g3f 4c4d 5h6g 7c7d 4h3g 3a6d 7i6h 5b4c 6i7i 4a3a "
        "7i8h 3a2b 3g4f 6b5c 2i3g 9c9d 1g1f 1c1d 2g2f 6d7c 2h3h 3c2d 1i1h 9d9e 6f6e "
        "8d8e 3g2e 5c4b 3f3e 2d3e 4f3e 3d3e 1f1e S*3g 3h3i 1d1e 6e6d 7c6d 1h1e 1a1e "
        "S*6e 3g2f+ 6e6d 6c6d 3i3e S*2d 2e1c+ 2a1c P*1d 2d3e 6h3e P*1b 1d1c+ 1b1c B*7a "
        "2f2e 3e4d 4c4d 7a4d+ 4b3c N*3d 2b1b 4d3c 3b3c G*2b 8b2b 3d2b+ 1b2b R*8b P*3b 8b8a+";

    // Construct a state from sfen.
    auto state = io::sfen::StateBuilder::newState(sfen);

    // Get the sfen format from the state.
    std::cout << io::sfen::stateToSfen(state) << std::endl;

    // If you want the sfen format at the current position,
    // you can get it via Position.
    std::cout << io::sfen::positionToSfen(state.getPosition()) << std::endl;

    return 0;
}
```

## Python

```python
import nshogi

sfen = "startpos moves " + \
    "7g7f 8c8d 7i6h 3c3d 6g6f 7a6b 5g5f 5c5d 3i4h 3a4b 4i5h 4a3b 6i7h 5a4a 5i6i " + \
    "6a5b 6h7g 4b3c 8h7i 2b3a 3g3f 4c4d 5h6g 7c7d 4h3g 3a6d 7i6h 5b4c 6i7i 4a3a " + \
    "7i8h 3a2b 3g4f 6b5c 2i3g 9c9d 1g1f 1c1d 2g2f 6d7c 2h3h 3c2d 1i1h 9d9e 6f6e " + \
    "8d8e 3g2e 5c4b 3f3e 2d3e 4f3e 3d3e 1f1e S*3g 3h3i 1d1e 6e6d 7c6d 1h1e 1a1e " + \
    "S*6e 3g2f+ 6e6d 6c6d 3i3e S*2d 2e1c+ 2a1c P*1d 2d3e 6h3e P*1b 1d1c+ 1b1c B*7a " + \
    "2f2e 3e4d 4c4d 7a4d+ 4b3c N*3d 2b1b 4d3c 3b3c G*2b 8b2b 3d2b+ 1b2b R*8b P*3b 8b8a+"

# Construct a state from sfen.
state = nshogi.io.sfen.make_state_from_sfen(sfen)

# Get the sfen format from the state.
print(state.to_sfen())

# If you want the sfen format at the current position,
# you can get it via Position.
print(state.position.to_sfen())
```

## Rust

```rust
use nshogi::state::State;
use nshogi::io::ToSfen;

fn main() {
    let sfen = concat!(
        "startpos moves ",
        "7g7f 8c8d 7i6h 3c3d 6g6f 7a6b 5g5f 5c5d 3i4h 3a4b 4i5h 4a3b 6i7h 5a4a 5i6i ",
        "6a5b 6h7g 4b3c 8h7i 2b3a 3g3f 4c4d 5h6g 7c7d 4h3g 3a6d 7i6h 5b4c 6i7i 4a3a ",
        "7i8h 3a2b 3g4f 6b5c 2i3g 9c9d 1g1f 1c1d 2g2f 6d7c 2h3h 3c2d 1i1h 9d9e 6f6e ",
        "8d8e 3g2e 5c4b 3f3e 2d3e 4f3e 3d3e 1f1e S*3g 3h3i 1d1e 6e6d 7c6d 1h1e 1a1e ",
        "S*6e 3g2f+ 6e6d 6c6d 3i3e S*2d 2e1c+ 2a1c P*1d 2d3e 6h3e P*1b 1d1c+ 1b1c B*7a ",
        "2f2e 3e4d 4c4d 7a4d+ 4b3c N*3d 2b1b 4d3c 3b3c G*2b 8b2b 3d2b+ 1b2b R*8b P*3b 8b8a+"
    );

    // Construct a state from sfen.
    let state = State::from_sfen(sfen).unwrap();

    // Get the sfen format from the state.
    println!("{}", state.to_sfen());

    // If you want the sfen format at the current position,
    // you can get it via Position.
    println!("{}", state.get_position().to_sfen());
}
```