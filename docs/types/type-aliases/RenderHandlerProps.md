[**`astro-portabletext` v1.0.1 • Type Definitions**](../README.md)

---

# Type Alias: RenderHandlerProps\<T, Children\>

```ts
type RenderHandlerProps<T, Children> = object;
```

**`Internal`**

Properties for the `RenderHandler` function.

## Type Parameters

| Type Parameter                                                                            | Default type                                  | Description                  |
| ----------------------------------------------------------------------------------------- | --------------------------------------------- | ---------------------------- |
| <a id="type-parameter-t"></a> `T` _extends_ [`TypedObject`](../interfaces/TypedObject.md) | [`TypedObject`](../interfaces/TypedObject.md) | Type of Portable Text value. |
| <a id="type-parameter-children"></a> `Children`                                           | `unknown`                                     | Type of children.            |

## Properties

### Component

```ts
Component: Component<T>;
```

Component associated with the Portable Text node.

---

### props

```ts
props: Props<T>;
```

Props passed to the component.

---

### children?

```ts
children?: Children;
```

Children associated with the Portable Text node.

If the node is a custom [type](../interfaces/PortableTextComponents.md#type) or a
[TextNode](TextNode.md), then children will be `undefined`.
