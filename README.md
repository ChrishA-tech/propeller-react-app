# propeller-react-app

A minimal Create React App starter page: the React logo, an edit-and-reload prompt, and one external link. There is no routing, state, form, or data fetching in `src/App.js`; the only customisation from the stock template is that the link points to `https://www.propelleraero.com/dirtmate/` while its label still reads "Learn React", which is a known mismatch to fix before presenting this as a finished page.

## Data source and retrieval

- No live or external data is fetched at run time. The page renders static content bundled at build time (`src/logo.svg`, `src/App.css`), and the single outbound link is followed only if a visitor clicks it. Nothing is retrieved, so there is no retrieval date to record.

## Error handling

- There is no error boundary, loading state or fetch failure path, because the app makes no requests. The only fallback is the `<noscript>` message in `public/index.html` for browsers with JavaScript disabled. A broken external link or a failed asset load would not be detected by the app itself.
- Build and test failures are the practical guardrails: CI runs `npm ci`, the Jest test suite and `npm run build` on every push to `master`.

## Error analysis and limitations

- The single test in `src/App.test.js` checks that the "learn react" link renders. It does not check the link destination, accessibility beyond the logo alt text, or layout at any viewport size, so a wrong URL or a broken layout would still pass.
- Page title, meta description and web app manifest still carry Create React App defaults ("React App", "Web site created using create-react-app"). Coverage is not measured.
- This is a starter scaffold, not a product. Treat it as a clean base for building a real page rather than as a finished site.

## Run

```bash
npm ci
npm start                              # development server on http://localhost:3000
npm test -- --watchAll=false           # run the Jest suite once
npm run build                          # production bundle in build/
```

---

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
