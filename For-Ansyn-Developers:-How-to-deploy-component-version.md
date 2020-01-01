# In Ansyn project

Bump npm version

`npm version patch --no-git-tag-version`

Build packages (from Linux terminal)

`npm run build:libs`

Publish packages to npm (you need to be login'ed to npm)

`npm run publish:libs`

Create a branch to commit & push the updated `package.json` files

# In Ansyn Implementation project

Run `yarn upgrade [package..]` with the Ansyn packages.  
See the project's readme file for a list of the packages.  
Currently (12.19) the command is

`yarn upgrade @ansyn/ansyn @ansyn/imagery @ansyn/imagery-cesium @ansyn/ol @ansyn/map-facade @ansyn/menu`

Create a branch to commit & push the updated `yarn.lock` file

# Good luck!