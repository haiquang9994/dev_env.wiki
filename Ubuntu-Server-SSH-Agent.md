```
SSH_ENV="$HOME/.ssh/environment"
start_ssh_agent() {
    echo "Initializing new SSH agent..."
    eval "$(ssh-agent -s)" > "${SSH_ENV}"
    chmod 600 "${SSH_ENV}"
    echo "Succeeded"
}
if [ -z "$SSH_AUTH_SOCK" ] || [ -z "$SSH_AGENT_PID" ]; then
    start_ssh_agent
fi
```