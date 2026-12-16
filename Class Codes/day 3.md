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

```js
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
delete employee[0].isActive
console.log(employee)

// primitive copying 
let a=10;
let b=a;

b=20;

console.log(a)
console.log(b)

// primitive copying 
let a=10;
let b=a;

b=20;

console.log(a)
console.log(b)

//object copying

let employee1={
    salary:30000,
};
let employee2=employee1;
employee2.salary=50000;
console.log(employee1.salary);
console.log(employee2.salary);

let  arr1=[1,2,3,4,5]
let arr2=arr1;
arr2[0]=10;
console.log(arr1)

const student={
    name:"Rahul",
    marks:80
}
student.marks=95;
console.log(student.marks)

```








