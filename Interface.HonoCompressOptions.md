[hono-compress](Home) / HonoCompressOptions

# Interface: HonoCompressOptions

Defined in: [types.ts:102](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L102)

## Properties

<table>
<thead>
<tr>
<th>Property</th>
<th>Type</th>
<th>Description</th>
<th>Defined in</th>
</tr>
</thead>
<tbody>
<tr>
<td>

<a id="property-encoding"></a> `encoding?`

</td>
<td>

`"zstd"` | `"br"` | `"gzip"` | `"deflate"`

</td>
<td>

Algorithm to be used to compress the response content

</td>
<td>

[types.ts:106](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L106)

</td>
</tr>
<tr>
<td>

<a id="property-encodings"></a> `encodings?`

</td>
<td>

(`"zstd"` | `"br"` | `"gzip"` | `"deflate"`)\[]

</td>
<td>

List of algorithms allowed to be used to compress the response content

</td>
<td>

[types.ts:111](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L111)

</td>
</tr>
<tr>
<td>

<a id="property-fallback"></a> `fallback?`

</td>
<td>

`"zstd"` | `"br"` | `"gzip"` | `"deflate"`

</td>
<td>

Algorithm to be used as fallback to compress the response content if no accept-encoding header is provided by the client

</td>
<td>

[types.ts:116](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L116)

</td>
</tr>
<tr>
<td>

<a id="property-force"></a> `force?`

</td>
<td>

`boolean`

</td>
<td>

Forces content compression even if the response content-type cannot be determined and the cache-control is set to no-transform

</td>
<td>

[types.ts:121](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L121)

</td>
</tr>
<tr>
<td>

<a id="property-strict"></a> `strict?`

</td>
<td>

`boolean`

</td>
<td>

Disables response content compression if request header x-no-compression has been provided by the client

</td>
<td>

[types.ts:126](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L126)

</td>
</tr>
<tr>
<td>

<a id="property-streaming"></a> `streaming?`

</td>
<td>

`boolean`

</td>
<td>

Enables to always streaming compressed response content

</td>
<td>

[types.ts:131](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L131)

</td>
</tr>
<tr>
<td>

<a id="property-bun"></a> `bun?`

</td>
<td>

`boolean`

</td>
<td>

Allows Bun compressor to be used

</td>
<td>

[types.ts:136](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L136)

</td>
</tr>
<tr>
<td>

<a id="property-node"></a> `node?`

</td>
<td>

`boolean`

</td>
<td>

Allows Node compressor to be used

</td>
<td>

[types.ts:141](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L141)

</td>
</tr>
<tr>
<td>

<a id="property-threshold"></a> `threshold?`

</td>
<td>

`number`

</td>
<td>

The minimum size in bytes for a response content to be compressed

</td>
<td>

[types.ts:146](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L146)

</td>
</tr>
<tr>
<td>

<a id="property-zstdlevel"></a> `zstdLevel?`

</td>
<td>

[`ZstdLevel`](TypeAlias.ZstdLevel)

</td>
<td>

Zstandard algorithm compression level

</td>
<td>

[types.ts:151](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L151)

</td>
</tr>
<tr>
<td>

<a id="property-zstdoptions"></a> `zstdOptions?`

</td>
<td>

[`ZstdOptions`](TypeAlias.ZstdOptions)

</td>
<td>

Zstandard algorithm compression options

</td>
<td>

[types.ts:156](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L156)

</td>
</tr>
<tr>
<td>

<a id="property-brotlilevel"></a> `brotliLevel?`

</td>
<td>

[`BrotliLevel`](TypeAlias.BrotliLevel)

</td>
<td>

Brotli algorithm compression level

</td>
<td>

[types.ts:161](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L161)

</td>
</tr>
<tr>
<td>

<a id="property-brotlioptions"></a> `brotliOptions?`

</td>
<td>

`BrotliOptions`

</td>
<td>

Brotli algorithm compression options

</td>
<td>

[types.ts:166](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L166)

</td>
</tr>
<tr>
<td>

<a id="property-gziplevel"></a> `gzipLevel?`

</td>
<td>

[`ZlibLevel`](TypeAlias.ZlibLevel)

</td>
<td>

Gzip algorithm compression level

</td>
<td>

[types.ts:171](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L171)

</td>
</tr>
<tr>
<td>

<a id="property-gzipoptions"></a> `gzipOptions?`

</td>
<td>

[`ZlibOptions`](TypeAlias.ZlibOptions)

</td>
<td>

Gzip algorithm compression options

</td>
<td>

[types.ts:176](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L176)

</td>
</tr>
<tr>
<td>

<a id="property-deflatelevel"></a> `deflateLevel?`

</td>
<td>

[`ZlibLevel`](TypeAlias.ZlibLevel)

</td>
<td>

Deflate algorithm compression level

</td>
<td>

[types.ts:181](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L181)

</td>
</tr>
<tr>
<td>

<a id="property-deflateoptions"></a> `deflateOptions?`

</td>
<td>

[`ZlibOptions`](TypeAlias.ZlibOptions)

</td>
<td>

Deflate algorithm compression options

</td>
<td>

[types.ts:186](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L186)

</td>
</tr>
<tr>
<td>

<a id="property-filter"></a> `filter?`

</td>
<td>

[`CompressionCallback`](TypeAlias.CompressionCallback)

</td>
<td>

Custom override filtering function

</td>
<td>

[types.ts:191](https://github.com/vuolter/hono-compress/blob/c8d55e5c2db4f8f56d007299fac44d7579cfe8f5/src/types.ts#L191)

</td>
</tr>
</tbody>
</table>
