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

## need to add below dependancy for the path issue
`https://www.npmjs.com/package/vite-tsconfig-paths`

### update the vitest.config path as well

`  plugins: [react(),tsconfigPaths()],`


# Run-in unit test
## without ui
 - nom run test
## with ui
nom run test:ui