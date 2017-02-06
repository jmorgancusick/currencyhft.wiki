The server is run in a [tmux](https://tmux.github.io/) session. [Here](http://askubuntu.com/a/220880) is a good link that should have all the commands you need.

1. [Connect to the server](Connect to Currency Server)

2. Attach to the tmux session

   `tmux attach -t node`

   **Note:** use `tmux list-sessions` if node session cannot be found

3. Ctrl-c to kill the server

4. Start the server

   `npm start` from the /home/sdd/Documents/currencyhft/node directory

   **Note:** check directory with `pwd`, if not in the correct directory, run `cd /home/sdd/Documents/currencyhft/node`

5. Ctrl-b then d to detach from tmux session