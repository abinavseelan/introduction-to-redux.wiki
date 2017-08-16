> React is taking over the world

With many companies picking up React (and it's sister libraries) for their front-end client-side layer, or looking to migrate their existing stack to React, React is pretty much everywhere right now. And for a pretty good reason too.

React, at least in my opinion, provides an opinionated approach to Abstraction and Encapsulation.

## Abstraction 

With React, everything can be broken down into _Components_. An input field can be a Component, a carousel can be a component, a list of `<li>` can be a component. Units of functionality can be abstracted away as a _Component_, and that's a powerful thing. 

For example, let's say we have two teams working to put together a web page that displays images in a carousel. One team (let's call them Team A) is working on the _Carousal Component_ while the other team (Team B) is working on the web page itself. Team B need not know the internal functioning of the Carousal Component that Team A is building. All Team B needs to know from Team A is what data they need and what data needs to be sent in to the Component. Both teams can function independently, each of their focuses neatly abstracted away from each other.

## Encapsulation

Every Component can be thought of as a sandboxed encapsulation of markup, styles, functionality and data. 

![image](https://user-images.githubusercontent.com/6417910/29353442-c2e1bcec-8287-11e7-9239-fd2d7ddd0f54.png)

Components are written in Javascript. To highlight the above, let's take the Carousel example.


### Markup

All Components return markup (it may look like html, but it is actually jsx)

```jsx
import InteractiveBtn from '...';
import Carousal from '...';

class Page extends React.Component {
    render () {
        return (
            <div>
                <InteractiveBtn type={"previous"} />
                <Carousal />
                <InteractiveBtn type={"next"} />
            </div>
        )
    }
}
```

Here, the above snippet would be what Team B (from the above example) would write. They can just `import` other components, and in the `render` method, aggregate them to generate markup.

### Styles

Styles can directly be imported into a Component as a module!

```jsx
import InteractiveBtn from '...';
import Carousal from '...';

import styles from './styles'

class Page extends React.Component {
    render () {
        return (
            <div>
                <InteractiveBtn type={"previous"} className={styles["prev-btn"]}/>
                <Carousal />
                <InteractiveBtn type={"next"} className={styles["next-btn"]}/>
            </div>
        )
    }
}
```

Here, we can import the `styles` object from `./styles` and have references to all the classnames needed for this file.

### Functionality

Since components are written in JS, we can build in the functionality we want right into the Component.


```jsx
import InteractiveBtn from '...';
import Carousal from '...';

import styles from './styles';

class Page extends React.Component {

    changeSlide(slide) {
        ...
    }

    render () {
        return (
            <div>
                <InteractiveBtn
                    type={"previous"}
                    className={styles["prev-btn"]}
                    onClick={this.changeSlide(current - 1)}
                />
    
                <Carousal />
    
                <InteractiveBtn
                    type={"next"}
                    className={styles["next-btn"]}
                    onClick={this.changeSlide(current + 1)}
                />
            </div>
        )
    }
}
```

Here, we need some functionality to switch between slides in the Carousel. We can create a click handler called `changeSlide` that is a function that changes the slide, and wire it up with the `onClick` method for `<InteractiveBtn>`. Now whenever the `<InteractiveBtn>` is clicked, the `changeSlide` function is called and the slide changes

### Data

Data, with regards to a React Component, come from two sources - an internal data source called the *state* and an external data source which is sent from a _parent_ component called *props*

Taking the example further, the carousel needs images to display. Let's add those images to the `<Page>` component's state.

```jsx
import InteractiveBtn from '...';
import Carousal from '...';
import styles from './styles';

class Page extends React.Component {
    constructor(args) {
        super(args);
        this.state = {
            images: [ ... ]
            current: 0
        }
    }

    changeSlide(slide) {
        this.setState({
            current: slide
        });
    }

    render () {
        let current = this.state.current;

        return (
            <div>
                <InteractiveBtn
                    type={"previous"}
                    className={styles["prev-btn"]}
                    onClick={this.changeSlide(current - 1)}
                />
    
                <Carousal image = { this.state.images[current] } />
    
                <InteractiveBtn
                    type={"next"}
                    className={styles["next-btn"]}
                    onClick={this.changeSlide(current + 1)}
                />
            </div>
        )
        
    }
}
```

All state is initialised inside the `constructor` method of the Component and is available throughout the Component as `this.state`. A small note here is that the state cannot be directly mutated. Any change to the state *must* happen within a `this.setState()` call, as you can see inside the `changeSlide` method. This is due to the fact that *immutability* is a big part of React. You cannot directly modify state.

Now about *props*. *Props* are data sent from the *parent* component. Sending data is similar to adding HTML attributes.

```jsx
...
<Carousal image = { this.state.images[current] } />
...
```

Here we send data regarding the image to be rendered to the `<Carousal>` component. All the data passed to the component by the *parent* is available inside the component in `this.props`. To highlight this, let me show you what the internals of `<Carousal>` would look like.


```jsx
...

class Carousal extends React.Component {
    render () {
        return (
            <div>
                <img src = { this.props.image } />
            </div>
        )
        
    }
}

export default Carousal 
```

`this.props` holds all the data passed down from the *parent*. `this.props.image` holds the image data since we passed down the data through the image variable - `<Carousal image = { ... } />`. If we had passed it down through some other variable, say `<Carousal variableHoldingImgData = { ... } />`, it would be available inside the `<Carousal>` component's props as `this.props.variableHoldingImgData`


## Moving on

Now that we have a grasp of what a React component is and it's various parts, how about we give the first exercise a try? :smile:

[Exercise 1 - Building a simple React Component](https://github.com/abinavseelan/introduction-to-redux/wiki/Exercise-1-:-Building-a-simple-React-Component)