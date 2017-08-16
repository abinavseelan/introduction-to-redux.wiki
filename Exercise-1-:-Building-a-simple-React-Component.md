To get started, clone this repository and follow the [setup guide](https://github.com/abinavseelan/introduction-to-redux#setup-guide). Once you're done with that, checkout the `exercise-1` branch.

## Problem statement

Build the logic for this simple React component that increments or decrements a count.

To do:
- Add a state variable to hold the counter's count.
- Handle the click event on the buttons.
- Write the logic for the `handleClick` function.
- Display the count inside the `<h1>` tag.

## Solution

To view the solution, checkout the `exercise-1-solution` branch. I'll walk you through the solution. 🙂 

Right. Let's get to each point in the to-do list one-by-one!

### Add a state variable to hold the counter's count

As explained in the *[A brief introduction to React](https://github.com/abinavseelan/introduction-to-redux/wiki/A-brief-introduction-to-React)*, a Component's state can only be added in the `constructor` method.

```jsx
...

    constructor (args) {
        super(args);
        // Give this component a state variable to hold the result of the operations
        this.state = {
          count: 0
        }
    
        this.handleClick = this.handleClick.bind(this);
    }

...
```

Here, we're doing two things - instantiating the state, as well as binding the `this` context for the function, so that any calls being made to the function, ie when we click on the buttons, the `this` context of the component is preserved.

### Handle the click event on the buttons

This one is fairly straightforward. React provides event handling via [Synthetic Events](https://facebook.github.io/react/docs/events.html). The event we need to handle clicks is the `onClick` event. All we need to do is add a `onClick` event to the buttons, and have them trigger the `handleClick` method

```jsx
...

  <div className={styles.ctas}>
    <button name="add" onClick={this.handleClick} className={styles['btn-add']}>Add 1</button>
    <button name="subtract" onClick={this.handleClick} className={styles['btn-subtract']}>Subtract 1</button>
  </div>

...
```


### Write the logic for the `handleClick` function

As the comments suggest, one way we can know what button has been clicked is by capturing the `name` attribute of the button element, which would be available in `event.target.name`. Then, based on the type of button that was clicked, we can update the state using the `this.setState()` method, (Since we cannot directly modify the component's state.

```jsx
...

  handleClick (event) {
    event.preventDefault();
    // event.target.name contains the type of operator
    // How about spinning up some logic to update the state based on the operator selected? =)
    // Hint: this.setState();
    const type = event.target.name;

    if (type === 'add') {
      this.setState({
        count: this.state.count + 1
      });
    }

    if (type === 'subtract') {
      this.setState({
        count: this.state.count - 1
      });
    }
  }

...
```

### Display the count inside the `<h1>` tag

We can access the state variables via `this.state`. Any time there is a change to this state, the component will re-render and the count in the `<h1>` tag will update!

```jsx
...

  <h1>{`Counter: ${this.state.count}`}</h1>

...
```

## Moving on

Now, there's a glaring problem with the above solution, especially with state and building React applications for scale. Can you guess what it is? 🙂

More on that discussed in the next section - [Why Redux?]