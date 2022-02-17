We follow C4 = Collective Code Construction Contract.
It is a process that emerged with Pieter Hintjens leadership in ZeroMQ community.

- [Distilled process](https://rfc.zeromq.org/spec/42/)
- [Process with some explanations](https://zguide.zeromq.org/docs/chapter6/#The-ZeroMQ-Process-C)
- [Some more context](https://peertube.co.uk/videos/watch/61645197-aaeb-4279-b37a-b78c106a8f98)

***

#### paths to contribute

There are a few paths to contribute:

- when there is an issue (problem) already agreed by the team that needs to be solved - follow C4 process (clear criteria for a solution and code quality should already be there), with optimistic merge and no judgement.
- when there is no issue yet but you know the solution - submit an issue, collaboratively refine criteria for a solution, discuss your idea if you'd like to, and then follow C4.
- when someone wants to submit a proposal, in that case we discuss on a PR, refine and collaboratively decide (vote?) whether to merge or not. Try to avoid this.

***

#### How to keep the repo in synch with upstream

Mikael does great job with maintaining upstream repo. Keeping both in synch allows us to avoid a lot of work.

To [rebase forked repo onto upstream](https://stackoverflow.com/a/7244456/1537928) to preserve linear history (be careful when some contributors may have local changes!):

```
# Add the remote, call it "upstream":
git remote add upstream https://github.com/whoever/whatever.git

# Fetch all the branches of that remote into remote-tracking branches
git fetch upstream

# Make sure that you're on your master branch:
git checkout master

# Rewrite your master branch so that any commits of yours that aren't
# already in upstream/master are replayed on top of that other branch:
git rebase upstream/master

# You may need to force the push to your own forked repo on GitHub
git push -f origin master
```
Accept 'theirs' for `package-lock.json` to skip complicated merge.

You may need to force [update package-lock.json](https://stackoverflow.com/questions/46653833/is-there-a-way-to-force-npm-to-generate-package-lock-json) afterwards:
```
npm install --package-lock
```