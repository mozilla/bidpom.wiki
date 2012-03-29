This guide will demonstrate how to use BIDPOM as a submodule in your project. 

# Adding the submodule to an existing project

    cd ~/workspace/myproject
    git submodule add git://github.com/davehunt/bidpom.git browserid
    git commit -m 'Added BrowserID page object model as submodule.'
    git submodule init

Now you can test the submodule by deleting the browserid directory and allowing it to be recreated:

    rm -rf browserid
    git submodule update

# Changing the version in use
You can use any commit from the BIDPOM project. Most likely you will want to use the `master` branch, but if in the future there are various branches or tags for specific versions you may want to use those.

    cd ~/workspace/myproject/browserid
    git checkout master
    git pull
    cd ..
    git add browserid
    git commit -m 'Updated to latest version of BrowserID page object model.'

## Branches
There is a branch for each environment that should reflect the version of Browser ID in use. These are `master` (dev), `staging`, and `production`. You can use these branches when updating.

## Tags
Whenever BIDPOM is updated for a release there should be an associated tag. If you need to match your BIDPOM to a specific release you can use these tags. For a list of tags us the `git tag` command with no options.

# Updating the submodule
When your main project is cloned for the first time by a user, they will need to init and update the submodule.

    cd ~/workspace
    git clone git://github.com/myuser/myproject.git myproject
    cd myproject
    git submodule init
    git submodule update

If the version of BIDPOM has been modified by an upstream change, you will also need to update the submodule.

    git fetch upstream
    git merge upstream/master
    git submodule update