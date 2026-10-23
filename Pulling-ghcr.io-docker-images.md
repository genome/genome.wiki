# Verify access

To pull images from the `ghcr.io` registry, you'll need to have a github account that is a member of any Github Organization linked to the WUSTL enterprise.  You can check if you are authorized by trying to visit the [`genome_perl_environment` package page](https://github.com/orgs/genome/packages/container/package/genome_perl_environment).

If that page works, move on to creating a Personal Access Token below.  If instead it shows an error, the first step will be to ask for an invitation to an organization in the enterprise.  These organizations typically represent individual groups, e.g. [WUSTL Oncology](https://github.com/wustl-oncology/) or [GTAC-MGI](https://github.com/gtac-mgi/) -- if your group doesn't have one, RIS can also help add an organization in the Enterprise for you.  See [the RIS Github Enterprise docs](https://washu.atlassian.net/wiki/spaces/RUD/pages/1845002417/Github+Enterprise) for more info.

# Create a Personal Access Token

Once you've verified you have access via your github account, the next step is to log into the docker registry with this account. You'll first need a [personal access token](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry#authenticating-with-a-personal-access-token-classic) and then to [authorize it](https://docs.github.com/en/enterprise-cloud@latest/authentication/authenticating-with-saml-single-sign-on/authorizing-a-personal-access-token-for-use-with-saml-single-sign-on).  Then this PAT can be used as the password for the `docker login` command.  The short version:

1) Visit [this page](https://github.com/settings/tokens) and Generate a new classic token.
2) Be sure to select the `write:packages` scope while creating the token.
3) Copy down the token to use in the next section below. (Github will only show it to you once!)
4) Choose "Configure SSO" and authorize the token for an organization in the WUSTL enterprise to which you belong.

To check that the token is set properly, visit the token page again and ensure that it shows `write:packages` and that the Authorize button has switched to a `Deauthorize` button, for example:

![screenshot of a token that was successfully authorized](https://github.com/genome/genome/assets/187262/8768d788-ab76-4158-a5a9-d9727b4b6bf1)

# Log into the registry on compute1

On compute1, there is a [special process for logging in via LSF](https://washu.atlassian.net/wiki/spaces/RUD/pages/1705115761/Docker+and+the+RIS+Compute1+Platform#1.-Log-Into-Public-or-Private-Registry).  Be sure your home directory is mounted during this process.

The short version:

Run this, filling in your LSF group name in place of `${group_name}`. It will prompt for your github username. The password should be the token you copied down in step three above.

```bash
LSB_DOCKER_LOGIN_ONLY=1 \
  LSB_DOCKER_LOGIN_SERVER=ghcr.io \
  bsub -G ${group_name} -q general-interactive -Is -a 'docker_build' -- .
```

This should only need to be done once until the token expires.

# Log into the registry on compute2

On compute2 there are two ways to load a docker image.  The directions for logging in vary based on which approach you're planning to use.
## apptainer
This command will log prompt for the token and save your credentials for future use.
```bash
ml ris #in case you haven't loaded the modules yet
ml apptainer #in case you haven't loaded the modules yet
apptainer registry login --username=$USERNAME docker://ghcr.io
```
Replace `$USERNAME` with your github username.

## slurm (using pyxis plugin)
The plugin for slurm expects to find a credential file at `~/.config/enroot/.credentials`. Create it using your editor of choice with the following format:
```
machine ghcr.io login <username> password <token>
```
Replace `<username>` with your github username and `<token>` with the token.
Note that this file is plaintext, so ensure the file permissions are set appropriately:
```bash
chmod go-rwx ~/.config/enroot/.credentials
```