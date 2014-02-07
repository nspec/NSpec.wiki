NSpec's Execution Order Demonstration. Visit http://nspec.org for full docs about NSpec (this wiki entry was created to help visualize the execution order of inherited and abstract classes)

<pre>
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using NSpec;
using NSpecBug;

namespace NSpecBugTests
{
    abstract class common : nspec //this line can be either abstract class, or just class
    {
        public static string order = "\n\n";

        void Print(string s)
        {
            Console.WriteLine(s);
        }

        void before_all()
        {
            order += "common: before all\n";
        }

        void before_each()
        {
            order += "common: before each\n";
        }

        void after_each() 
        {
            order += "common: after each\n";
        }

        void after_all() 
        {
            order += "common: after all\n";
            Print(order);
        }
    }

    class describe_Bug : common
    {
        void before_all() 
        {
            order += "child: before all\n";
        }

        void before_each()
        {
            order += "child: before each\n";
        }

        void it_works_1()
        {
            order += "it works 1\n";
        }

        void it_works_2()
        {
            order += "it works 2\n";
        }

        void describe_nesting()
        {
            beforeAll = () => order += "nested: before all\n";

            before = () => order += "nested: before each\n";

            it["it works here 3"] = () => order += "it works 3\n";

            it["it works here 4"] = () => order += "it works 4\n";

            after = () => order += "nested: after each\n";

            afterAll = () => order += "nested: after all\n";
        }

        void after_each()
        {
            order += "child: after each\n";
        }

        void after_all()
        {
            order += "child: after all\n";
        }
    }
}
</pre>

And the output for the spec above:

<pre>
//output for class      output for abstract class
//common: before all    common: before all 
//child: before all     child: before all  
//common: before each   common: before each 
//child: before each    child: before each 
//it works 1            it works 1    
//child: after each     child: after each  
//common: after each    common: after each 
//common: before each   common: before each 
//child: before each    child: before each 
//it works 2            it works 2    
//child: after each     child: after each  
//common: after each    common: after each 
//nested: before all    nested: before all 
//common: before each   common: before each 
//child: before each    child: before each 
//nested: before each   nested: before each 
//it works 3            it works 3    
//nested: after each    nested: after each 
//child: after each     child: after each  
//common: after each    common: after each 
//common: before each   common: before each 
//child: before each    child: before each 
//nested: before each   nested: before each 
//it works 4            it works 4    
//nested: after each    nested: after each 
//child: after each     child: after each  
//common: after each    common: after each 
//nested: after all     nested: after all  
//child: after all      child: after all   
//common: after all     common: after all  
</pre>