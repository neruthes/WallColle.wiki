## Introduction

We are in good faith that you have mastered the fundamentals of how to maintain packages for AOSC OS, and here we will discuss the specific scenario of maintaining wallpaper collections.

## Catalog

1. Define a Pack in WallColle
2. Make a Pack in WallColle
3. Build with Ciel

## 1. Define a Pack in WallColle

### Before Everything

You need to know how WallColle itself works as a wallpaper contributing system. Read its README.

### Get Started

Defining a pack in WallColle is easy.

You may create a text file in `./packs`. For example, let it be `./packs/mypack`.

### Pack Definition File Format

Each line represents a wallpaper. Empty lines are ignored. Lines starting with "# " are comments.

For example, your definition file may look like:

```
# This is "mypack"
neruthes:6
neruthes:7
neruthes:8
```

These lines define that this pack contains 3 wallpapers. Their namespaced IDs are 6, 7, and 8. They all belong to the contributor `neruthes`. The contributor username and the namespaced ID are separated by a colon (`:`) character.

## 2. Make a Pack in WallColle

### Dependencies

You will need Nodejs to make a pack.

### Making

Making a pack is simple.

```
node make.js mypack DESTDIR VARIANT
```

This command will make the pack which we just defined above.

You can let DESTDIR be `.` for now. With this parameter, you may specify the desired output base directory.

VARIANT should be `NORMAL`. However, if building for Retro, VARIANT should be `RETRO`.

### Outputs

You may look into `./dist`. This directory is a generic output. You may generate some tarball with this directory.

For AOSC OS, we need to focus on `./usr`. This directory is what we want to merge into the real `/usr` on the system of a user.

### Cleaning

Sometimes you may want to clear the output in order to make another pack.

```
bash clean.sh
```

## 3. Build with Ciel

### Create a New Package

We keep a constant string `extra-wallpapers/aosc-wallpapers-` in mind as $PREFIX.

If the pack name is `mypack`, then the package name in ACBS should be `aosc-wallpapers-mypack` under class `extra-wallpapers`.

### Spec

First, the `spec` file:

```
VER=0.1.0
GITSRC="https://github.com/AOSC-Dev/WallColle.git"
GITCO="master"
```

### Defines

Then, the `autobuild/defines` file:

```
PKGNAME=aosc-wallpapers-mypack
PKGDES="AOSC Wallpapers: MyPack"
BUILDDEP="nodejs"
PKGSEC=wallpapers

ABHOST=noarch
```

### Build

Last, the `autobuild/build` file:

```
abinfo "Installing wallpaper pack \"MyPack\" from WallColle..."
node make.js mypack $PKGDIR
```

Notice that we are using $PKGDIR here as the DESTDIR parameter.

### Continue in Ciel

```
ciel build -i testing-proposed aosc-wallpapers-mypack
```