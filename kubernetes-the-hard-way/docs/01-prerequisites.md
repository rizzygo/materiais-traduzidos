# Pré-requisitos

Neste laboratório, você confere o que cada máquina precisa ter para seguir o tutorial.

## Máquinas virtuais ou físicas

O tutorial precisa de quatro (4) máquinas virtuais ou físicas, ARM64 ou AMD64, com Debian 12 (bookworm). A tabela abaixo mostra as quatro máquinas e quanto cada uma precisa de CPU, memória e disco.

| Nome    | Para que serve         | CPU | RAM   | Disco   |
|---------|------------------------|-----|-------|---------|
| jumpbox | Máquina de administração | 1 | 512MB | 10GB    |
| server  | Servidor do Kubernetes | 1   | 2GB   | 20GB    |
| node-0  | Worker node do Kubernetes | 1 | 2GB  | 20GB    |
| node-1  | Worker node do Kubernetes | 1 | 2GB  | 20GB    |

Você escolhe como criar as máquinas. A única exigência é que cada uma atenda aos requisitos acima, incluindo a configuração e a versão do sistema operacional. Com as quatro máquinas prontas, confira o sistema operacional no arquivo `/etc/os-release`:

```bash
cat /etc/os-release
```

Você deve ver algo parecido com isto:

```text
PRETTY_NAME="Debian GNU/Linux 12 (bookworm)"
NAME="Debian GNU/Linux"
VERSION_ID="12"
VERSION="12 (bookworm)"
VERSION_CODENAME=bookworm
ID=debian
```

Próximo: [Preparar o jumpbox](02-jumpbox.md)
