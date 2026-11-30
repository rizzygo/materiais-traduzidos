# Subir o control plane do Kubernetes

Neste laboratório, você sobe o control plane do Kubernetes. Estes componentes vão para o `server`: API Server, Scheduler e Controller Manager.

## Pré-requisitos

No `jumpbox`, copie os binários do Kubernetes e os arquivos de unit do systemd para o `server`:

```bash
scp \
  downloads/controller/kube-apiserver \
  downloads/controller/kube-controller-manager \
  downloads/controller/kube-scheduler \
  downloads/client/kubectl \
  units/kube-apiserver.service \
  units/kube-controller-manager.service \
  units/kube-scheduler.service \
  configs/kube-scheduler.yaml \
  configs/kube-apiserver-to-kubelet.yaml \
  root@server:~/
```

Os comandos deste laboratório rodam no `server`. Entre nele com o `ssh`. Por exemplo:

```bash
ssh root@server
```

## Preparar o control plane

Crie a pasta de configuração do Kubernetes:

```bash
mkdir -p /etc/kubernetes/config
```

### Instalar os binários do control plane

Instale os binários do Kubernetes:

```bash
{
  mv kube-apiserver \
    kube-controller-manager \
    kube-scheduler kubectl \
    /usr/local/bin/
}
```

### Configurar o API Server

```bash
{
  mkdir -p /var/lib/kubernetes/

  mv ca.crt ca.key \
    kube-api-server.key kube-api-server.crt \
    service-accounts.key service-accounts.crt \
    encryption-config.yaml \
    /var/lib/kubernetes/
}
```

Instale o arquivo de unit do systemd `kube-apiserver.service`:

```bash
mv kube-apiserver.service \
  /etc/systemd/system/kube-apiserver.service
```

### Configurar o Controller Manager

Mova o kubeconfig do `kube-controller-manager` para o lugar certo:

```bash
mv kube-controller-manager.kubeconfig /var/lib/kubernetes/
```

Instale o arquivo de unit do systemd `kube-controller-manager.service`:

```bash
mv kube-controller-manager.service /etc/systemd/system/
```

### Configurar o Scheduler

Mova o kubeconfig do `kube-scheduler` para o lugar certo:

```bash
mv kube-scheduler.kubeconfig /var/lib/kubernetes/
```

Instale o arquivo de configuração `kube-scheduler.yaml`:

```bash
mv kube-scheduler.yaml /etc/kubernetes/config/
```

Instale o arquivo de unit do systemd `kube-scheduler.service`:

```bash
mv kube-scheduler.service /etc/systemd/system/
```

### Iniciar os serviços do control plane

```bash
{
  systemctl daemon-reload

  systemctl enable kube-apiserver \
    kube-controller-manager kube-scheduler

  systemctl start kube-apiserver \
    kube-controller-manager kube-scheduler
}
```

> Espere até 10 segundos para o API Server terminar de subir.

Para ver se um componente do control plane está ativo, use o `systemctl`. Por exemplo, para conferir se o `kube-apiserver` subiu e está ativo:

```bash
systemctl is-active kube-apiserver
```

Para um status mais detalhado, com informações do processo e mensagens de log, use o `systemctl status`:

```bash
systemctl status kube-apiserver
```

Se der erro, ou se quiser ver o log de algum componente do control plane, use o `journalctl`. Por exemplo, para o log do `kube-apiserver`:

```bash
journalctl -u kube-apiserver
```

### Conferir

Agora os componentes do control plane devem estar no ar. Confira com o `kubectl`:

```bash
kubectl cluster-info \
  --kubeconfig admin.kubeconfig
```

```text
Kubernetes control plane is running at https://127.0.0.1:6443
```

## RBAC para autorizar o acesso ao kubelet

Nesta seção, você configura as permissões de RBAC que deixam o API Server acessar a API do kubelet em cada worker node. Esse acesso é necessário para ler métricas e logs e para rodar comandos nos pods.

> O tutorial configura a flag `--authorization-mode` do kubelet como `Webhook`. Nesse modo, a autorização é decidida pela API [SubjectAccessReview](https://kubernetes.io/docs/reference/access-authn-authz/authorization/#checking-api-access).

Os comandos desta seção valem para o cluster inteiro e só precisam rodar no `server`.

```bash
ssh root@server
```

Crie a [ClusterRole](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#role-and-clusterrole) `system:kube-apiserver-to-kubelet`, com permissão para acessar a API do kubelet e fazer as tarefas mais comuns de gestão de pods:

```bash
kubectl apply -f kube-apiserver-to-kubelet.yaml \
  --kubeconfig admin.kubeconfig
```

### Conferir

O control plane está no ar. Rode os comandos abaixo no `jumpbox` para conferir se ele funciona:

Faça uma requisição HTTP pedindo a versão do Kubernetes:

```bash
curl --cacert ca.crt \
  https://server.kubernetes.local:6443/version
```

```text
{
  "major": "1",
  "minor": "32",
  "gitVersion": "v1.32.3",
  "gitCommit": "32cc146f75aad04beaaa245a7157eb35063a9f99",
  "gitTreeState": "clean",
  "buildDate": "2025-03-11T19:52:21Z",
  "goVersion": "go1.23.6",
  "compiler": "gc",
  "platform": "linux/arm64"
}
```

Próximo: [Subir os worker nodes](09-bootstrapping-kubernetes-workers.md)
