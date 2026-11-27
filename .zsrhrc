# Enable Powerlevel10k instant prompt. Should stay close to the top of ~/.zshrc.
# Initialization code that may require console input (password prompts, [y/n]
# confirmations, etc.) must go above this block; everything else may go below.
if [[ -r "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh" ]]; then
  source "${XDG_CACHE_HOME:-$HOME/.cache}/p10k-instant-prompt-${(%):-%n}.zsh"
fi

# Keep PATH free of duplicate entries
typeset -U path PATH

# Live as-you-type completion menu (must load before compinit / oh-my-zsh)
source $HOME/.oh-my-zsh/custom/plugins/zsh-autocomplete/zsh-autocomplete.plugin.zsh

# ---------- PATH ----------
export PATH="$HOME/.local/bin:$HOME/.emacs.d/bin:$PATH"
export ANDROID_HOME="$HOME/Android/Sdk"
export PATH="$PATH:$ANDROID_HOME/emulator:$ANDROID_HOME/platform-tools"
export PATH="$HOME/.opencode/bin:$PATH"
export PATH="$HOME/Applications/CLion-2026.1/clion-2026.1/bin:$PATH"
export PATH="$HOME/Applications/pycharm-2026.1/bin:$PATH"
export PATH="$HOME/Applications/goland-2026.1/GoLand-2026.1/bin:$PATH"
export PATH="$HOME/Applications/idea-2026.1/idea-IU-261.22158.277/bin:$PATH"
export PATH="$HOME/Applications/JetBrains.Rider-2026.1.0.1/JetBrains Rider-2026.1.0.1/bin:$PATH"
export PATH="$HOME/Applications/Antigravity/Antigravity-x64:$PATH"

# Homebrew shell environment
if [[ -x /home/linuxbrew/.linuxbrew/bin/brew ]]; then
  eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
fi

# Railway
[[ -f "$HOME/.railway/env" ]] && source "$HOME/.railway/env"

# ---------- nvm (lazy-loaded for faster startup) ----------
# The default Node version's bin dir is added right away so global npm tools
# (codex, gemini, tsc, ...) work immediately; nvm itself loads on first use.
export NVM_DIR="$HOME/.nvm"
if [[ -r "$NVM_DIR/alias/default" ]]; then
  _nvm_default_bin=( "$NVM_DIR"/versions/node/v$(<"$NVM_DIR/alias/default")*/bin(N/nOn[1]) )
  [[ -n $_nvm_default_bin ]] && export PATH="$_nvm_default_bin[1]:$PATH"
  unset _nvm_default_bin
fi
nvm() {
  unfunction nvm
  [[ -s "$NVM_DIR/nvm.sh" ]] && source "$NVM_DIR/nvm.sh"
  [[ -s "$NVM_DIR/bash_completion" ]] && source "$NVM_DIR/bash_completion"
  nvm "$@"
}

# Default ls colours (also used to colour the completion menu)
eval "$(dircolors -b)"

# ---------- Oh My Zsh ----------
export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME="powerlevel10k/powerlevel10k"

plugins=(
  git
  fzf
)

source $ZSH/oh-my-zsh.sh

# ---------- Completion (zsh-autocomplete) ----------
zstyle ':autocomplete:*' min-input 1
zstyle ':completion:*:descriptions' format '%F{yellow}-- %d --%f'
bindkey '^I' menu-select
bindkey -M menuselect '^I' menu-complete

# ---------- Functions ----------
# Pick directories with fzf and open them in an editor (default: nvim)
editords() {
  local editor="${1:-nvim}"
  local -a sel
  sel=( "${(@f)$(fd --type d . | fzf -m --preview='ls -la --color=always {}')}" )
  [[ -n ${sel[1]} ]] && "$editor" "${sel[@]}"
}

# Pick files with fzf and open them in an editor (default: nvim)
editores() {
  local editor="${1:-nvim}"
  local -a sel
  sel=( "${(@f)$(fzf -m --preview='bat --color=always {}')}" )
  [[ -n ${sel[1]} ]] && "$editor" "${sel[@]}"
}

# ---------- Aliases ----------
alias python=python3

# To customize prompt, run `p10k configure` or edit ~/.p10k.zsh.
[[ ! -f ~/.p10k.zsh ]] || source ~/.p10k.zsh

# Syntax highlighting (loaded last). Its harmless "unhandled ZLE widget" notice
# about zsh-autocomplete's lazily-created widgets is filtered out; real errors still show.
_fsh_log="${TMPDIR:-/tmp}/fsh-$$.log"
source $ZSH/custom/plugins/fast-syntax-highlighting/fast-syntax-highlighting.plugin.zsh 2>"$_fsh_log"
grep -v "unhandled ZLE widget" "$_fsh_log" >&2
rm -f "$_fsh_log"; unset _fsh_log
