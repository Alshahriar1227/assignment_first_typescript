# why these are used?


# Ans:type and interface are both used for define type in structure way

# 1.type

def:using type keywor to create my own type is called type alias

example:
```
type Student = {
    name: string;
    age: number;
    department: string;
};

const student: Student = {
    name: "Shahriar",
    age: 24,
    department: "CSE"
};


```
in here,using type keyword ,i can make Student type data

# interface:
def:it is a one kind keyword to make my own data type 

example:
```
interface Student {
    name: string;
    age: number;
    department: string;
}

const student: Student = {
    name: "Shahriar",
    age: 24,
    department: "CSE"
};
```


# Main Differnce

**case 1.declaration**

type:using type keyword  and using equall sign(=)

interface:using interface keyword and not using equal sing(=)

**case 2:union**

type:posible to create union

example:


`type Role="admin"|"member"`


interface:not possible to direct create union

example:

`!type Role "admin"|"member"`

it shows error

**case 3:inherite**

type: using & keyword 

```
type Animal={
    species:string
}
type Cat=Animal&{
    breed:string
}

const cat:Cat={
    species:"Felix catus",
    breed:"persian"
}
```

interface: using extends 

```
interface Animal{
    species:string
}
interface Cat extends Animal{
    breed:string
}

const cat:Cat={
    species:"Felix catus",
    breed:"persian"
}

```

**case 4:duplicate**

type:not possible same name type

```
type User = {
    name: string;
};



type User = {
    age: number;
};
```
it shows error because Two User are decleared


interface:

```

type User = {
    name: string;
};



type User = {
    age: number;
};

```
no error shows

