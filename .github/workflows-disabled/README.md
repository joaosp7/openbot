# Workflows desligados

Todos os workflows do GitHub Actions deste fork foram movidos de `.github/workflows/`
para esta pasta. O GitHub só executa workflows que estão em `.github/workflows/`,
então nada aqui roda (nem push, nem PR, nem agendamento, nem execução manual).

## Como ligar de novo

Todos de uma vez:

```sh
git mv .github/workflows-disabled .github/workflows
git rm .github/workflows/README.md
```

Só um workflow (por exemplo, o `ci.yml`):

```sh
mkdir -p .github/workflows
git mv .github/workflows-disabled/ci.yml .github/workflows/ci.yml
```

Ou reverta o commit que fez essa mudança com `git revert`.
