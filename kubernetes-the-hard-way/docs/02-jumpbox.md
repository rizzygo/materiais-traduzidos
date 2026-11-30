# Preparar o jumpbox

Neste laboratório, você transforma uma das quatro máquinas no `jumpbox`. É dela que você vai rodar os comandos do tutorial. Usamos uma máquina dedicada para todo mundo ter o mesmo ambiente, mas os comandos também rodam em quase qualquer máquina, inclusive no seu computador com macOS ou Linux.

Pense no `jumpbox` como a máquina de administração, a sua base enquanto você monta o cluster Kubernetes do zero. Antes de começar, instale algumas ferramentas de linha de comando e clone o repositório do Kubernetes The Hard Way. Ele traz arquivos de configuração usados em vários componentes do Kubernetes ao longo do tutorial.

Entre no `jumpbox`:

```bash
ssh root@jumpbox
```

Todos os comandos rodam como `root`. É só para facilitar: assim você digita menos comandos para montar tudo.

### Instalar as ferramentas de linha de comando

Agora que você entrou no `jumpbox` como `root`, instale as ferramentas de linha de comando que o tutorial usa.

```bash
{
  apt-get update
  apt-get -y install wget curl vim openssl git
}
```

### Baixar o repositório do GitHub

Agora baixe uma cópia do tutorial original. Ela traz os arquivos de configuração e os modelos usados para montar o cluster do zero. Clone o repositório do Kubernetes The Hard Way com o `git`:

```bash
git clone --depth 1 \
  https://github.com/kelseyhightower/kubernetes-the-hard-way.git
```

Entre na pasta `kubernetes-the-hard-way`:

```bash
cd kubernetes-the-hard-way
```

Esta é a pasta de trabalho até o fim do tutorial. Se você se perder, rode `pwd` para conferir se está na pasta certa antes de rodar os comandos no `jumpbox`:

```bash
pwd
```

```text
/root/kubernetes-the-hard-way
```

### Baixar os binários

Nesta seção, você baixa os binários dos componentes do Kubernetes. Eles ficam na pasta `downloads` do `jumpbox`. Assim cada binário é baixado uma vez só, e não uma vez por máquina do cluster, o que economiza internet.

A lista dos binários fica no arquivo `downloads-amd64.txt` ou no `downloads-arm64.txt`, conforme a arquitetura da sua máquina. Veja a lista com o `cat`:

```bash
cat downloads-$(dpkg --print-architecture).txt
```

Baixe os binários para a pasta `downloads` com o `wget`:

```bash
wget -q --show-progress \
  --https-only \
  --timestamping \
  -P downloads \
  -i downloads-$(dpkg --print-architecture).txt
```

São mais de `500` megabytes, então pode demorar, conforme a sua conexão. Quando terminar, liste os arquivos com o `ls`:

```bash
ls -oh downloads
```

Extraia os binários dos pacotes e organize tudo dentro da pasta `downloads`.

```bash
{
  ARCH=$(dpkg --print-architecture)
  mkdir -p downloads/{client,cni-plugins,controller,worker}
  tar -xvf downloads/crictl-v1.32.0-linux-${ARCH}.tar.gz \
    -C downloads/worker/
  tar -xvf downloads/containerd-2.1.0-beta.0-linux-${ARCH}.tar.gz \
    --strip-components 1 \
    -C downloads/worker/
  tar -xvf downloads/cni-plugins-linux-${ARCH}-v1.6.2.tgz \
    -C downloads/cni-plugins/
  tar -xvf downloads/etcd-v3.6.0-rc.3-linux-${ARCH}.tar.gz \
    -C downloads/ \
    --strip-components 1 \
    etcd-v3.6.0-rc.3-linux-${ARCH}/etcdctl \
    etcd-v3.6.0-rc.3-linux-${ARCH}/etcd
  mv downloads/{etcdctl,kubectl} downloads/client/
  mv downloads/{etcd,kube-apiserver,kube-controller-manager,kube-scheduler} \
    downloads/controller/
  mv downloads/{kubelet,kube-proxy} downloads/worker/
  mv downloads/runc.${ARCH} downloads/worker/runc
}
```

```bash
rm -rf downloads/*gz
```

Deixe os binários executáveis.

```bash
{
  chmod +x downloads/{client,cni-plugins,controller,worker}/*
}
```

### Instalar o kubectl

Nesta seção, você instala no `jumpbox` o `kubectl`, a ferramenta oficial de linha de comando do Kubernetes. Mais adiante, com o cluster pronto, é com ele que você conversa com o control plane.

Copie o binário do `kubectl` para a pasta `/usr/local/bin/`. Ele já ficou executável no passo anterior, com o `chmod`:

```bash
{
  cp downloads/client/kubectl /usr/local/bin/
}
```

Pronto, o `kubectl` está instalado. Confira rodando:

```bash
kubectl version --client
```

```text
Client Version: v1.32.3
Kustomize Version: v5.5.0
```

Agora o `jumpbox` tem todas as ferramentas de linha de comando que os laboratórios do tutorial pedem.

Próximo: [Criar as máquinas do cluster](03-compute-resources.md)
