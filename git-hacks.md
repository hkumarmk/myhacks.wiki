## Split big repo to different ones

I tried git subtree approach(I tried git-splits), but the issue for me is that before, I combined that repo with few other repos - (I wanted to merge multiple repos as subdirectories of this repo), in which case history has some non-existant directories (it was there when they were independent repos, but since got merged to subdirectories, they dont exist now.) So I was facing two problems - 1. it was causing some duplicate commits. 2. It still had some unwanted commits because of above mentioned issues( commits which install non-existant files )

Then I took a different approach - remove all unwanted directories/files with history. To make this happen, I used below command and checked with git log to see if there any unwanted commit there and add those files/directories in below command and run again until i have all unwanted commits/direcotries cleaned up.

```
git filter-branch -f --index-filter   "git rm -r -f --cached --ignore-unmatch playbooks/inventory/all-in-one playbooks/vars/contrail_agent.yml            playbooks/vars/contrail_analyticsdb.yml      playbooks/vars/contrail_controller.yml       playbooks/vars/contrail_lb.yml playbooks/vars/contrail_analytics.yml playbooks/vars/contrail_kube_manager.yml     playbooks/vars/contrail_mesos_manager.yml README.md LICENSE reqirements.yml vagrant .gitignore Vagrantfile tasks/ test.yml defaults vars templates files handlers meta templates vars vagrant CHANGELOG.* library tests .travis.* Dockerfile ci build.sh dockerfiles" --prune-empty -- --all

```