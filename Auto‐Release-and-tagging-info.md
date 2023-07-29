# Auto Tagging

Auto tagging is done using a plugin called [github-tag-action](https://github.com/anothrNick/github-tag-action) to get the last tag, and whenever there is a new commit to main, it will increase the patch version.

If the commit message contains #minor or #major, then it will bump the respective version. This will just create a tag on the repository.

# Auto Release Creation

Once the commit is tagged, a new release is created using [this plugin](https://github.com/marketplace/actions/automatic-releases) with the respetive version. 

The release will contains a zip with the build-result from inside the docker image and the source code. 

If multiple commits are pushed at once, it will only build the last one. The release will include infos about all the commits that went into the release.