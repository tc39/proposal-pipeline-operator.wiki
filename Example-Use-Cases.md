An unsorted, incomplete list of real-world use cases, for each of the [four pipeline proposals](.).

## F# Pipes

### Straight-forward Cases

```js
// Before
if ( cache && localStorage.getItem(endpoint) ) {
  return m.prop( JSON.parse( localStorage.get(endpoint) ) )
}

// After
if ( cache && localStorage.getItem(endpoint) ) {
  return endpoint
      |> localStorage.get
      |> JSON.parse
      |> m.prop
}

// Alternatively
if ( cache && localStorage.getItem(endpoint) ) {
  return endpoint |> localStorage.get |> JSON.parse |> m.prop
}
```

### Quick Debugging

Easy to type & delete logging, assuming you have a friendly log function on hand.

```js
function log (message) {
  return function (subject) {
    console.log(message, subject)
    return subject
  }
}


// Before
unify( env, constraints.map( c => t.substitute(subst, c) ) )

// After
constraints.map( c => t.substitute(subst, c) )
|> unify.papp(env)

// After, with debugging
constraints.map( c => t.substitute(subst, c) )
|> log("Constraints:")
|> unify.papp(env)
```

### Usage with Ternary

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
    |> url => crawlFolder(githubToken, course_name_id, url)
    |> await
    |> Array.flattenOneLevel

  : { type: 'file', name: Path.basename(item), path: item }
```

### Usage with const

```js
// Before
let items = base64ToJSON(response.data.content)
items = Array.isArray(items) ? items : [items]

// After
const items = base64ToJSON(response.data.content)
              |> x => Array.isArray(x) ? x : [x]
```

### Functional Updates

```js
// Before:
return Event.create(
  Object.assign(attrs, { parent_id: parentId, status: 'draft' })
)

// After:
return Object.assign(attrs, { parent_id: parentId, status: 'draft' })
  |> Event.create
```

## Hack Pipes
From the [Hack-pipes explainer](https://github.com/js-choi/proposal-hack-pipes/blob/master/README.md).

<table>
<thead>
<tr>
<th>Status quo
<th>With Hack pipes

<tbody>
<tr>
<td>

```js
parsed = buildFragment(
  [ data ], context, scripts
);
return jQuery.merge(
  [], parsed.childNodes
);
```
From [jquery/src/core/parseHTML.js][].

<td>

```js
return data
 |> buildFragment([?], context, scripts)
 |> ?.childNodes
 |> jQuery.merge([], ?);
```

<tr>
<td>

```js
function listCacheHas (key) {
  return assocIndexOf(this.__data__, key)
    > -1;
}
```
From [lodash.js version 4.17.20][].

<td>

```js
function listCacheHas (key) {
  return this.__data__
   |> assocIndexOf(?, key)
   |> ? > -1;
}
```

<tr>
<td>

```js
return _.filter(obj,
  _.negate(cb(pred)),
  context
);
```
From [underscore.js][].

<td>

```js
return pred
 |> cb(?)
 |> _.negate(?)
 |> _.filter(obj, ?, context);
```

<tr>
<td>

```js
if (isFunction(this[match])) {
  this[match](context[match]);
} else
  this.attr(match, context[match]);
}
```
From [jquery/src/core/init.js][].

<td>

```js
match
 |> context[?]
 |> isFunction(this[match])
  ? this[match](?);
  : this.attr(match, ?);
```

<tr>
<td>

```js
var result = srcFn.apply(self, args);
if (_.isObject(result)) return result;
  return self;
```
From [underscore.js][].

<td>

```js
return self
 |> srcFn.apply(?, args)
 |> _.isObject(?) ? ? : self;
```

<tr>
<td>

```js
if (obj == null) return 0;
return isArrayLike(obj)
  ? obj.length
  : _.keys(obj).length;
```
From [underscore.js][].

<td>

```js
return obj
 |> ? == null
    ? 0
    : isArrayLike(?)
    ? ?.length
    : _.keys(?).length;
```

<tr>
<td>

```js
jQuery.merge(
  this, jQuery.parseHTML(
    match[1],
    context && context.nodeType
      ? context.ownerDocument
        || context
      : document,
    true
  )
);
```
From [jquery/src/core/init.js][].

<td>

```js
context
 |> ? && ?.nodeType
  ? ?.ownerDocument || ?
  : document
 |> jQuery.parseHTML(match[1], ?, true)
 |> jQuery.merge(?);
```

<tr>
<td>

```js
// Handle $(expr, $(...))
if (!context || context.jquery)
  return (context || root).find(selector);
// Handle $(expr, context)
else
  return this.constructor(context)
    .find(selector);
```
From [jquery/src/core/init.js][].

<td>

```js
return context
 |> !? || ?.jquery
  // Handle $(expr, $(...))
  ? ? || root
  // Handle $(expr, context)
  : this.constructor(?)
 |> ?.find(selector);
```

</table>

[jquery/src/core/parseHTML.js]: https://github.com/jquery/jquery/blob/2.2-stable/src/core/parseHTML.js
[jquery/src/core/init.js]: https://github.com/jquery/jquery/blob/2.2-stable/src/core/init.js
[underscore.js]: https://underscorejs.org/docs/underscore-esm.html
[lodash.js version 4.17.20]: https://www.runpkg.com/?lodash@4.17.20/lodash.js
