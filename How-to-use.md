You can use pyaws in a couple of ways.

### Saving the package to where `python` looks for libraries
<details>
<summary>Show instructions</summary>

1. Within the terminal, run the command `pip show pip` and take not of the `Location` response that this command gives you. This will list where you current python environment looks for libraries. 

- 1.1 If you DO NOT have a `venv` activated then this should be something like `Location: /home/<user_name>/.local/lib/python3.10/site-packages`. 

- 1.2 If you do have a `venv` activated then it may look something like `Location: /path/to/where/you/keep/your/venvs/<venv_name>/lib/python3.10/site-packages`

</details>