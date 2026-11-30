# Subir o cluster do etcd

Os componentes do Kubernetes não guardam estado: o estado do cluster fica no [etcd](https://github.com/etcd-io/etcd). Neste laboratório, você sobe um cluster do etcd com um node só.

## Pré-requisitos

Copie os binários do `etcd` e os arquivos de unit do systemd para o `server`:

```bash
scp \
  downloads/controller/etcd \
  downloads/client/etcdctl \
  units/etcd.service \
  root@server:~/
```

Os comandos deste laboratório rodam no `server`. Entre nele com o `ssh`. Por exemplo:

```bash
ssh root@server
```

## Subir o etcd

### Instalar os binários do etcd

Instale o servidor `etcd` e a ferramenta de linha de comando `etcdctl`:

```bash
{
  mv etcd etcdctl /usr/local/bin/
}
```

### Configurar o servidor do etcd

```bash
{
  mkdir -p /etc/etcd /var/lib/etcd
  chmod 700 /var/lib/etcd
  cp ca.crt kube-api-server.key kube-api-server.crt \
    /etc/etcd/
}
```

Cada membro de um cluster do etcd precisa de um nome único. Use como nome do etcd o nome da máquina atual:

Instale o arquivo de unit do systemd `etcd.service`:

```bash
mv etcd.service /etc/systemd/system/
```

### Iniciar o servidor do etcd

```bash
{
  systemctl daemon-reload
  systemctl enable etcd
  systemctl start etcd
}
```

## Conferir

Liste os membros do cluster do etcd:

```bash
etcdctl member list
```

```text
6702b0a34e2cfd39, started, controller, http://127.0.0.1:2380, http://127.0.0.1:2379, false
```

Próximo: [Subir o control plane do Kubernetes](08-bootstrapping-kubernetes-controllers.md)
