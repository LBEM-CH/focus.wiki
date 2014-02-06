## HowTo create a new branch
1. Create a local branch with `git checkout feature1`
2. Implement the new feature
3. Push to remote with `git push origin feature1`
4. Merge the branch back
5. Delete the feature branch locally
6. Delete the feature branch remotely

## HowTo checkput a remote feature branch
1. `git fetch origin`
2. `git checkout -b feature1 origin/feature1`