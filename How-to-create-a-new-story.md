# Contents
* [Component setup](#component-setup)

    * [Create new story](#create-new-story)

    * [Add stories file](#add-stories-file)

    * [Setup stories file](#setup-stories-file)

    * [Add arguments](#add-arguments)

* [View Storybook](#view-storybook)

# Component setup

## Import React

Make sure that your component inside the `client/components/` folder has React imported.

If not, add this line to the top of the file:

```jsx
import React from "react";
```

# Create new story

## Add stories file

Inside `client/stories`, add a new file named `YourComponent.stories.js`. Change `YourComponent` to the name of your component.

## Setup stories file

Inside your new `.stories.js` file, add the following code:

```js
import React from "react";
import YourComponent from "../components/yourcomponent.jsx";

export default {
  title: "Components/YourComponent",
  component: YourComponent,
};

const Template = (args) => <YourComponent {...args} />;

export const Primary = Template.bind({});
```

Replace all the parts labeled `YourComponent` with the name of your component as named in your `yourcomponent.jsx` file. For example, if your component file has:
```jsx
export default function SectionButton()
```
Then, replace `YourComponent` with `SectionButton`.

Make sure to also change the path to your component from `"../components/yourcomponent.jsx"`. For example, if you were working on the story for the nav component, you would change the path to `"../components/nav.jsx"`.

## Add arguments

If you component has no arguments (values passed to the function in your `.jsx` file), skip this step. Otherwise, add arguments to your story.

For example, the `BoardCard` component has 8 arguments. This is the `.jsx` file:
```jsx
export default function BoardCard({
  name,
  role,
  major,
  year,
  spiritAnimal,
  hobbies,
  quote,
  img,
})
```

In your `.stories.js` file, you need to add arguments to your Primary story. To do so, you pass the arguments to `Primary.args`. For example, the BoardCard Primary story looks like this:

```js
export const Primary = Template.bind({});
Primary.args = {
  name: "Eugenia Chen",
  role: "Infrastructure Director",
  major: "Computer Science",
  year: "senior",
  spiritAnimal: "totoro",
  hobbies: "jamming out with friends, graphic design, and baking",
  quote:
    '"You are braver than you believe, stronger than you seem, and smarter than you think." - Winnie the Pooh',
  img: "../public/imgs/board/eugenia.jpg",
};
```

If you want to create multiple stories with different arguments, you can create a new `const`. For example, another BoardCard story named Secondary could look like this:

```js
export const Secondary = Template.bind({});
Secondary.args = {
  name: "Rutu Brahmbhatt",
  role: "Marketing Director",
  major: "Electrical Engineering",
  year: "Senior",
  spiritAnimal: "turtle",
  hobbies: "dancing, painting, watching Brooklyn Nine-Nine",
  quote:
    '"Winners are not those who never fail, but those who never quit." - Edwin Louis Cole',
  img: "../public/imgs/board/rutu.JPG",
};
```

# View Storybook

In your terminal / command line, make sure you are in the `client` folder.

Then run: 
```bash
npm run storybook
```

This should take around 30 seconds to run. It will then open up `http://localhost:6006/`. Here, you should be able to see your story on the left sidebar.