# `assign`
This function will assign the translation in any languages to a model. Here is an example:

```js
glot.assign("Hello", {
   en: "Hello",  // you'll need to add the default language, even if it's in the model name
   fr: "Bonjour"
   ...
})
```

## Models
You'll be able to add models with `${}`. The object that will have all the data in the `data` object.

```js
glot.assign("Hello ...", {
   en: "Hello ${data.name}",
   fr: "Bonjour ${data.name}",
   ...
})

glot.get("Hello ...", { name: "Arthur" }, "en") // we'l come back to this function later
=> "Hello Arthur"
```

# `get()`
As you may think 🤔, this function will get the value from the assigned one.

```js
glot.get("Hello")
=> "Hello"
```

## Custom lang
By default, Glottologist will always take the browser lang. If it's not supported, it will choose english. But, if you add the 2 letters lang code at the end of the `get` function, it will force Glottologist to choose this one.

```js
glot.get("Hello", "fr")
=> "Bonjour"
```
## Data
Data will be your second option in the get function. If you want to choose a custom lang, it will be the third option.

```js
glot.get("Hello ...", { name: "Arthur" })
=> "Hello Arthur"
glot.get("Hello ...", { name: "Arthur" }, "fr")
=> "Bonjour Arthur"
```


### More functions will be added to the docs soon...