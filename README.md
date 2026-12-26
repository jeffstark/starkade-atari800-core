# Atari800 for Starkade

The source code of Atari800 as used in [Starkade](https://starkade.app), an app for iPhone, iPad and Apple TV. It is
published here to meet the project's license. For Atari800 itself, go to the upstream project.

## Upstream

- atari800: https://github.com/libretro/libretro-atari800.git at 4e7fbc73765c1a9670c7506616046ad1d4ccda51

## Changes

The first commit is the upstream source, unmodified. Later commits contain Starkade's changes, made in 2026, along with
the scripts that build it. System ROM files that upstream includes but the build does not use are left out.

## Building

On a Mac with Xcode, CMake and Ninja:

    SKIP_FETCH=1 Cores/build-cores.sh atari800

The result is in `Cores/out` (iPhone and iPad) and `Cores/out-tv` (Apple TV).

## License

See `LICENSE.txt`. Starkade's changes are released under the same license as the code they modify. The software comes
without warranty. Starkade is not affiliated with the upstream project or with any console maker.

Questions about this copy: support@starkade.app
