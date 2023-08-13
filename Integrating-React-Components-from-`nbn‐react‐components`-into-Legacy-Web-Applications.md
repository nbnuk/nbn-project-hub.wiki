
This guide helps you integrate a React component from the `nbn-react-components` library into a legacy web application, such as PHP, Java, Python, or any other server-side rendering mechanism.


### Steps

1. **Acquire the UMD Build File**:
   
    - **If you've just developed a new component or made changes**:
        - Navigate to the `nbn-react-components` directory.
        - Run the build command:
        ```bash
        yarn build
        ```
        - Once the build is complete, locate the UMD build file at `dist/nbnReactComponents.umd.js`.
        - Manually copy this file to a suitable location in your legacy project, say `assets/js/`.
    
    - **If you're using the published package from npm**:
        - Install the `@nbnuk/nbn-react-components` package from npm.
        ```bash
        npm install @nbnuk/nbn-react-components
        ```
        - After installation, locate the UMD build file inside your `node_modules/@nbnuk/nbn-react-components/dist/nbnReactComponents.umd.js`.
        - Manually copy this file to a suitable location in your legacy project, like `assets/js/`.

Choose the appropriate sub-step based on your situation.


2. **Copy the UMD File to Your Legacy Project**:
    - Manually copy the file `dist/nbnReactComponents.umd.js` from the `nbn-react-components` directory to a suitable location in your legacy project, say `assets/js/`.

3. **Include React and ReactDOM:**
   - Before including your component, ensure you've loaded React and ReactDOM as they are peer dependencies.
```
<script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
```

4. **Include the UMD Build of the NBN React Components:**
   
```
<script src="assets/js/nbnReactComponents.umd.js"></script>
```

5. **Render the React Component:**
    - In your HTML, create a placeholder element where the React component will be mounted.
```
<div id="button-container"></div>
```
 - Use a script to render the React component inside the placeholder.   

```
<script>
    const Button = window.nbnReactComponents.Button;
    ReactDOM.render(
      React.createElement(Button, { label: 'Click Me' }),
      document.getElementById('button-container')
    );
</script>
```

### Example Final HTML

Here's a complete example of how your HTML might look when integrating the React component:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Load React and ReactDOM from CDN -->
    <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>

    <!-- Load the UMD build of your React component library -->
    <script src="assets/js/nbnReactComponents.umd.js"></script>
 
    <title>Legacy Web Page with React Component</title>
</head>
<body>
    <!-- Placeholder for React component -->
    <div id="button-container"></div>


    <!-- Render the React component -->
    <script>
        const Button = window.nbnReactComponents.Button;
        ReactDOM.render(
         React.createElement(Button, { label: 'Click Me' }),
         document.getElementById('button-container')
       );
    </script>
</body>
</html>
