# its an cheat sheet
## basic structures
### Variable Delcaration
example:<br>
    let i = 0; <br>
//its unumutable tho<br>
//soo lets make it mutable<br>
    let mut i = 0;<br>
but what does it mean?<br>
without the "mut" keyword the variable can't be changed.<br>


nice loop:<br>
    loop{<br>
        //break;<br>
        //continue;<br>
    }

works also with while and for
for loop structure example:

    for i in 1..44 {

        println!("number: {}", i);
    }

1..44 makes an range from 1 to 43
you can also declare it before the loop in an variable:<br>
    let examplerange = 1..44; <br>
really simple!<br>

iterate trough an vec example:
  let plushies = vec!["filu", "kittykat", "lovely cat", "nyancat"];
    //with .iter() you can use vectores as interators for for loops

    //without .iter() it will move the ovner ship to the for loop, what isnt the goal here

    for p in plushies.iter(){

        println!("plushies in collection: {}", p)

        //p has always the last value inside it.



    }

    //.enumerate gives the index number to index

    for (index,p) in plushies.iter().enumerate(){

        println!("plushies in collection: {}, it is at the position: {}", p, index)

        //p has always the last value inside it.



    }

### how to make constants (variables that are in global scope and unchangable)
syntax: <br>
const: MAXIMUM_NUMBER: u8 = 20; <br>
(: u8 declares the data type) <br>

good usecase for it: <br>

    fn main() {
        for n in 1..MAXIMUM_NUMBER{
            println!("{}, n)
            }
    }

## important key princibles
comming soon