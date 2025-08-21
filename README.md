# alias-commands
.bashrc / .zshrc alias

# =========================================
# Git aliaslar
# =========================================
```bash
alias gs='git status'                       # git status
alias ga='git add'                          # git add
alias gc='git commit -m'                    # git commit -m
alias gp='git push'                         # git push
alias gl='git log --oneline --graph'        # git log graph shaklida
alias gd='git diff'                         # git diff
alias gco='git checkout'                    # git checkout
alias gb='git branch'                       # git branch
alias gpl='git pull'                        # git pull
alias gcl='git clone'                       # git clone
alias gr='git reset'                        # git reset
alias gss='git stash save'                  # git stash save
alias gsp='git stash pop'                   # git stash pop
```

# =========================================
# Linux command aliaslar
# =========================================
alias c='clear'                             # terminalni tozalash
alias ll='ls -la'                           # fayllarni ko‘rish

# =========================================
# Docker aliaslar
# =========================================
alias d-stop-all="docker stop \`docker ps -q\`"               # barcha containerlarni stop qilish
alias d-rm-containers="docker rm \`docker ps -qa\`"           # barcha containerlarni o‘chirish
alias d-rm-images="docker rmi \`docker images -q\`"           # barcha image’larni o‘chirish
alias d-rm-volumes="docker volume rm \`docker volume ls -q\`" # barcha volume’larni o‘chirish
alias d-rm-all="docker stop \`docker ps -qa\` && d-rm-containers && d-rm-volumes && d-rm-images"

alias dc-stop="docker compose stop"                          # docker compose stop
alias dc-down="docker compose down"                          # docker compose down
alias dc-up="docker compose up -d"                           # docker compose up -d
alias dc-up-not-deamon="docker compose up"                   # docker compose up
alias dc-up-with-local-env-not-deamon="docker compose --env-file=.env.local up" # local env bilan up
alias dc-up-with-local-env="dc-up-with-local-env-not-deamon -d" # local env bilan up -d
alias dc-php-exec="docker compose exec php"                  # php exec
alias dc-php-bin-console="docker compose exec php bin/console" # symfony bin/console
alias dc-php-composer-install-and-ask-install="docker compose exec php composer install && docker compose exec php bin/console ask:install"
alias dc-php-ask-install="docker compose exec php bin/console ask:install"
alias dc-php="docker compose exec php bash"                  # php bash
alias dc-redis="docker compose exec redis sh"                # redis sh
alias dc-mysql="docker compose exec mysql bash"              # mysql bash
alias dc-nginx="docker compose exec nginx bash"              # nginx bash
alias dc-logs="docker compose logs"                          # docker compose logs
alias ds-init="docker swarm init"                            # swarm init

# =========================================
# Kubernetes aliaslar
# =========================================
alias k='kubectl'                        # qisqa kubectl
alias kgp='kubectl get pods'             # podlarni ko‘rish
alias kgd='kubectl get deployments'      # deploymentlarni ko‘rish
alias kgs='kubectl get svc'              # service’larni ko‘rish
alias kgn='kubectl get nodes'            # node’larni ko‘rish
alias kgns='kubectl get namespaces'      # namespace’larni ko‘rish
alias kgi='kubectl get ingress'          # ingresslarni ko‘rish

alias kd='kubectl describe'              # resource haqida to‘liq info
alias kl='kubectl logs'                  # loglarni ko‘rish
alias klf='kubectl logs -f'              # loglarni stream qilish
alias kex='kubectl exec -it'             # pod ichiga kirish (shell)

alias kaf='kubectl apply -f'             # yaml fayldan apply qilish
alias kdf='kubectl delete -f'            # yaml fayldan delete qilish
alias kr='kubectl rollout restart'       # rollout restart
alias krs='kubectl rollout status'       # rollout statusini ko‘rish

alias kcuc='kubectl config use-context'  # context almashtirish
alias kccc='kubectl config current-context' # hozirgi context
alias kcn='kubectl config set-context --current --namespace' # namespace o‘zgartirish

alias ktopn='kubectl top nodes'          # node resurslari
alias ktopp='kubectl top pods'           # pod resurslari

alias kep='kubectl edit pods'            # pod edit
alias ked='kubectl edit deployment'      # deployment edit
alias kes='kubectl edit svc'             # service edit

# =========================================
# Dinamik Docker funksiyalar
# =========================================
function dc-push() {
  local app="${1}"
  local tag="${2:-latest}"  # default latest
  if [[ -z "$app" ]]; then
    echo "❌ Loyihaning nomini kiriting. Misol: dc-push my-app [tag]"
    return 1
  fi
  docker buildx build \
    --platform linux/amd64,linux/arm64 \
    -t "tulqinmuxtorov/${app}:${tag}" \
    --push .
}

# =========================================
# Docker Swarm funksiyalar
# =========================================
function ds-deploy() {
  local stack_name="${1:-my_stack}"
  docker stack deploy -c docker-compose.yml "$stack_name"
}

function ds-remove() {
  local stack_name="${1:-my_stack}"
  docker stack rm "$stack_name"
}

function ds-services() {
  local stack_name="${1:-my_stack}"
  docker stack services "$stack_name"
}

function ds-ps() {
  local service_name="$1"
  if [[ -z "$service_name" ]]; then
    echo "❌ Servis nomini kiriting. Misol: ds-ps php"
    return 1
  fi
  docker service ps "$service_name"
}

function ds-update() {
  local service_name="$1"
  local image="$2"
  if [[ -z "$service_name" || -z "$image" ]]; then
    echo "❌ Misol: ds-update bts_php tulqinmuxtorov/php:latest"
    return 1
  fi
  docker service update --image "$image" "$service_name"
}

function ds-logs() {
  local service_name="$1"
  if [[ -z "$service_name" ]]; then
    echo "❌ Servis nomini kiriting. Misol: ds-logs php"
    return 1
  fi
  docker service logs -f "$service_name"
}

function ds-list-stacks() {
  docker stack ls
}
