# Gerar a chave e a configuração de criptografia dos dados

O Kubernetes guarda vários dados: o estado do cluster, a configuração das aplicações e os secrets. Ele consegue [criptografar](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data) os dados do cluster em repouso, ou seja, enquanto estão guardados.

Neste laboratório, você gera uma chave e uma [configuração de criptografia](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/#understanding-the-encryption-at-rest-configuration) para criptografar os Secrets do Kubernetes.

## A chave de criptografia

Gere uma chave de criptografia:

```bash
export ENCRYPTION_KEY=$(head -c 32 /dev/urandom | base64)
```

## O arquivo de configuração de criptografia

Crie o arquivo de configuração `encryption-config.yaml`:

```bash
envsubst < configs/encryption-config.yaml \
  > encryption-config.yaml
```

Copie o `encryption-config.yaml` para a máquina do control plane:

```bash
scp encryption-config.yaml root@server:~/
```

Próximo: [Subir o cluster do etcd](07-bootstrapping-etcd.md)
