# In Ansyn project

Create a new branch

`git checkout -b <xxx>`

Bump npm version

`npm version patch --no-git-tag-version`

Commit (will run pre-commit, which will run fix-all, to update the package.json's of the packages)

`git commit -am "<message>"`

Build packages (from Linux terminal)

`npm run build:libs`

Publish packages to npm (you need to be login'ed to npm)

`npm run publish:libs`

Push the new branch, and create a Pull Request

# In Ansyn Implementation project

Run `yarn upgrade [package..]` with the Ansyn packages.  
See the project's readme file for a list of the packages.  
Currently (12.19) the command is

`yarn upgrade @ansyn/ansyn @ansyn/imagery @ansyn/imagery-cesium @ansyn/ol @ansyn/map-facade @ansyn/menu`

Create a new branch + add the updated `yarn.lock` file + commit + push + Pull Request

# Good luck!