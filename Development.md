
### forrtl: too many files open

linux has a limit on the number of files that can be open. Linux, the default is 1024 file descriptors per process. The limit is per user on a per session basis. The limit can be checked with:

~~~
ulimit -n
~~~

and set as:

~~~
ulimit -n 4096
~~~

A more persistent solution is to set the default limits via /etc/security/limits.conf
~
<username>       soft    nofile          4096
<username>       hard    nofile          4096
~

more info:
https://www.tecmint.com/increase-set-open-file-limits-in-linux/

### Copying projects to wepp1

After copying into /geodata/weppcloud_runs/ run the set_wd.py script

![](https://user-images.githubusercontent.com/3652906/38110898-f797d838-3351-11e8-9263-c631fd51c155.png)

[Blackwood_forStats](https://wepp1.nkn.uidaho.edu/weppcloud/runs/Blackwood_forStats/lt/)

### Notepadqq

To install Notepadqq from Ubuntu, simply run the following commands in a terminal:

~~~
sudo add-apt-repository ppa:notepadqq-team/notepadqq
sudo apt-get update
sudo apt-get install notepadqq
~~~