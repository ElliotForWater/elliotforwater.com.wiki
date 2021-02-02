## Technologies used in this project
- [Nextjs](nextjs.org/) (based on [Reactjs](https://reactjs.org/)`)
- [Typescript](https://www.typescriptlang.org/)
- [Storybook](https://storybook.js.org/) - Develop UI components
- [Jest](https://jestjs.io/) + [Enzyme](https://enzymejs.github.io/enzyme/) + [react testing Library](https://testing-library.com/docs/react-testing-library/intro/) - for unit tests (and tests in general)

## Requirement to run the project locally:
To run the project you need to have install on your machine:
- `Nodejs > 8`
- `npm`

## Set up:
1_ on your local you can clone this repo: `git clone https://github.com/ElliotForWater/efw-webapp.git`

2_ go in the just cloned repo and install packages: `cd efw-webapp/ && npm install`

### for development purpose:
3_ in the same directory run: `npm run dev`

3.A_ `go to localhost:3000`

### to build the project:
Before pushing your code and open a PR, please build the project and verify that no errors occurs.
4_ `npm run build`
5_ `npm run test`

### UI components overview:
If you would like to have an overview of ElliotForWater available UI Components, you can run storybook:
`npm run storybook`


## Troubleshoot:
### Search page doesn't work:
If you try to search and you keep seeing 500 error and in the web console you find `Error while fetching Search API:` it might be that you don't have the right API URL set up.
Please go to `/.env.development` and read the comment and enable the line which contains `https://apistaging.elliotforwater.com`

If you have that line enable, might also be that API are down, please wait a little bit and if you have this problem again, open an issue, we will support you as much as we can.



