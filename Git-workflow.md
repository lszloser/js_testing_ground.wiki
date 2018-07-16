# Git work flow

## Repository structure

We assume below repository structure: 

```
x-x-stable - production versions
master - current release branch
```

**Gold rule is not commit directly to master and x-x-stable never ever!**

## Working on feature

To start work on feature get last master version

```
git checkout master
git pull --rebase
```

Then create branch for feature run

```
git checkout -b 111_new_feature
```

It is good practice to include ticket number and short description in branch name 

After creating branch you should publish it and add remote tracking.

```
git push -u origin 111_new_feature
```

Try push your commits as soon as possible. It will help show your work and get feedback or help from other developers. It can also avoid making design mistakes that can force you to rewrite your work.

You should rebase with master as often as possible. It will keep your work in sync with master branch

```
git checkout master
git pull --rebase
git checkout 111_new_feature
git rebase master
git push origin +111_new_feature
```
## Making pull request

When you finish working on feature you should create pull request on github.

* Go to https://github.com/lszloser/js_testing_ground
* Click on Branch list and select 111_new_feature
* Click on Pull Request

If your application has tests run them and paste results in pull request.

Other developer should check your pull request. He check code quality without testing feature. It is up to you (mostly using tests) and QA to check feature.
