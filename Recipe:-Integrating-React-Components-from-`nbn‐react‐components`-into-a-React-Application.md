
This guide illustrates how to integrate a React component from the `nbn-react-components` library into another React application.

### Prerequisites

- A React application setup.
- [Yalc](https://github.com/whitecolor/yalc) installed globally. If you haven't installed it, you can do so with `npm install -g yalc`.

### Steps

1. **Acquire the `nbn-react-components` Package**:

    - **If you've just developed a new component or made changes**:

        a. Navigate to the `nbn-react-components` directory.
        
        b. Build the package:
        ```bash
        yarn build
        ```

        c. Publish the package locally using Yalc:
        ```bash
        yalc publish
        ```

        d. Now, navigate to your React application directory.
        
        e. Add the locally published package to your project using Yalc:
        ```bash
        yalc add @nbnuk/nbn-react-components
        ```

        f. Install any additional peer dependencies that might be required for `nbn-react-components` (see Note on Peer Dependencies)

    - **If you're using the published package from npm**:

        a. Navigate to your React application directory.
        
        b. Install the `@nbnuk/nbn-react-components` package:
        ```bash
        npm install @nbnuk/nbn-react-components
        ```

2. **Use the React Component**:
   
    Now, in your React application's code:

    ```javascript
    import { MyComponent } from '@nbnuk/nbn-react-components';

    function App() {
        return (
            <div>
                <MyComponent />
            </div>
        );
    }

    export default App;
    ```

    Replace `MyComponent` with the actual name of the component you want to use.

3. **Run Your React Application**:

    Use your regular React application start script, commonly:
    ```bash
    npm start
    ```

    You should see your integrated component from `nbn-react-components` rendered within your React application.

**Note:** Adjust paths and command specifics based on your application's setup and the actual component names from `nbn-react-components`.

---

**Note on Peer Dependencies:**  
When you install a package, it might have "peer dependencies." These are dependencies that the library expects the host project (in this case, your project) to provide. They aren't installed automatically.

To check for any peer dependencies of `nbn-react-components`, you can inspect its `package.json` under the `peerDependencies` section. If you see any libraries listed there that aren't already in your project, you'll need to install them manually.

For instance, if `react` and `react-dom` are listed as peer dependencies and you haven't installed them yet, you can add them to your project with:

```bash
npm install react react-dom

