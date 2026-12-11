# astro-portabletext

[![npm version](https://img.shields.io/npm/v/astro-portabletext.svg?style=flat-square)](https://npmjs.com/package/astro-portabletext)
[![npm downloads](https://img.shields.io/npm/dm/astro-portabletext.svg?style=flat-square)](https://npmjs.com/package/astro-portabletext)
![license](https://img.shields.io/npm/l/astro-portabletext?style=flat-square)

A native [Astro](https://astro.build/) renderer for the [Portable Text](https://portabletext.org/) content format.

**Prerequisites:**

- Astro (`>=4.6.0`)
- Node.js (`>=22.12.0`)

**Installation:**

```sh
npm install astro-portabletext
```

## Quick Start

```tsx
---
import { PortableText } from "astro-portabletext";

const payload = [
  // Portable Text payload
];

const components = {
  // Custom components
};
---

<PortableText value={payload} {components} />
```

## Features

- **Core components** for standard rich text elements.
- **Custom rendering** using Astro `slots` or custom `components`.
- **Flexible control** with the `render` function via `usePortableText`.
- **CMS-agnostic design** for any Portable Text source.
- **TypeScript support** with dedicated type exports (`astro-portabletext/types`).

## Ecosystem

`astro-portabletext` supports Portable Text from any content source, including [Sanity](https://www.sanity.io/), and is used by [EmDash](https://emdashcms.com/), an open-source CMS built for Astro.

## Demonstration

View live examples:

[![Open in StackBlitz](https://developer.stackblitz.com/img/open_in_stackblitz.svg)](https://stackblitz.com/github/theisel/astro-portabletext/tree/main/demo)
[![Open in CodeSandbox](https://assets.codesandbox.io/github/button-edit-lime.svg)](https://codesandbox.io/p/sandbox/github/theisel/astro-portabletext/tree/main/demo)

## Resources

- [Documentation](docs/README.md)
- [Examples](examples/README.md)
- [llms.txt](astro-portabletext/llms.txt)

## Contributing

We welcome contributions to improve `astro-portabletext`!

If you find a bug or have a feature request, please open an [issue](https://github.com/theisel/astro-portabletext/issues).
If you'd like to contribute code, feel free to submit a [pull request](https://github.com/theisel/astro-portabletext/pulls).

## License

[ISC](LICENSE)
