	1. Js has 8 data types 
	7 primitives(immutable = number, bigint , string , boolean , null , undefined ,symbol
	Let x=10; 
	x=20 toh yaha ek naya box bana jisme 20 hai aur uska naam x rakh diya naaki 10 ko 20 se replace kr diya
	1 non primitives (store ref) = objects like array,functions,dates,maps…
	2. Weird stuff
	Typeof(null) -> return object but actually it is not  (bug)
	[] + [] === ""
	[] + {} ->"[object object]"
	"5" + 1   // "51" sometime js automatically convert the type
	"5" - 1   // 4
	NaN === NaN   // false  
	NaN “I don’t know what this number is” so instead of failed math operation it shows this
	3. Hoisting = js move only the declaration to the top , not the value
	Function declaration → works before definition
	var → undefined
	let / const → error (TDZ)
	4. This ko directly log krenge toh window/undefined return krega
	Like 
	function Greet() { console.log(this.name) }
	Greet() //undefined => no dot 
	
	This is the object before the dot at call time
	Let user = { name: "Aman", function Greet(){ console.log(this.name) }
	User.Greet() //Aman
	
	const user = {
	  name: "Aman",
	  greet: () => {
	    console.log(this.name);
	  }
	};
	user.greet(); // undefined =>as arrow function doesn't have it's own this , it steals from surrounding here global, ignore dot
	
	const user = {
	  name: "Aman",
	  greet() {
	    const inner = () => {
	      console.log(this.name);
	    };
	    inner();
	  }
	};
	user.greet(); // "Aman" => here it stole from the outer  here this = user
	
	We use these to fix the this context
	*call → immediately execute
	 fn.call(thisValue, arg1, arg2...)
	e.g 
	function greet(x,y){
	    console.log(this.name,x,y)
	}
	let user = {name:"Aman"}
	
	greet.call(user,"delhi","south")
	
	*apply → immediately execute and same as call but here arguments are in array  fn.call(thisValue,[arg1, arg2…])
	*bind → Returns a new function with `this` permanently fixed. Which we can execute it later
	
	5. Javascript run in two phases
	1. Creation Phase (Memory Allocation)
	2. Execution Phase (Code Run)
	
	So every Execution Context goes through two phases i. creation and ii. execution 
	Whether it is Global execution context or Function execution context
	
	example
	let x=1;
	a();
	b();
	function a(){
	    let x=10;
	    console.log(x)
	}
	function b(){
	    let x=100;
	    console.log(x);
	}
	
	1. Global EC created
	x=undefined
	a=fn
	b=fn
	
	2. Run code:
	x = 1
	
	3. Call a()
	→ create a() EC
	→ push to stack
	→ run → pop
	
	4. Call b()
	→ create b() EC
	→ push → run → pop
	
	5. End
	
	GLOBAL EC        a() EC              b() EC
	-----------            ---------           ---------
	x → 1                  x → 10              x → 100
	a → fn                                    
	b → fn
	
	 CALL STACK (controls execution)
	-----------------
	|   a() EC        |  👈 running
	|--------------- |
	|   Global EC |
	-----------------
	
	Global Object: (window on browser)
	This is created by GEC
	This is container that represents global scope of environment
	var a = 10;
	console.log(window.a); // 10 ✅
	let b = 20;
	console.log(window.b); // undefined ❌
	👉 Because:
		• var → attaches to window 
		• let/const → separate (not on window)
	
	* Never assign undefined to any variable
	undefined → system given (default)
	null → developer given (intentional empty)
	
	Lexical = where code is written
	Can access variable and functions from:
	its own scope 
	its outer (parent) scope
	
	let x = 10;
	function a() {
	    console.log(x);
	}
	function b() {
	    let x = 100;
	    a();
	}
	b();
	
	// output: 10
       // here fn a is defined in global scope so it searches the value in global scope and not in fn b (where it is called)
	
	Var x=10;
	Let a=2;
	Const b=3;
	// x=undefined
	// a=uninitialized
	// b=uninitialized
	
	So let and const are hoisted but not initialized (they are in temporal dead zone)
	So tdz (time between variable is hoisted and actual declaration line)
	Basically ye var ke saath issue ki bina intialize kre agar hum use kr rhe toh koi error nhi deta ta…jo ki galat tha
	Now with let agar hum use kre bina declare/initialize kre toh error ayega aur bugs pehle hi pata chal jayega
	
	Blockscope = variables defined or accessed with the block {}
	Shadowing  = inner variable hides the outer variable
	Let a=10;
	{
	Let a=100;
	console.log(a); //100}
	Illegal shadowing = we can't do like we define let outside and var inside as it tries to redeclare the variable
	
	Closure: function + it's lexical envso whenever a function is return it's not just that function but along with lexical scope
	
	function x(){
	    let a=5;
	    function y(){
	        console.log(a);
	    }
	    a=100;
	    return y;
	}
	let z=x();
	console.log(z);
	console.log("here")
	z();
	Also function reference is stored not the value in lexical env hence 100 and not 5 (yaha baas uske lexical environment ka copy rakh dete hain)
	
	Closure = function + reference to outer scope
	BUT
	Only used variables actually stay alive ( so it keeps that var only if it has been used by inner function)
	
	Question on closures
	function counter() {
	    let count = 0;
	    return function () {
	        count++;
	        console.log(count);
	    };
	}
	const c1 = counter();
	const c2 = counter();
	c1();
	c1();
	c2();
	c1();
	c2();
	
	Output: 1 2 1 3 2
	
	Each function call creates new execution context which creates new lexical environment here c1 and c2 both have different copy of lexical environment so updating value in one won't effect other
	
	for (var i = 1; i <= 3; i++) {
	    setTimeout(function () {
	        console.log(i);
	    }, 0);
	}
	Here we are not calling the function so same I will be used by all the function //output: 444
	But *** if we use let instead of var then each function will have different lexical environment //output: 123
	
	IIFE (Immediately Invoked Function Expression)
	const counter = (function () { ... })();
	Gets called immediately
	
	* IIFE: Used to create a temporary private scope and avoid polluting the global namespace (mainly before ES6 modules). 
	* Closure: Used to preserve state (private data) between function calls, such as counters, caching, event handlers, and function factories. As data is private in lexical env no one can alter that private data
	
	Function are first class citizens means they are be treated like variable
	Callback function are the function passed as the argument to another functionHigher order function are the function which takes another function as argument or return a function
	
	Javascript 
	-single threaded
	-synchronous
	
	Js doesn't know how to run code asynchronously so it takes help of runtime environment i.e. browser 
	browser provides web APIs like
		• setTimeout 
		• fetch 
		• DOM 
		• addEventListener 
		• localStorage
	These can be accessed using window object

	console.log("A");
	setTimeout(() => {
	    console.log("B");
	}, 2000);
	console.log("C");
	
	Call stack is place where all the js code gets executed
	Js clogs A 
	Then js asks browser to make him remember to execute it after 2000ms 
	Settimeout registers the callbacks with web API 
	Js clogs C
	Now timer will be running off the main thread and once it timer expires , it is moved to Task Queue (callback queue)
	We have Event loop running in js which checks if call stack is empty it pushes task from queue to call stack where it gets executed
	And logs B
	
	In case of fetch, once we get the data from the server then callback is send to Micro Task Queue
	
	So we have two queues
	Micro Task Queue (higher priority)
	What goes in 
	* Promise .then() 
	* .catch() 
	* .finally() 
	* queueMicrotask() 
	* MutationObserver
	
	Task Queue 
	What goes in 
	* setTimeout 
	* setInterval 
	* DOM Events 
	* Message events 
	* etc. 

Event loop first empties the micro task queue then only checks the task queue
So in cases where one promise resolves create another promise which gets pushed to micro task queue, lead to starvation in task queue as it never be executed

JS Runtime Environment
The environment where JavaScript runs.
Contains:
	• JavaScript Engine 
	• Memory (Stack + Heap) 
	• Call Stack 
	• Event Loop 
	• Browser/Node APIs (setTimeout, fetch, DOM, etc.)

JS engine is used to convert high level code to low level code examples are V8 , spidermonkey , chakra …

Source code is parsed (checked for syntax and converted to AST (abstract syntax tree))
Interpreter converts AST into machine instructions (bytecode) and executes them immediately without spending much time optimizing
Compiler compiles and produce optimized machine code which later cpu executes it
So in JIT compilation (just in time)
Interpreter executes line by line BUT
If the code becomes hot (runs many times):
Compiler is called which optimizes the hot code into machine code

Interpreter
	• Converts AST to bytecode 
	• Executes immediately 
	• Fast startup 
	• Less optimized 
Compiler
	• Converts frequently executed bytecode into optimized machine code 
	• Slower initially 
	• Much faster execution

Memory
	1. Stack contains
	• Execution Contexts 
	• Local primitive variables 
	• References to heap objects 
	- Small
	- Very fast
	
	2. Heap contains
	• Objects 
	• Arrays 
	• Functions
	- Large
	- Slower

Garbage Collector
Automatically frees memory that is no longer reachable.
No manual memory management required.

Mark and Sweep Algorithm
	1. Start from GC Roots (e.g., window in browsers, global roots in Node). 
	2. Mark every reachable object. 
	3. Sweep (delete) all unmarked objects. 
Only unreachable objects are removed.

Closure works fine because garbage is not collected because the returned function still references its lexical environment (still reachable)

Compiler Optimization
Inlining : replaces a simple function call with its body 
Inline caching: Optimizes repeated property access.
The engine remembers how to access name efficiently for objects with the same shape, avoiding repeated lookup work.

CallBackHell (pyramid of doom)
Scenario where multiple dependent asynchronous code gets nested causing the code to grow horizontally rather than vertically
Issues: readability , Maintainibility and most imp. Inversion of control (where we lost the control of the callback function whether It will be called twice , with correct params or not , error …so on)

Promise
An object representing the eventual completion(or failure) of an asynchronous operation.
• Pending — initial state, neither fulfilled nor rejected
• Fulfilled — operation succeeded, has a resulting value
• Rejected — operation failed, has a reason/error

Promise cannot be changed once it became fulfilled or rejected

Producer is who return the promise and consumer is who use .then and use the returned promise

function divide(a,b){
    return new Promise((resolve,reject)=>{
        if(b===0){
            reject("Cannot divide");
        }else{
            resolve(a/b);
        }
    });
}

divide(10,2)
.then(result=>{
    console.log(result);
})
.catch(err=>{
    console.log(err);
});

So now callbackhell will be converted to promise chaining (where we got the control to execute our callback fn)

loginUser(id, function(user){
    getOrders(user.id, function(orders){
        getPayment(orders.id, function(payment){
            sendMail(payment, function(){
                console.log("Done");
            });
        });
    });
});

loginUser(id)
  .then(user => getOrders(user.id))
  .then(orders => getPayment(orders.id))
  .then(payment => sendMail(payment))
  .then(() => console.log("Done"))
  .catch(err => console.error("Something failed:", err));

Each .then() creates a new promise which can be again consumed using .then()

Every Async function returns a promise
- Return promise
- Return some value then that value will be wrapped under promise object

try{
    const response = await fetch(url);
    const data = await response.json();
}catch(err){
    console.log(err);
}


Promise vs Async/await
Both are exactly the same , async await is just syntactic sugar
Under the hood it still uses the same promises

Some examples

async function getData() {
    console.log("1");
    const res = await fetch("/user");
    console.log("2");
}
console.log("A");
getData();
console.log("B");
Output: A1B2

Behind the scenes
GEC created logs A getData EC created logs 1 ask browser to make network call sees await / promise.then() so pause this function execution and pop out the getData EC from stack put promise.then() or getData.resume() to microtask queue GEC runs logs B GEC ends call stack empty event loops pushes getData.resume()  logs 2

await value => treated as Promise.resolve(value) so basically if we call non-promise thing with await it will automatically bind it up in promise object
await 123 === await Promise.resolve(123) here it is already resolved

Even though the promise is resolved , the async function still pauses briefly and resumes in the next microtask

async function run(){
    console.log("Ain")
    let p1 = await setTimeout(()=>{
        console.log("p1 executed")
    },10000)
    console.log("Bin")
    let p2 = await setTimeout(()=>{
        console.log("p2 executed")
    },5000)
}
console.log("pre-run")
run()
console.log("post-run")

Output: pre-run Ain post-run Bin p1_executed p2_executed

Behind the scenes
GEC created, logs pre-run, run EC created, logs Ain , timer(10s) register on browser , settimeout return some timerid say 12 , so it becomes await 12 , js pause the run execution , pops out of stack, pushes run.resume() to microtask queue, GEC runs , logs post-run, GEC ends call stack empty, event loop pushes run.resume() , logs Bin , pauses and pops run , pushes run.resume() to microtask , call stack empty , even loop executes run, after that timer expires n logs p1 and p2


Prototype in javascript

Before ES6 we didn't have classes
so we use to have constructor function like

function Person(name, age) {
    this.name = name;
    this.age = age;
}
const p1 = new Person("John", 25);

It creates: p1 = { name: "John" , age:25 }

now lets say we have to include some greeting function

function Person(name, age) {
    this.name = name;
    this.age = age;
    
    this.greet = function(){console.log("Hello")}
}

now 
const p1 = new Person("John", 25);
const p2 = new Person("Mike", 30);
it will create two copies of same function greet which is waste of memory

prototype is simple shared storage

Person.prototype.greet = function () {
    console.log("Hello");
};

// this means store this greet function inside the prototype and not every object

p1.sayHi();
Now first js searches inside p1 if not found then searches in prototype
This searching process is called the Prototype Chain

here, js secretly creates __proto__ which points to Person.prototype
each object has it which points to prototype i.e. next place to look for

function Person(){} automatically create person fn and prototype (initially it contains constructor)

const p1 = new Person("John",25);
working: 
creates empty object {} and links it to Person.prototype
& then calls Person(p1,"John",25)

Classes in JS
class Car {
  constructor(name, year) {
    this.name = name;
    this.year = year;
  }
  display(){
	console.log(name,year);
  }
}
const myCar1 = new Car("Ford", 2014);


constructor get executed automatically when new object is created
by default , empty constructor is created

class Car {
  constructor(brand) {
    this.carname = brand;
  }
  present() {
    return 'I have a ' + this.carname;
  }
}

class Model extends Car {
  constructor(brand, mod) {
    super(brand);
    this.model = mod;
  }
  show() {
    return this.present() + ', it is a ' + this.model;
  }
}

let myCar = new Model("Ford", "Mustang");

extends keyword helps to inherit all the parent properties and methods
super helps to call the parent class constructor

class Car {
  constructor(brand) {
    this.carname = brand;
  }
  get cnam() {
    return this.carname;
  }
  set cnam(x) {
    this.carname = x;
  }
}

let myCar = New Car("Ford")
myCar.cnam="Maruti"
console.log(myCar.cnam)

class declarations are not hoisted.
Like others static methods belong to class and not the objects



<img width="1286" height="13440" alt="image" src="https://github.com/user-attachments/assets/9423fb7a-1f08-4289-a348-52d63eecf65e" />
