You can use pyaws in a couple of ways.

### Installing with `gpip` (Preferred Method)
<details>
<summary>Show instructions</summary>

`gpip` is essentially a `git` helper script that allows for a quick and easy way to create a python library and save the library to the location of your computer where `python` looks for the other existing libraries. At its core, all `gpip` does is clone git repos to the location on your computer where `python` looks for libraries. `gpip` also recognizes actively sourced virtual-environments so that if `gpip --install <gitrepo_http>` is run while a virtual-environment is actively soured, then `gpip` will clone the repo to this specific virtual-environment's `site-packages` folder. The following is the source-code for `gpip`. See below for how to use to install `pyaws`. 

```
#! /bin/bash

# This is a gpip python package maneger. If you add gitrepos to your site
# then gpip gives a way to update the repo quickly without needed to go to
# the site-package directory itself.
#
gpip() {
    # Get the site-packages directory
    site_packages_dir=$(pip show pip | grep Location | cut -d' ' -f2)

    # Helper function to display usage
    display_help() {
        echo "Usage: gpip [OPTIONS]"
        echo "-pn, --package-name <name>      Specify the package folder inside site-packages."
        echo "-u, --update                    Update the specified package."
        echo "-gcc, --get-current-commit      Get the current commit of the specified package."
        echo "-rt, --revert-to <commit>       Revert the specified package to a given commit."
        echo "-pl, --package-location         Display the directory location of the specified package."
        echo "-i, --install <repo_url>        Clone a repository directly into site-packages with an optional specified name."
        echo "-un, --uninstall                Remove the specified package from site-packages."
        echo "-ls, --list                      List all packages potentially installed with gpip."
        echo "-spl, --site-package-location   Display the site-packages directory location."
        echo "-h, --help                      Display this help and exit."
    }

    list_localpip_packages() {
        echo "Packages potentially installed with gpip:"
        for dir in "$site_packages_dir"/*; do
            if [[ -d "$dir/.git" ]]; then
                basename "$dir"
            fi
        done
    }

    # Parse arguments
    while [[ "$#" -gt 0 ]]; do
        case $1 in
            -pn|--package-name)
                package_name="$2"
                package_dir="$site_packages_dir/$package_name"
                shift 2
                ;;
            -u|--update)
                (cd "$package_dir" && git fetch --all && git reset --hard origin/master)
                shift
                ;;
            -gcc|--get-current-commit)
                (cd "$package_dir" && git rev-parse HEAD)
                shift
                ;;
            -rt|--revert-to)
                commit_hash="$2"
                (cd "$package_dir" && git reset --hard "$commit_hash")
                shift 2
                ;;
            -pl|--package-location)
                echo "$package_dir"
                shift
                ;;
            -i|--install)
                repo_url="$2"
                temp_dir=$(mktemp -d)
                (cd "$temp_dir" && git clone "$repo_url")
                
                # If package_name is set, rename the cloned directory. Else use repo's name.
                repo_name=$(basename "$temp_dir"/* .git)
                mv "$temp_dir/$repo_name" "$site_packages_dir/${package_name:-$repo_name}"
                
                rm -rf "$temp_dir"
                shift 2
                ;;
            -un|--uninstall)
                rm -rf "$package_dir"
                echo "Uninstalled $package_name from site-packages."
                shift
                ;;
            -ls|--list)
                list_localpip_packages
                shift
                ;;
            -spl|--site-package-location)
                echo "$site_packages_dir"
                shift
                ;;
            -h|--help)
                display_help
                return 0
                ;;
            *)
                echo "Unknown argument: $1"
                display_help
                return 1
                ;;
        esac
    done
}
```

To use `gpip`, copy the above source code and place place it somewhere on your computer and then source the file. The easiest way to do this is to place `gpip` in either the bottom of your `.bashrc` or `.bash_profile`.

To install with `gpip` just run `gpip --install <gitrepo_http>`. What this will do is use `pip show pip` to find where your current environment looks for `python` libraries and then run `git clone <repo_http>` inside that folder so that the master branch of `pyaws` is now located in the same folder as all your other `python` libraries. This way when you open up a python script within this environment, `pyaws` will be recognized and importable into your script. 

When changes are made to the master branch of `pyaws`, then runnning `gpip --package-name pyaws --update` will reset the head of `pyaws` to the current commit. Other features of `gpip` can be seen by running `gpip --help`.

</details>

### Manually cloning to `site-packages`
<details>
<summary>Show instructions</summary>

This method will give the same functionality as the `gpip` method but requires more steps.

1. Within the terminal, run the command `pip show pip` and take note of the `Location` response that this command gives you. This will list where you current python environment looks for libraries. 

- 1.1 If you DO NOT have a `venv` activated then this should be something like `Location: /home/<user_name>/.local/lib/python3.10/site-packages`. 

- 1.2 If you do have a `venv` activated then it may look something like `Location: /path/to/where/you/keep/your/venvs/<venv_name>/lib/python3.10/site-packages`

2. `cd` into this location and clone the master branch with `git clone --branch master <remote-repo-url>`

3. `cd` out of this directory and now `python` should be able to import `pyaws`. Note that you need to repeat this processes each time you create a new `venv`.

Note that each time an update is made to `pyaws`, you will need to `cd` back to the folder and run `git pull`.

</details>

### Saving to a local directory (Not preferred!)
<details>
<summary>Show instructions</summary>

Almost all of the functions of `pyaws` are wrappers for `bash` functions. The scripts for these bash functions are located in the `pyaws` repo and the python functions that call these `bash` functions assume that the `pyaws` module is located in you python environment's `site-packages` folder. However, each function that calls a bash script in `pyaws` has an optional parameter named `path_to_bash` so if this is your installation method of `pyaws`, then this parameter will always need to be set so that the `python` functions of `pyaws` know where to look to find the `bash` scripts. This method will also not give you autocomplete on function inputs inside you IDE.

1. Clone the master branch of the repo with `git clone --branch master <remote-repo-url>`

2. Now each time you what to import `pyaws` into a python script, you need to add the following to the top of your script

```
from sys import path                                                           ▕
path.append("/path/to/where/you/cloned/pyaws")
import pyaws
```
3. Everything should work now.
</details>