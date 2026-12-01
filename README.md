# Dark Theme with Bloc

A small **Flutter** demo of **persistent dark/light theme switching**, built with the **Bloc** pattern (`flutter_bloc` + `hydrated_bloc`) and Material 3.

## Key Features

- ð One-tap **dark / light mode toggle**
- ð¾ Preference **persisted across restarts** with `hydrated_bloc` (`HydratedStorage`)
- ð¨ **Material 3** with an amber seed color for the light theme
- ð§ Clean feature-folder structure (`presentation/cubit` + `presentation/widgets`)

## Technologies

- **Flutter / Dart**
- **flutter_bloc / bloc** â state management (Cubit)
- **hydrated_bloc** + **path_provider** â persistence

## Getting Started

1. Install the [Flutter SDK](https://docs.flutter.dev/get-started/install).
2. Clone and run:

```bash
git clone https://github.com/Melika2082/Dark-Theme-With-Bloc.git
cd Dark-Theme-With-Bloc
flutter pub get
flutter run
```

## Project Structure

```
lib/
âââ features/
â   âââ darkmode/
â       âââ presentation/
â           âââ cubit/
â           â   âââ darkmode_cubit.dart    # ThemeCubit (HydratedCubit<bool>)
â           âââ widgets/
â               âââ darkmode_widget.dart   # Toggle UI
âââ main.dart
```
