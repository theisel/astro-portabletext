[**`astro-portabletext` v1.0.1 • Type Definitions**](../README.md)

---

# Type Alias: RenderHandler\<T, Children\>

```ts
type RenderHandler<T, Children> = (props) => any;
```

**`Internal`**

The shape of the render component function.

## Type Parameters

| Type Parameter                                                                            | Default type                                  | Description                  |
| ----------------------------------------------------------------------------------------- | --------------------------------------------- | ---------------------------- |
| <a id="type-parameter-t"></a> `T` _extends_ [`TypedObject`](../interfaces/TypedObject.md) | [`TypedObject`](../interfaces/TypedObject.md) | Type of Portable Text value. |
| <a id="type-parameter-children"></a> `Children`                                           | `unknown`                                     | Type of children.            |

## Parameters

| Parameter | Type                                                             |
| --------- | ---------------------------------------------------------------- |
| `props`   | [`RenderHandlerProps`](RenderHandlerProps.md)\<`T`, `Children`\> |

## Returns

`any`
