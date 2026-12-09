# Access Modifier:
it is a keyword that determine from where a property or method  can be accesssed


There are 4 types access modifier in typescript

1.public

2.private

3.protected

4.readonly



**Public access modifier**


defination:property or method can be accessed from anywhere.so it can be changed or modify from outside class


example:
```
class Student {
    public name: string;

    constructor(name: string) {
        this.name = name;
    }

    public showName(): void {
        console.log(this.name);
    }
}

const student = new Student("Shahriar");

console.log(student.name); // Shahriar
student.showName();        // Shahriar


student.name="al-shahriar"
console.log(student.name)
//al-shahriar

```

**private access modifier**
defination:it does not to access from outside the class 
and also i can to access from chile class

```
class BankAccount {
    private balance: number;

    constructor(balance: number) {
        this.balance = balance;
    }

    public showBalance(): void {
        console.log(this.balance);
    }
}

const account = new BankAccount(5000);

account.showBalance(); // 5000

// console.log(account.balance); // Error

```
in here balance is private 


**Procted access modifier**

def:it is the middle of private and public

it allow to access from child class but not allow form another class

```
class Person {
    protected name: string;

    constructor(name: string) {
        this.name = name;
    }
}

class Employee extends Person {

    showName(): void {
        console.log(this.name);
    }
}

const employee = new Employee("Shahriar");

employee.showName(); // Shahriar

// console.log(employee.name); // Error
```


**Readonly access modifier**


defination:it allow to read only,never to change after initialization


```
class User {
    readonly id: number;
    name: string;

    constructor(id: number, name: string) {
        this.id = id;
        this.name = name;
    }
}

const user = new User(22022, "Shahriar");

console.log(user.id); // 22022

user.name = "Rakib";  // Valid

// user.id = 22050;     // Error

```
