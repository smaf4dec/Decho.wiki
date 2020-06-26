## Running the App: NODE_PATH=src Issue
### Problem
After initially cloning the repo and then running 'yarn' followed by 'yarn start,' I get the following error message
```
$ yarn start
yarn run v1.22.4
$ NODE_PATH=src react-scripts start
'NODE_PATH' is not recognized as an internal or external command,
operable program or batch file.
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
```

### Solution:
I had to change a few lines in package.json from:<br>
```
"scripts": {
    "start": "NODE_PATH=src react-scripts start",
    "build": "NODE_PATH=src react-scripts build",
    "test": "NODE_PATH=src react-scripts test",
    "eject": "react-scripts eject"
}
```
to:<br>
```
"scripts": {
    "start": "react-scripts start NODE_PATH=src",
    "build": "react-scripts build NODE_PATH=src",
    "test": "react-scripts test NODE_PATH=src",
    "eject": "react-scripts eject"
}
```