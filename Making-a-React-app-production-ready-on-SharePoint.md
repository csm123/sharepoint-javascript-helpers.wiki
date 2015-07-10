You'll need to use the minified version of React. See the [React page on CDNJS](https://cdnjs.com/libraries/react/) and use the .min.js version in a <script> tag.

Remove the script tag for JSXTransformer.

Transform your JSX to JavaScript. You can use the JSX Service here: https://facebook.github.io/react/jsx-compiler.html

Finally, bring in cross-browser polyfills required to run React in earlier versions of IE (as low as IE 8). See [React's guidance](https://facebook.github.io/react/docs/working-with-the-browser.html).

    <script type="text/javascript" src="compat/console-polyfill.js"></script>
    <script type="text/javascript" src="compat/es5-shim.min.js"></script>
    <script type="text/javascript" src="compat/es5-sham.min.js"></script>
    <script type="text/javascript" src="compat/html5-shiv.js"></script>

**Before (example)**

    <script src="https://csm123.github.io/sharepoint-javascript-helpers/dist/sjh.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/react/0.13.3/react.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/react/0.13.3/JSXTransformer.js"></script>

    <script type="text/jsx">...</script>

**After (example)**

    <script type="text/javascript" src="compat/console-polyfill.js"></script>
    <script type="text/javascript" src="compat/es5-shim.min.js"></script>
    <script type="text/javascript" src="compat/es5-sham.min.js"></script>
    <script type="text/javascript" src="compat/html5-shiv.js"></script>

    <script src="https://csm123.github.io/sharepoint-javascript-helpers/dist/sjh.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/react/0.13.3/react.min.js"></script>

    <script type="text/javascript">...</script>
