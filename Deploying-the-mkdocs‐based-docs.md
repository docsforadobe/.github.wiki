> [!IMPORTANT]
> Note that the following guide is only possible for Org admins. If you're stuck at this step, please contact an organization admin to proceed.

Once a conversion-branch PR has been approved & merged into the main repo, it's time to deploy the new docs.

Once the PR has been merged in, the automated build process (from `.\github\workflows\ci.yml`) should run, generating a new branch `gh-pages`. This is the branch we'll use to generate the hosted page via Github Pages.

1. From the Github repo, set up Pages & have it use this new branch.
    - `Settings` > `Pages` > Enable Pages
    - `Deploy from a Branch` > Choose the named branch above
    - For folder, choose "/ (root)"
2. Set up the custom domain (`xx.docsforadobe.dev`)
   - Enable "Enforce HTTPs"
3. In the domain registrar / web host, enable DNS-only hosting for this domain
4. Add a CNAME record pointing to `docsforadobe.github.io`
5. Apply for an SSL cert
6. Remove the legacy docs from readthedocs.io
7. Remove any readthedocs.io hooks from the Github repo
8. Set up branch permissions to require PRs to the main branch