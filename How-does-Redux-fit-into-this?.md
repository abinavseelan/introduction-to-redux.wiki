React does a lot of things right - the sandboxing of markup, styles, logic. However, having the state as an entity of the component sometimes leads to really messy problems, especially in large code bases with lots of moving parts.

Let's take an example. There are two components, Component A and Component B. They each have there own internal state. Now, how do we have these two components share their state?

![image](https://user-images.githubusercontent.com/6417910/29601241-1e3c884a-87f8-11e7-9e9a-a3cb25f979e2.png)

The pretty straightforward solution to this would be to have both their states stored in a *parent* component and nest Component A and Component B within this parent. Now, both components can fetch from the same shared data source via props sent from the parent, and can update the shared state, there by sharing their state with each other.

![image](https://user-images.githubusercontent.com/6417910/29601430-1f912d12-87f9-11e7-9cbf-9fbd5d627ff8.png)

But now, what if I want to share the state between two parent components?

React Applications tend to get out of hand very quickly because of this and this usually leads to some messy spaghetti code.

However, one thing to note here is that the more centralised the state, the more it is shareable.

And this, ladies and gentlemen, is what Redux tries to solve.