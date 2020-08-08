### bashrc
```
export BASH_SILENCE_DEPRECATION_WARNING=1
export CLICOLOR=1
export LSCOLORS=GxFxCxDxBxegedabagaced
parse_git_branch() {
  git branch 2> /dev/null | sed -e "/^[^*]/d" -e "s/* \(.*\)/ (\1)/"
}
export PS1="\[\e[1;31m\]\u\[\e[m\]\[\e[32m\]@\[\e[m\]\[\e[1;33m\]\h\[\e[m\]\[\e[32m\]:\[\e[m\] \[\e[36m\]\w\[\e[m\]\[\e[35m\]\$(parse_git_branch)\[\033[00m\] \n$ "

alias e="exit"
alias gs="git status"
alias gd="git diff"
alias gpl="git pull"
alias gps="git push"
alias gpp="gpl && gps"
alias cm="git commit -m"
alias cma="git commit -am"
alias cmaa="git add -A && cm"
alias fn="cd /Users/light/Developer/vhosts"
alias fw="cd /Users/light/Developer/www"
alias comi="composer install -vvv --prefer-dist"
alias comu="composer update -vvv --prefer-dist"
alias l="ls"
alias ll="l -al"
alias cmd="cmd.exe"
alias ..="cd .."
alias c="code ."
alias pnedu="cd /Users/light/Developer/www/phuongnam/pnedu"
alias duhoc="cd /Users/light/Developer/www/phuongnam/duhoc"
```


### bash_profile
```
source ~/.bashrc
#export PATH="/usr/local/opt/php@7.3/bin:$PATH"
#export PATH="/usr/local/opt/php@7.3/sbin:$PATH"
export PATH="/usr/local/Cellar/mysql@5.7/5.7.29/bin:$PATH"
export PATH="/usr/local/Cellar/php@7.3/7.3.17_1/bin:$PATH"
[[ -r "/usr/local/etc/profile.d/bash_completion.sh" ]] && . "/usr/local/etc/profile.d/bash_completion.sh"
```