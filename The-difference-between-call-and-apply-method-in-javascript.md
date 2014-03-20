**基本用法：**
      
    var arr1 = [1,2,3];
    var arr2 = [4,5,6];
    Array.prototype.push.apply(arr1,arr2);
    Array.prototype.push.call(arr1,4,5,6);
    Math.max.apply({},arr2);

apply and call are the same thing except one accepts the arguments to be passed to the function in array form the other in parameter form.

---
**js中继承的一种实现方法**

    function Person(name){    
         this.name = name;    
         this.sayHello = function(){    
             alert("hello "+this.name);    
         }    
    }    
   
     function Student(name){  
         Person.call(this, name);  
     }    
   
     var s= new Student("Smith");   
     s.sayHello();