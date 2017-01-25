Strings at a lower level of abstraction is an array of Characters. String and Array questions share similar approaches.

**Strings are immutable**. Often we use a string variable to store something and then change its value. Because of immutability the **variable is actually destroyed and re-created every time its value is changed.** Each time a new String is created, a new array of originalArraySize + 1 is created.

One solution is to use StringBuffer (Java) or StringBuilder(C#). This is an array with spare memory and only when all string manipulation operations is complete, we can get back the String.