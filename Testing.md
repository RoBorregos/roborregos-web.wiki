## UI/UX Testing [WIP]

### Responsivity
Developers can use the inspector to view their design in different screen sizes (phone and ipad).
For monitor sizes we can recommend:
* 3840x2160
* 2560x1600
* 1920x1080
* 1617x789
* 1600x900
* 1536x864
* 1440x900
* 1366x768
* 1280x720
* your own screen size

## Unit Testing of components
We make use of [Jest](https://jestjs.io/docs/en/getting-started.html), the [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) and [Enzyme](https://enzymejs.github.io/enzyme/) to test component functionality and simulate runtime events.

Just `npm install` to install all test dependencies and run:
`npm test` to run all tests.

### Default tests
All components must validate at least:
* Renderization of (main) structural components
* Correct order of elements with a Snapshot match testing

### Functional tests
Tests must be done to validate the functionality of the following:
* Button clicks
* Scrolls
* Keypress
* Dynamic components
* Responsivity
* Events that create any state changes in a component
* Timing a dynamic component
* Structure of the component in the DOM 
* Image requires (when sourcing it to img components)

There are many examples of how all these tests can be implemented in the Members, About, and Projects modules.

**Using Enzyme is recommended to test event management.**

## Useful Links
- [Element existance](https://timonweb.com/javascript/how-to-test-if-element-existsdoesnt-exist-with-jest-and-react-testing-library/)
- [Resizing](https://stackoverflow.com/questions/45868042/figuring-out-how-to-mock-the-window-size-changing-for-a-react-component-test)
- [Button callback by click using enzyme](https://stackoverflow.com/questions/43747397/simulate-a-button-click-in-jest)
- [Expect docs](https://jestjs.io/docs/en/expect)
- [Enzyme adapter](https://stackoverflow.com/questions/50222545/enzyme-expects-an-adapter-to-be-configured)
- [Enzyme testing](https://www.reactnative.guide/7-testing/7.3-enzyme-testing.html)
- [Keydown Simulation](https://stackoverflow.com/questions/33638385/simulate-keydown-on-document-for-jest-unit-testing)
- [Jest Timers Use](https://jestjs.io/docs/en/timer-mocks)