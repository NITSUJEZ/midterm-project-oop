# Inventory Management System

An academic C++ console project demonstrating object-oriented programming and basic inventory operations.

## Features

- Add, update, remove and search for inventory items by ID.
- Display item details in a formatted table.
- Sort items by quantity or price using bubble sort.
- Flag low-stock items (quantity of five or less).

## Run locally

With a C++17 compiler, from the repository root:

```sh
g++ -std=c++17 midtermproject_laurel.cpp -o inventory
./inventory
```

Choose option 1 to add an item, option 7 to display low-stock items, and option 8 to exit.

## Concepts practiced

Encapsulation, constructors, getter/setter methods, vectors, iteration, search, sorting and formatted console output.

This is a classroom exercise. Data is kept in memory; persistent storage and comprehensive input validation are not implemented.
