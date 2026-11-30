# Subir os worker nodes

Neste laboratório, você sobe dois worker nodes. Estes componentes serão instalados: [runc](https://github.com/opencontainers/runc), [plugins de rede de contêiner (CNI)](https://github.com/containernetworking/cni), [containerd](https://github.com/containerd/containerd), [kubelet](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet) e [kube-proxy](https://kubernetes.io/docs/concepts/cluster-administration/proxies).

## Pré-requisitos

Os comandos desta seção rodam no `jumpbox`.

Copie os binários do Kubernetes e os arquivos de unit do systemd para cada worker:

```bash
for HOST in node-0 node-1; do
  SUBNET=$(grep ${HOST} machines.txt | cut -d " " -f 4)
  sed "s|SUBNET|$SUBNET|g" \
    configs/10-bridge.conf > 10-bridge.conf

  sed "s|SUBNET|$SUBNET|g" \
    configs/kubelet-config.yaml > kubelet-config.yaml

  scp 10-bridge.conf kubelet-config.yaml \
  root@${HOST}:~/
done
```

```bash
for HOST in node-0 node-1; do
  scp \
    downloads/worker/* \
    downloads/client/kubectl \
    configs/99-loopback.conf \
    configs/containerd-config.toml \
    configs/kube-proxy-config.yaml \
    units/containerd.service \
    units/kubelet.service \
    units/kube-proxy.service \
    root@${HOST}:~/
done
```

```bash
for HOST in node-0 node-1; do
  scp \
    downloads/cni-plugins/* \
    root@${HOST}:~/cni-plugins/
done
```

Os comandos da próxima seção rodam em cada worker: `node-0` e `node-1`. Entre no worker com o `ssh`. Por exemplo:

```bash
ssh root@node-0
```

## Preparar um worker node

Instale as dependências do sistema operacional:

```bash
{
  apt-get update
  apt-get -y install socat conntrack ipset kmod
}
```

> O socat é o que faz o comando `kubectl port-forward` funcionar.

Desligar o swap

O Kubernetes tem suporte limitado ao swap. Com swap, fica difícil garantir e medir quanta memória cada pod usa.

Confira se o swap está desligado:

```bash
swapon --show
```

Se a saída vier vazia, o swap está desligado. Se estiver ligado, desligue agora com:

```bash
swapoff -a
```

> Para o swap continuar desligado depois de reiniciar, veja a documentação da sua distribuição Linux.

Crie as pastas de instalação:

```bash
mkdir -p \
  /etc/cni/net.d \
  /opt/cni/bin \
  /var/lib/kubelet \
  /var/lib/kube-proxy \
  /var/lib/kubernetes \
  /var/run/kubernetes
```

Instale os binários do worker:

```bash
{
  mv crictl kube-proxy kubelet runc \
    /usr/local/bin/
  mv containerd containerd-shim-runc-v2 containerd-stress /bin/
  mv cni-plugins/* /opt/cni/bin/
}
```

### Configurar a rede CNI

Instale o arquivo de configuração da rede `bridge`:

```bash
mv 10-bridge.conf 99-loopback.conf /etc/cni/net.d/
```

Para o tráfego que passa pela rede `bridge` do CNI ser tratado pelo `iptables`, carregue e configure o módulo do kernel `br-netfilter`:

```bash
{
  modprobe br-netfilter
  echo "br-netfilter" >> /etc/modules-load.d/modules.conf
}
```

```bash
{
  echo "net.bridge.bridge-nf-call-iptables = 1" \
    >> /etc/sysctl.d/kubernetes.conf
  echo "net.bridge.bridge-nf-call-ip6tables = 1" \
    >> /etc/sysctl.d/kubernetes.conf
  sysctl -p /etc/sysctl.d/kubernetes.conf
}
```

### Configurar o containerd

Instale os arquivos de configuração do `containerd`:

```bash
{
  mkdir -p /etc/containerd/
  mv containerd-config.toml /etc/containerd/config.toml
  mv containerd.service /etc/systemd/system/
}
```

### Configurar o kubelet

Instale o arquivo de configuração `kubelet-config.yaml`:

```bash
{
  mv kubelet-config.yaml /var/lib/kubelet/
  mv kubelet.service /etc/systemd/system/
}
```

### Configurar o kube-proxy

```bash
{
  mv kube-proxy-config.yaml /var/lib/kube-proxy/
  mv kube-proxy.service /etc/systemd/system/
}
```

### Iniciar os serviços do worker

```bash
{
  systemctl daemon-reload
  systemctl enable containerd kubelet kube-proxy
  systemctl start containerd kubelet kube-proxy
}
```

Confira se o serviço do kubelet está rodando:

```bash
systemctl is-active kubelet
```

```text
active
```

Faça os passos desta seção nos dois worker nodes, `node-0` e `node-1`, antes de seguir para a próxima.

## Conferir

Rode os comandos abaixo no `jumpbox`.

Liste os nodes registrados no Kubernetes:

```bash
ssh root@server \
  "kubectl get nodes \
  --kubeconfig admin.kubeconfig"
```

```
NAME     STATUS   ROLES    AGE    VERSION
node-0   Ready    <none>   1m     v1.32.3
node-1   Ready    <none>   10s    v1.32.3
```

Próximo: [Configurar o kubectl para acesso remoto](10-configuring-kubectl.md)
