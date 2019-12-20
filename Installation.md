[![CodeEngine](https://engine.codes/img/logos/banner.svg)](https://engine.codes)

CodeEngine is published as an [NPM package](https://www.npmjs.com/package/code-engine), which can be installed using the [NPM CLI](https://docs.npmjs.com/cli/install.html).

### tl;dr
If you're already familiar with NPM, then run this command to install CodeEngine:

```bash
npm install -g code-engine
```

If you're not familiar with NPM, or the above command doesn't work, then read below.


Prerequisites
-------------------------------
To install CodeEngine, you need the following software to be installed first:

### Node.js version 13.0.0 or later
To see if you have Node.js installed, or to check which version you have installed, open a terminal window and run the following command:

```bash
node --version
```

If you get an error, then Node isn't installed. If you see a version number that's lower than 13.0.0, then you need a newer version.  Either way, you can [**go here to download Node.js**](https://nodejs.org/en/) and install it.

### NPM
You'll need [NPM](https://docs.npmjs.com/about-npm/) to install CodeEngine, generators, and plugins. NPM is **installed automatically by Node.js**, so you may already have it.  Open a terminal window and run the following command to check:

```bash
npm --version
```



Installation
-------------------------------
Install CodeEngine using the [`npm install`](https://docs.npmjs.com/cli/install) command.  Add the `-g` flag to install globally so you can run CodeEngine from any terminal window.

```bash
npm install -g code-engine
```

To verify that CodeEngine installed successfully, run the following command:

```bash
code-engine --help
```



Permissions
-------------------------------
Depending on the security settings of your computer, you may get permissions errors when installing CodeEngine, generators, or plugins via NPM.  If you see an `EACCES` error, or any other error related to permissions, then there are a couple workarounds.

### Option 1: Change NPM's default directory
By default, NPM installs global packages in a system directory that you might not have write access to, which could cause permissions errors.  You can [change NPM's default directory](https://docs.npmjs.com/resolving-eacces-permissions-errors-when-installing-packages-globally) to one that you _do_ have write access to.

```bash
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'NPM_CONFIG_PREFIX=~/.npm-global` > ~/.profile
```


### Option 2: Use unsafe permissions
When running the [`npm install`](https://docs.npmjs.com/cli/install) command, you can add `--unsafe-perm` to the end of the command. This installs the package using your user account, rather than the default low-privileged account.

```bash
npm install -g code-engine --unsafe-perm
```

You can also [configure NPM](https://docs.npmjs.com/cli/config) to use `unsafe-perm` by default, so you don't have to specify it each time.

```bash
npm config set unsafe-perm true
```
