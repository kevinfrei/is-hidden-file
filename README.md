# @freik/is-hidden-file

[Latest Version on NPM here](https://www.npmjs.com/package/@freik/is-hidden-file)

Check if a file/folder is hidden on Windows, MacOS, and Linux/Unix platforms.

> Forked from
> [kimlimjustin/is-hidden-file](https://github.com/kimlimjustin/is-hidden-file)
> and switched to the Foreign File Interface in both Node and Bun, instead of
> requiring a C++ build toolchain on Windows, along with other fixes. (The
> original has a nasty memory leak in the C++ code.)

## Release Note

### 2.1.0

- I published before testing on Mac. Oops. 2.0.0 only works on Windows. Use
  2.1.0.
- Also added the optional options parameter, cuz why not.

### 2.0.0

- Don't use this one. It's kinda busted.
- I went back and revisited this recently, removing the CommonJS module from the
  package.
- While I was at it, switched to use Node and Bun's build in support for
  invoking a DLL directly from within Javascipt
- This also allowed the eradication of C++ toolchain requirement.
- As an added bonus, this will not slow down your `npm`/`bun install`s at all!

## Details:

This isn't too hard, but getting it to answer the question correctly across
Windows, Unix, and MacOS isn't as easy as you might expect. Basically:

- On \*nix: Check file name starts with `.`.
- On Windows: Check if the file is hidden using native code.

## Installation

- npm: `npm i @freik/is-hidden-file`
- bun: `bun i @freik/is-hidden-file`

## Usage

It's packaged as only ESM, now, because the whole ecosystem has finally gotten
to a place where I don't care about CJS anymore.

Here's the entire typescript module definition:

```ts
export declare function isHiddenFile(
  path: string,
  options?: {
    dotIsHidden: boolean;
  },
): boolean;
```

### Using [node.js](https://nodejs.org) or [bun](https://bun.com) with or without typescript

```ts
import { isHiddenFile } from '@freik/is-hidden-file';

console.log(isHiddenFile('.git')); // true
console.log(isHiddenFile('README.md')); // false
```

For some flexible Windows options, you can also say that a preceding '.' makes
it hidden on Windows because all those !@#$ \*nix-only developers that drop a
bunch of crap in `%USERPROFILE%\.<directory>` think those are hidden in
Windows...

```ts
import { isHiddenFile } from '@freik/is-hidden-file';

// False on Windows, true on *nix
console.log(isHiddenFile('c:/users/freik/.bun'));
// True everywhere:
console.log(isHiddenFile('c:/users/freik/.bun', { dotIsHidden: true }));
```

## License

MIT, cuz that's what the original was licensed with. At this point, I think it's
all effectively "rewritten" but whatever. I don't care what you do with it.
