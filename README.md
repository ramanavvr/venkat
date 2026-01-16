//data type declaration


    let aa="firstName" 
    let b='companyName' 
    let c=848596040
    let d='isAutomation' 
    let e='hasPlaywright'

    console.log(typeof(aa));
    console.log(typeof(b));   
    console.log(typeof(c));
    console.log(typeof(d));              
    console.log(typeof(e)); 


     //idd or even number

    function IsOddorEven(num){
        if(num%2==0)
{    console.log("The number is Even");}
        else{
            console.log("The number is Odd");           
  }}

  //+ve or -ve number

 function NUmberPosOrNeg(num){
    if(num>0){
        return result="Positive "
    } if(num<0){
        return result="Negative"
    }else{
        return result="Zero"
    }}
   
    console.log(NUmberPosOrNeg(0));
    console.log(NUmberPosOrNeg(-20));
    console.log(NUmberPosOrNeg(9494));

//if else condation

function browser(browsername){
    if(browsername==="chrome"){
        console.log("this is chrome browser");
    }else 
    if(browsername==="firefox"){
            console.log("this is firefox browser"); 
        }else
        if(browsername==="safari"){
                console.log("this is safari browser");
            } else 
            if(browsername==="IE"){
                    console.log("this is IE browser");
                }
    }
    browser("chrome");

    console.log(a);

//scope verification 

let a=10
let name="ramana"
function Student(){
    let age=20
    let Sname="ramana";
      if(age==20){
        console.log('the student name and age is :'  +Sname,+age)
    }else
    {
        console.log("No student found clasee")
    }
}
    Student()

   console.log(age);
   console.log(Sname);
   console.log(age);
   console.log(Sname);
