# Intro
The provided guidelines will ensure that we follow the same best practices and develop clean, consistent code.

# Creating Components
We are developing components atomically. This means that when creating a new component, consider the atoms, molecules, etc. that create the component. In using this method, we also want to make sure that our components are dynamic and can be repurposed and re-utilized in multiple ways. For example, we may have a input field for a search function and also to inputting a word to translate. Think about how we can create one component that can fit the needs of both features. Don't re-invent the wheel if the tools are already made!

We are also organizing our components in a way so we understand which ones are global and which ones are more specific to a certain feature. Global components (general input fields, buttons, labels, etc.) will go under the global folder. For other components, create a new folder with the name of that component. Make sure that you use PascalCase when naming files and folders.

# Styling Components
This project is not utilizing a CSS framework to style our components. Each component will have their respective `styles.css` file where we can edit their style. Make sure you are using colors that are already defined in `colors.css` in order to ensure readability and that our colors are consistent.