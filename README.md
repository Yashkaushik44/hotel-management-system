# Hotel Management System

A C17 terminal application for practicing hotel guest record management. It uses arrays to hold up to 50 active guest records while the program is running. Each record contains a name, a phone number, and a planned stay length.

## What it does

- Add a guest record, with names that can contain spaces.
- List active guest records.
- Look up a guest using the current one-based slot number.
- Check out a guest by slot number. Later records shift up to fill the gap.

## Build and run

You need a C17 compiler (such as GCC or Clang) and CMake 3.21 or later. No external libraries or database are required.

From the repository root, run:

```sh
cmake -S . -B build
cmake --build build
./build/hotel_management_system
```

Choose `1` to add a guest, `2` to list all guests, `3` to check out, `4` to search, or `0` to exit. For a quick demo, enter a fictional guest name, a placeholder phone number, and a stay of two days. Search for slot `1`, then check it out.

## Project layout

- `src/main.c` contains the menu loop and in-memory arrays.
- The other files under `src/` handle adding, listing, searching, and checking out guests.
- `include/` contains the shared declarations and menu header.

## Limitations

This is a learning project, not a production booking system. Exiting discards all records. Slot numbers are not permanent room IDs and can change after checkout. Search and checkout do not reliably reject inactive slots, so use only slots that currently contain guests. Enter valid numeric menu choices and stay lengths, and use fictional data in demos.

## License

[MIT](LICENSE)
