```
SSH_ENV="$HOME/.ssh/environment"
start_ssh_agent() {
    echo "Initializing new SSH agent..."
    eval "$(ssh-agent -s)" > "${SSH_ENV}"
    chmod 600 "${SSH_ENV}"
    echo "Succeeded"
}
if ! ps aux | grep -q "[s]sh-agent" ; then
    start_ssh_agent
fi
```