- An example where this command would be useful is when you have 2 or more executables/binary files that has the same name, for example you have `npm` command installed through `nodesource.com`, you then realize when you install the `nodejs` package from the repository, it will also install `/usr/bin/npm` and `/usr/bin/npx` alongside the `/usr/bin/node` binary. This is actually useful if you want a quick installation setup whether you're on a server or a desktop.
- The problem first came when you want to update your `npm` version to a specific version or the latest version. The common way to do it is by using the `npm install -g npm@latest` command, and it'll install the new `npm` binary inside the whatever `npm prefix -g`  directory plus `bin` directory. Here's the command I'm talking about to list all the global binary installations through `npm install -g` command.
-
- ```bash
  ls $(npm prefix -g)/bin
  ```
-
- You can easily change the installation prefix with `npm config set prefix=/yourdir`.
-
- After installing the latest npm version through `npm install -g npm@latest`,  I checked and realized that the version is still the same as before using `npm -v` command. Instead of version 12, I still got the old version 11. This is because the `npm` command I was using is from the `/usr/bin/npm` installed from the `nodejs` package from the `nodesource` repository. What we need is the binary inside the `<prefix>/bin` directory.
  id:: 6b0e324e-c2ed-44a6-9f1d-03e4523ff042
-
- There are multiple ways we can do to work around this: using aliases + bashrc file,  using absolute path directly, or using symbolic link.
- What I'm going to do here is by using symbolic link. Yes the `alternatives` command is basically a command that updates the symbolic link of a file.
-
- `/usr/bin/binA ---> /dir/binA`
-
- Then change it whenever we want:
-
- `/usr/bin/binA ---> /home/binA`
-
- So, we don't necessarily need the `alternatives` command, as the `ln` command is already sufficient in this case.
- If your npm binary is already inside the `/usr/bin/` directory, then you probably need to move it somewhere else, or just simply delete it.
- The steps are simply:
	- Move the original binary.
	  logseq.order-list-type:: number
	- Make a symlink point to that binary.
	  logseq.order-list-type:: number
	- If we want to use another version, just point it to the other binary.
	  logseq.order-list-type:: number
-
- The only thing that comes in handy when using `alternatives` command is you only need to set the known location of the binary files once, and when you want to switch version, you can just do it in a interactive way.
- Here's how you can use it followed by an example.
-
- ```bash
  $ alternatives --help
  
  alternatives version 1.33 - Copyright (C) 2001 Red Hat, Inc.
  This may be freely redistributed under the terms of the GNU Public License.
  
  usage: alternatives --install <link> <name> <path> <priority>
                      [--initscript <service>]
                      [--family <family>]
                      [--follower <follower_link> <follower_name> <follower_path>]*
  ```
-
- Here's an example:
-
- ```bash
  # move/rename the original npm (sudo)
  mv /usr/bin/npm /usr/bin/npmreal
  
  # create a symbolic file link to the original npm
  sudo alternatives --install /usr/bin/npm npm /usr/bin/npmreal 1
  
  # Add our entry 
  sudo alternatives --install /usr/bin/npm npm ~/.local/bin/npm 1
  ```
-
- Then whenever you want to change binary just enter this command:
-
- ```bash
  sudo alternatives --config npm
  
  # output
  There are 2 programs which provide 'npm'.
  
    Selection    Command
  -----------------------------------------------
  *+ 1           /usr/bin/npmreal
     2           /home/yasa/.local/bin/npm
  
  Enter to keep the current selection[+], or type selection number: 2   
  
  ```
-
- So now, you know how to use the `alternatives` command and when to use it. Give it a try and let me know how it goes.
-
-
-
- #linux #fedora
-