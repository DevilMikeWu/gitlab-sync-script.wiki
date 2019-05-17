#!/bin/bash

changed=false
git fetch

# clear local branch info, which's remote branch has deleted.
git remote prune origin
git remote prune melco

# delete all local branch except master
git branch | grep -v "master" | xargs git branch -D

git branch -r | grep -v '\->' | while read remote; do
  #statements
  echo "--- $remote"
  if [[ $remote == *"origin"* ]]; then
    echo "${remote#origin/}";
    echo "$remote";
    git branch --track "${remote#origin/}" "$remote";
    git checkout "${remote#origin/}"
    git pull --rebase
  fi
done

git push --mirror --no-verify melco