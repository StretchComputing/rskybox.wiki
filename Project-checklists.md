## HTML5 JavaScript Agent File Updates

When changes are made to rskybox.js and/or rskybox-config.js, the following steps should be observed:

1. Do not copy over the files wholesale. Rather, perform file diffs and merge changes in line by line. There are some significant differences between the agent files and the files used for the rSkybox HTML5 app (especially, statusCodeHandlers).
1. Bump the version in the agent files to indicate that they have changed.