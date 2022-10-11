Source for fun fact requires an URL to raw JSON content. This also works for local file, only if you give them with `file:///full/path/to/file.json`


Jolly only accepts JSON which contains array of strings. This is how it supposed to be like this<br>


✅ Valid
```json
[
   "Cats have little fluffy paws",
   "Jolly is the best",
   "and so on..."
]
```

❌ Invalid
```json
{
   "funfact": [
      "some unnecessary fun facts"
   ]
}
```
```json
{
  "so": {
     "many": {
        "unnecessary": {
           "things": [
             "random fun fact"
           ]
        }
     }
  }
}
```


Also you can host your own raw JSON content with GitHub Gist or any permanent content hosting services and use that in funfact source :smile: 