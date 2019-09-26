## Installation

```bash
$> git clone https://github.com/FNNDSC/ChRIS_store_ui
$> cd ChRIS_store_ui
$> yarn install
```

## Serve

```bash
$> yarn build
$> yarn serve
```

## Development and testing

### JavaScript package manager prerequisite

* [yarn][yarn-link]

Open a terminal in the directory of this README file

### ChRIS Store server prerequisite

[Click here][chris-store] for instructions on how to setup the ChRIS Store

### Commands

Install dependencies

```bash
$> yarn install
```

Start web server in watch mode (used for developing)

```bash
$> yarn start
```

Start tests in watch mode

```bash
$> yarn test
```

### Precommit

Before each commit, a precommit script is run automatically to ensure all tests pass and all JavaScript code follows the [Airbnb style guide][airbnb-style]

To do this step manually, run `yarn precommit` after staging files.

[yarn-link]: https://yarnpkg.com/