[**`astro-portabletext` v1.1.0 • Type Definitions**](../README.md)

---

# Type Alias: RenderOptions

```ts
type RenderOptions = object;
```

Options for the `render` function accessed via `usePortableText`.

## Properties

### type?

```ts
type?: RenderHandler<TypedObject, never>;
```

Custom render function for custom types.

---

### block?

```ts
block?: RenderHandler<Block>;
```

Custom render function for block nodes.

---

### list?

```ts
list?: RenderHandler<List>;
```

Custom render function for list nodes.

---

### listItem?

```ts
listItem?: RenderHandler<ListItem>;
```

Custom render function for list item nodes.

---

### mark?

```ts
mark?: RenderHandler<Mark>;
```

Custom render function for mark nodes.

---

### text?

```ts
text?: RenderHandler<TextNode, never>;
```

Custom render function for text nodes.

---

### hardBreak?

```ts
hardBreak?: RenderHandler<TextNode, never>;
```

Custom render function for hard breaks.
