## Prune local branches that are no longer on develop
This command doesn't delete squash and merged branches, because `-d` doesn't delete branches not merged.

`git fetch --prune && git branch -r | awk '{print $1}' | egrep -v -f /dev/fd/0 <(git branch -vv | grep origin) | awk '{print $1}' | xargs git branch -d`

If you want you can change `-d` to `-D`. Warning: This will delete your new local branches also!
____
## Declaring const Objects
To declare const NSString, put the following code like this:
```objective-c
static NSString * const stringVarName = @"string";
```
____
## Frame VS Bounds
![](https://i.stack.imgur.com/3jcne.jpg)