This is the really simple sublime text build I use for "compile" on the fly with sublime text. In this case I use nvm, you have to fill there your node location.

```
{
	"shell": true,
    "cmd": ["/Applications/nwjs.app/Contents/MacOS/nwjs ${project_path:${folder}} "],
    "working_dir": "${project_path}",
    "path":"/Users/necsoft/.nvm/versions/v0.12.4/bin:/usr/local/bin:/usr/local/sbin:/usr/bin:/bin:/usr/sbin:/sbin:/opt/X11/bin"
}
```