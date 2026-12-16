```js

let products = ["laptop","mobile","tablet","tv"]

console.log(products);
console.log(products[2])

products.push("Keyboard")
console.log(products);
products.pop()
console.log(products);
products.pop()
console.log(products);

let employee={
    id:101,
    name:"Rahul",
    department:"IT",
    salary:45000,
    isActive:true
}
console.log(employee)
console.log(employee["name"])
console.log(employee.name)
employee.name="Rakesh";
console.log(employee)
console.log(employee["name"])
console.log(employee.name)
delete employee.isActive;
console.log(employee)
let employee=[{
    id:101,
    name:"Rahul",
    department:"IT",
    salary:45000,
    isActive:true
},
              {
    id:102,
    name:"priya",
    department:"Tester",
    salary:35000,
    isActive:true
},
                   {
    id:103,
    name:"Ravindra",
    department:"Operation",
    salary:25000,
    isActive:false
},]
console.log(employee[2].name)

```















