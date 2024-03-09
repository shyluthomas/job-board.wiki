# We are using vitest for the unit testing
## install vitest ,react-testing-library,jsdom,jest,jest-dom
> setup the vitest.config.ts.  => root directory
`import {defineConfig} from 'vitest/config';


export default defineConfig({
    test: {
        environment: 'jsdom'
    }
})`