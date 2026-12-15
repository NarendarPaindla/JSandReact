```js
function hello(){
    var a=10;
    console.log("inside function",a);
}

var a=20;
hello();
console.log("outside ",a);
```


```js
if(true){
    var a=10;
    let b=20;
    const c=30;
}
console.log(a);
console.log(b);
console.log(c);
```

# DataTypes

```js
let name="Rahul";
let age=22;

console.log(`My name is ${name} and i am ${age} years old.`);
console.log("My name is",name,"and i am",age, "years old.",);

let isLoggedIn=true;

const studentName;
console.log(studentName);

const selectProduct=null;
console.log(selectProduct);

let id1="na";
let id2="na";
console.log(id1===id2)
```
