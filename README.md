# `@portabletext/block-tools`

> Convert HTML to Portable Text with a Sanity schema

> [!TIP]
> For new code, use [`@portabletext/html`](https://github.com/portabletext/editor/tree/main/packages/html) with [`@portabletext/sanity-bridge`](https://github.com/portabletext/sanity-bridge). This package is a thin wrapper around the two:
>
> ```ts nocheck
> import {htmlToPortableText} from '@portabletext/html'
> import {sanitySchemaToPortableTextSchema} from '@portabletext/sanity-bridge'
>
> const blocks = htmlToPortableText(html, {
>   schema: sanitySchemaToPortableTextSchema(blockContentType),
> })
> ```

- [HTML to Portable Text guide](https://www.portabletext.org/conversion/html-to-portable-text/)
- [`@portabletext/html` README](https://github.com/portabletext/editor/blob/main/packages/html/README.md): rules, whitespace handling, image matchers and paste sources
- [Changelog](./CHANGELOG.md)

## Installation

```bash
npm install @portabletext/block-tools @sanity/schema
```

## Usage

```ts nocheck
import {htmlToBlocks} from '@portabletext/block-tools'
import {Schema} from '@sanity/schema'

const defaultSchema = Schema.compile({
  name: 'myBlog',
  types: [
    {
      type: 'object',
      name: 'blogPost',
      fields: [
        {title: 'Title', type: 'string', name: 'title'},
        {title: 'Body', name: 'body', type: 'array', of: [{type: 'block'}]},
      ],
    },
  ],
})

const blockContentType = defaultSchema
  .get('blogPost')
  .fields.find((field) => field.name === 'body').type

const blocks = htmlToBlocks(
  '<html><body><h1>Hello world!</h1></body></html>',
  blockContentType,
)
```

In Node.js, pass a `parseHtml` option, usually with JSDOM:

```ts nocheck
import {htmlToBlocks} from '@portabletext/block-tools'
import {JSDOM} from 'jsdom'

const blocks = htmlToBlocks(html, blockContentType, {
  parseHtml: (html) => new JSDOM(html).window.document,
})
```

## API

### `htmlToBlocks(html, blockContentType, options?)`

Converts HTML to Portable Text blocks using a Sanity block content type. It takes the same `parseHtml`, `rules` and `keyGenerator` options as `@portabletext/html`. Two options have different names:

- `unstable_whitespaceOnPasteMode` (`'preserve' | 'remove' | 'normalize'`), called `whitespaceMode` in `@portabletext/html`.
- `matchers.image` (block images) and `matchers.inlineImage` (inline images), a single `types.image` in `@portabletext/html`. Both are called with `{context, props}`, where `props` holds the `<img>` attributes, including `src` and `alt`.

### `@portabletext/block-tools/rules`

Re-exports the table rules from `@portabletext/html/rules`: the `createTableRule` and `createFlattenTableRule` functions, and the `TableRuleContainers` type. Pass the rules they return in the `rules` option. They take a Portable Text schema, not a Sanity type; convert yours with `sanitySchemaToPortableTextSchema` from [`@portabletext/sanity-bridge`](https://github.com/portabletext/sanity-bridge). Options and output: [Table deserialization](https://github.com/portabletext/editor/blob/main/packages/html/README.md#table-deserialization) and [Table flattening](https://github.com/portabletext/editor/blob/main/packages/html/README.md#table-flattening).

```ts nocheck
import {htmlToBlocks} from '@portabletext/block-tools'
import {createTableRule} from '@portabletext/block-tools/rules'
import {sanitySchemaToPortableTextSchema} from '@portabletext/sanity-bridge'

const schema = sanitySchemaToPortableTextSchema(blockContentType)

const blocks = htmlToBlocks(html, blockContentType, {
  rules: [createTableRule({schema})],
})
```

### `normalizeBlock(block, options?)`

Gives a block a `_key`. A text block also gets `children` and `markDefs`, and its children get new keys.

```ts
import {normalizeBlock} from '@portabletext/block-tools'

const normalized = normalizeBlock({
  _type: 'block',
  children: [{_type: 'span', text: 'Hello', marks: ['strong']}],
})
// => { _key: '...', _type: 'block', children: [{ _key: '...', _type: 'span', text: 'Hello', marks: ['strong'] }], markDefs: [] }
```

Options:

- `allowedDecorators` (`string[]`): removes span marks that are neither listed nor a `_key` in the block's `markDefs`. When omitted, marks are left alone.
- `blockTypeName` (`string`, default `'block'`): the `_type` of text blocks. Other blocks only get a `_key`.
- `keyGenerator` (`() => string`, default random keys): generates the added keys.

## Related packages

- [`@portabletext/html`](https://github.com/portabletext/editor/tree/main/packages/html): HTML to Portable Text without Sanity
- [`@portabletext/sanity-bridge`](https://github.com/portabletext/sanity-bridge): converts the Sanity schema this package takes
- [`@portabletext/schema`](https://github.com/portabletext/editor/tree/main/packages/schema): the Portable Text schema used by the table rules

## License

MIT
