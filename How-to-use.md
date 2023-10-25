You can use pyaws in a couple of ways.

### Saving with `localpip`
<details>
<summary>Show instructions</summary>

To install with `localpip` just run `localpip --package pyaws --install <gitrepo_http>`

</details>

### Saving to `site-packages` (Preferred Method)
<details>
<summary>Show instructions</summary>

This method will give the same functionality as the `localpip` method but requires more steps.

1. Within the terminal, run the command `pip show pip` and take note of the `Location` response that this command gives you. This will list where you current python environment looks for libraries. 

- 1.1 If you DO NOT have a `venv` activated then this should be something like `Location: /home/<user_name>/.local/lib/python3.10/site-packages`. 

- 1.2 If you do have a `venv` activated then it may look something like `Location: /path/to/where/you/keep/your/venvs/<venv_name>/lib/python3.10/site-packages`

2. `cd` into this location and clone the master branch with `git clone --branch master <remote-repo-url>`

3. `cd` out of this directory and now `python` should be able to import `pyaws`. Note that you need to repeat this processes each time you create a new `venv`.

</details>

### Saving to a local directory (Not preferred)
<details>
<summary>Show instructions</summary>

This method will not give you autocomplete on function inputs inside you IDE.

1. To keep things organized, I would create a `gitrepos` folder in your home directory with `mkdir ~/gitrepos`.

2. `cd` into this directory and clone the master branch of the repo with `git clone --branch master <remote-repo-url>`

3. Now each time you what to import `pyaws` into a python script, you need to add the following to the top of your script
```
from sys import path                                                           ▕
path.append("/home/nicholas/GitRepos/pyaws")
```
4. Everything should work now.
</details>