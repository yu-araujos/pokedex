# Pokédex

An Android application developed for **Escola Nova Era Tech** that lists Pokémon, supports real-time search, and shows a detailed view for each Pokémon. All data is **100% local**: no remote APIs, internet connection, or database required.

<img width="260" alt="Screenshot_20260928_140506" src="https://github.com/user-attachments/assets/855ec7ae-c0e5-462b-800c-589339d0d6d7" />
<img width="260" alt="Screenshot_20260928_140540" src="https://github.com/user-attachments/assets/b5e0830e-bf58-401c-a32b-d8481f40e524" />
<img width="260" alt="Screenshot_20260928_140517" src="https://github.com/user-attachments/assets/7f9abcf0-395d-4b7a-b6f1-402b5311c107" />

## Features

- **List View:** Displays sprite, formatted number (`#001`), name, and type badges.
- **Real-Time Search:** Filter Pokémon by name, number, or type.
- **Details Screen:** Shows description, height, weight, type chips, and base stat progress bars (HP, Attack, Defense, Sp. Atk, Sp. Def, Speed).
- **Favorites:** Toggle favorite status on the details screen (in-memory state).

The app includes 9 mock Pokémon provided by the `PokemonMock` object: Bulbasaur, Charmander, Squirtle, Pikachu, Meowth, Psyduck, Gengar, Eevee, and Snorlax. Sprites are stored locally in `res/drawable`.

## Tech Stack

| Item | Value |
| --- | --- |
| Language | Kotlin |
| UI Framework | Android XML Views + Material 3 (without Jetpack Compose) |
| Min SDK / Target SDK | 24 / 37 |
| AGP | 9.4.1 |
| Package Name | `br.com.escolanovaeratech.listapokemonmock` |

**Main Dependencies:** AppCompat, Material Components, ConstraintLayout, RecyclerView, and Activity KTX.  
*No ViewModel, Navigation Component, Retrofit, Room, Hilt/Koin, or image loading libraries are used to keep the codebase simple and beginner-friendly.*

## Architecture

Simple, Activity-centered architecture:

```
MainActivity  →  PokemonAdapter (ListAdapter + DiffUtil)
                      ↓ click (pokemon.id)
                DetailActivity
                      ↓
           PokemonMock.findById(id)
```

- **Model:** `PokemonModel` (data class) and `PokemonType` (enum with colors and icons)
- **Data:** `PokemonMock` — static list in memory
- **UI:** Activities + XML + `findViewById`
- **Navigation:** Explicit `Intent` via `DetailActivity.createIntent(context, pokemonId)`

## Project Structure

```
app/src/main/java/.../listapokemonmock/
├── MainActivity.kt              # List + Search view
├── DetailActivity.kt            # Details screen
├── adapter/PokemonAdapter.kt    # ListAdapter + ViewHolder
├── data/PokemonMock.kt          # 9 mock Pokémon dataset
└── model/
    ├── PokemonModel.kt
    └── PokemonType.kt
app/src/main/res/layout/
├── activity_main.xml
├── activity_detail.xml
├── item_pokemon.xml
├── view_type_chip.xml
├── view_detail_type_chip.xml
└── view_stat_row.xml
```

## How to Run

### Requirements
- Android Studio with Android SDK 37
- Emulator or physical device with **API Level 24+**

### Instructions
1. Open the project in Android Studio.
2. Sync Gradle.
3. Run the project on an emulator or connected device.

Or run via command line:
```bash
./gradlew :app:installDebug
```
