First, install [git](https://git-scm.com/downloads), [yarn](https://classic.yarnpkg.com/lang/en/docs/install/#mac-stable), and [node.js version 22.90](https://nodejs.org/en/download/package-manager) or later. Then, run the following to install this repo:
```
$ git clone https://github.com/graceoncampus/goc-web-v3/
$ cd goc-web-v3
```
To install the required dependencies, run
```
$ yarn
```
Note: if it gives gyp errors, try to just keep going and ignore them (Ctrl + C).

Please also install [Prettier and turn on format on save!
](https://www.digitalocean.com/community/tutorials/how-to-format-code-with-prettier-in-visual-studio-code#prerequisites)

## Amplify

Follow [this guide](https://docs.amplify.aws/gen1/javascript/tools/cli/start/set-up-cli/) to set up Amplify. Contact a web team lead to make a user for you!
- ADMIN: create the user for them, save the access/secret access keys, and allow console access & generate a password for them. Then, have them run `amplify configure`, and using the info you got from creating their account, have them sign in.
Then, run the following:

```
$ amplify pull --appId d1afaiv4wnjkx7 --envName dev
```

Pulls amplify things into your local github repo under src. Note: you likely should login using AWS!

```
$ amplify codegen
```

Auto-generates all the graphql models. Now, to start the program do

```
$ yarn start
```