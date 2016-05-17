An unsorted list of real-world use cases.

```js
// Before
return item[item.length-1] === '/'
  ? Array.flattenOneLevel(
      await crawlFolder(githubToken, course_name_id, Git.fileTreeUrl(course_name_id, item))
    )

  : { type: 'file', name: Path.basename(item), path: item }

// After
return item[item.length-1] === '/'
  ? Git.fileTreeUrl(course_name_id, item)
    |> url => await crawlFolder(githubToken, course_name_id, url)
    |> Array.flattenOneLevel

  : { type: 'file', name: Path.basename(item), path: item }
```