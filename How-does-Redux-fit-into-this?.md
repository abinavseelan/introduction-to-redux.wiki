React does a lot of things right - the sandboxing of markup, styles, logic. However, having the state as an entity of the component sometimes leads to really messy problems, especially in large code bases with lots of moving parts.

Let's take an example. There are two components, Component A and Component B. They each have there own internal state. Now, how do we have these two components share their state?
![image](https://user-images.githubusercontent.com/6417910/29601241-1e3c884a-87f8-11e7-9e9a-a3cb25f979e2.png)