# Welcome to the YAMS wiki!
## How I've set my dev environment!
### Fish2
I like the [fish shell] (https://fishshell.com/). I have installed and made it my default shell as follows.
```bash
# add repository and update
$ sudo apt-add-repository ppa:fish-shell/release-2
$ sudo apt-get update
# install fish
$ sudo apt-get install fish
# make fish as your default shell
$ chsh -s /usr/bin/fish
# Note: Logout and re-login in order to get the effect of changed default shell.
```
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

### To be added in the Dev Env
1. Dialyzer
2. Typer - 
3. EUnit - Erlang Unit Testing
4. Proper/Quick Check - for property based testing
5. Tidier - for code refactoring (code compaction)
6. Wrangler - for code refactoring
7. Erlang Doc - for documentation
8. EDTS - Erlang Development Tool Suite on emacs)
9. Elvis - Erlang Style Reviewer
10. Percept2 - Erlang Profiler
11. Tsung/MZBench - load testing tool

## Frameworks/Libraries, I intend to use
1. Ranch - Acceptor pool
2. Cowboy/WebMachine - HTTP/REST interface
3. Riak Core - framework for developing distributed applications
4. Riak Pipe - framework for Erlang process composition in parallel (kind of UNIX pipes) (built on top of Riak Core)
5. Riak PG/GProc/Syn - Erlang process registry
6. Plumtree - Epidemic Broadcast Trees
7. Fuse/Circuit Breaker - circuit breaker
8. Fuse LB - simple load balancer 
9. JSX - Erlang JSON
10. Lager - for logging