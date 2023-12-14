These steps describe how to rebase your feature branch onto the latest version of the `redocly-migration` branch in case you had an open PR against the original `redocly-migration` branch before it itself was rebased on the latest `master`.

> **Caution:** These instructions are untested. Proceed with caution.

1. Fetch the latest from the XRPLF remote

       git fetch XRPLF

    Note, the XRPLF remote might have a different name on your machine such as `origin`, `ripple`, or something else instead of `XRPLF`. If you're not sure, `git remote -v` should show you which of your remotes points to which repos.

2. Switch to the `redocly-migration` branch if you aren't on it already.

       git switch redocly-migration

3. If you had previously checked out the branch, your local version is now "diverged" from the version on GitHub. Reset your `redocly-migration` branch to match the rebased remote version:

       git reset --hard XRPLF/redocly-migration

    As before, the XRPLF remote may have a different name on your machine such as `origin`.

4. Install the latest deps with npm. (This is best done now so you can resolve css conflicts later.)

       npm i

5. Check out your working branch.

       git switch migrate-validator-domain-verify

    Change the branch name based on your specific feature branch.

6. Start an interactive rebase on the updated redocly-migration branch

       git rebase -i redocly-migration

    In the editor, you should see a "to-do list" of commits for the rebase. The following commits have been removed from the rebased branch, so if you see them, you should change `pick` to `drop` (or `d` for short) in the to-do list:

       drop 713241020d Comment out template frontmatter for Redocly compatibility
       drop 35ec03cc58 Move assets/ to static/ for Redocly compat
       drop 3edc788c92 Fix template script
       drop 1a71b230c4 Make page show up at /dev-tools/xrp-faucets
       drop 7f9542ecc2 Use React for modal form
       drop 826a1e531c Revert "Use React for modal form"
       drop 2ba8f78705 Revert "Make page show up at /dev-tools/xrp-faucets"
       drop ee0642e5be Revert "Fix template script"

    A lot of other commits have been squashed in the new branch as well, so keep an eye out for others and drop those as well. **The only commits you want to `pick` (or squash) are the new work specific to that feature branch.** You can optionally take this as an opportunity to squash a bunch of your in-progress commits into a bigger, more complete commit, too.

7. Proceed with the rebase, resolving merge conflicts as they come up. A likely one is the css file. If that comes up, the correct solution is to delete the old one (`devportal2022-v5.css`) and rebuild the new one (`devportal2024-v1.css`).

       git rm content/static/css/devportal2022-v25.css

    It might instead be in this location:

       git rm assets/css/devportal2022-v5.css

   The command to build the new one should be run from the repo top (not in the `styles/` dir anymore):

       npm run build-css
       git add content/static/css/devportal2024-v1.css

   Only continue with the rebase after you've also resolved any other merge conflicts.

       git rebase --continue

8. Finally, when your rebase is done, check that the list of commits looks sensible.

       git log

9. Assuming it does, force-push your feature branch back to GitHub:

       git push -f XRPLF migrate-validator-domain-verify

    As before, you should adjust the remote name and feature branch name according to your specific case.