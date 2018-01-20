>*This guide extends [Airbnb's Style Guide](https://github.com/airbnb/javascript)*

## Table of Contents
### I. Javascript
  1. [No Semicolons](#semicolons)
  1. [Arrow Expressions](#arrow-expressions)
  1. [Unecessary Returns](#unecessary-returns)

### II. AWS Lambdas
### II. React Components

----


##  <a name="semicolons"/></a> No Semicolons
>Why? 1. Aesthetics: if you gotta type the same token at the end of each line over and over again, that kinda not dry...  2. Reduce cognitive overhead: Four out five languages I write don't allow it, discourage, or it doesn't matter.  3. Why doesn't it matter in JS ? We use tools that create use automatic semicolon inference/insertion during the transpile process.  Just know the gotchas and you'll be okay.   

  ```js
  //  😎
  const reaction = "No! That's impossible!"


  //  🤔 Warning. I have faith in you'll figure it out
  const luke = {}
  const leia = {};
  [luke, leia].forEach((jedi) => {
    jedi.father = 'vader'
  })

  (()=>console.log('yo'))();

  ```
## <a name="arrow-expressions"/></a>Arrow Expressions
> Choose arrow expressions whenever possible, for the sake of conistency Then when you need contextual  `this` you'll know why and signal to others why.  The `function` keyword will raise a warning.

```js
//  😎
const rap = () =>  totallyTubular()

//  🤔 Warning
function rap(){
  return totallyTubular()
}
```

## <a name="unecessary-returns"/></a>Unecessary Returns
> If you are adding return before an arrow, then I'm not sure if you like to write the word `return` or maybe you are going to come back one day to add more code but either way its unecessary.

```js
//  😎
const tmnt = () =>  totallyTubular()

//  😭 Error  
const tmnt = () =>  {
  return totallyTubular()
}
```
