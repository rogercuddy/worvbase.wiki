[BBChange](#bbchange)  


## BBChange

```bash
# Step 1: Clone the idw repository with sparse checkout
git clone --no-checkout https://bitbucket.org/youruser/idw.git idw_sparse
cd idw_sparse
git config core.sparseCheckout true
echo "idw/apps/lib/" >> .git/info/sparse-checkout
git checkout

# Step 2: Create a new branch for the subpath
git checkout -b lib_branch

# Step 3: Rewrite the repository to contain only the subpath
git filter-repo --path idw/apps/lib --path-rename idw/apps/lib/:/

# Step 4: Force Unix line endings
echo "* text eol=lf" > .gitattributes
git add .gitattributes
git commit -m "Add .gitattributes to enforce Unix line endings"

# Step 5: Add the second remote repository
git remote add nva-files https://bitbucket.org/youruser/nva-files.git

# Step 6: Push the new branch to the nva-files remote
git push nva-files lib_branch:main

# Step 7: Cleanup (Optional)
cd ..
rm -rf idw_sparse
```