An unsorted list of real-world use cases.

```js
// Before
return item[item.length-1] === '/'
  ? Array.flattenOneLevel(
      yield crawlFolder(id, Git.fileTreeUrl(id, item))
    )

  : { type: 'file', name: Path.basename(item), path: item }

// After
return item[item.length-1] === '/'
  ? Git.fileTreeUrl(id, item)
    |> url => (yield crawlFolder(id, url))
    |> Array.flattenOneLevel

  : { type: 'file', name: Path.basename(item), path: item }
```