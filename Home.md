# Welcome to the YAMS wiki!
## How I've set my dev environment!
### Rebar3

[Earlware] (http://blog.erlware.org) has a series of blogs explaining rebar3, [here] (http://blog.erlware.org/rebar3-features-part-1-local-install-and-upgrade/) is its first part. It shows how to install rebar3. 

```bash
$ git clone https://github.com/rebar/rebar3.git
$ cd rebar3
$ ./bootstrap
$ ./rebar3 local install
===> Extracting rebar3 libs to $HOME/.cache/rebar3/lib...
===> Writing rebar3 run script $HOME/.cache/rebar3/bin/rebar3...
===> Add to $PATH for use: export PATH=$HOME/.cache/rebar3/bin:$PATH
```

Once, installed as mentioned in the blog, path to the *rebar3* binary is required to be exported in the $PATH variable. This would be tricky on [Fish Shell] (https://fishshell.com/docs/current/tutorial.html). It can be set as mentioned [here] (https://fishshell.com/docs/current/tutorial.html#tut_path). Following is the way, I have configured on my machine.

```bash
$ set PATH $PATH $HOME/.cache/rebar3/bin
```