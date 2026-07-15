# Stockfish for Mac

Stockfish for Mac is a powerful chess analysis app. Play two-player games on the beautiful chess board, or get instant accurate analysis of any game.

[Stockfish for Mac web site](http://stockfishchess.org/mac/)

[Mac App Store download link](https://itunes.apple.com/us/app/stockfish/id801463932?ls=1&mt=12)

# Features

Stockfish for Mac has many of the essential features one would expect in a professional chess analysis application:

- Chess board with "Magic Move" animations, legal move highlight, best move arrow
- Can interface with any UCI chess engine
- Supports opening, viewing, and saving multi-game PGN files
- System hardware detection to load Apple Silicon, BMI2, or SSE4.1/POPCNT binaries
- MultiPV
- Undo/Redo
- Supports copying and pasting FEN strings
- Supports some UCI options

Features Stockfish for Mac does not have are currently open tickets in the issue tracker.

# Acknowledgements

Stockfish for Mac is powered by the open-source [Stockfish chess engine](https://github.com/official-stockfish/Stockfish). This project also uses source code from Tord Romstad's [Stockfish for iOS](https://itunes.apple.com/us/app/stockfish-chess/id305558605?mt=8) app.

The bundled engines are built from the official [Stockfish 18 `sf_18` source](https://github.com/official-stockfish/Stockfish/tree/sf_18) at commit `cb3d4ee9b47d0c5aae855b12379378ea1439675c`, with NNUE embedding disabled so all architectures share the bundled networks.

```sh
make -j8 profile-build ARCH=apple-silicon \
  COMP=clang ENV_CXXFLAGS=-DNNUE_EMBEDDING_OFF
```

Repeat the build with `ARCH=x86-64-bmi2` and `ARCH=x86-64-sse41-popcnt` for the Intel helpers.

# License

GPL version 3. Please submit pull requests if you make improvements to Stockfish for Mac!
