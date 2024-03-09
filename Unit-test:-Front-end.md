# We are using vitest for the unit testing
## install 
1. vitest ,
1. react-testing-library,
1. jsdom,jest,
1. jest-dom
> setup the vitest.config.ts.  => root directory
`import {defineConfig} from 'vitest/config';


export default defineConfig({
    test: {
        environment: 'jsdom'
    }
})`