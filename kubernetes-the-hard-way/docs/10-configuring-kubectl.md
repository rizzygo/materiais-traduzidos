# Configurar o kubectl para acesso remoto

Neste laboratório, você gera um kubeconfig para o `kubectl` com as credenciais do usuário `admin`.

> Rode os comandos deste laboratório no `jumpbox`.

## O kubeconfig do admin

Todo kubeconfig precisa de um API Server para se conectar.

Graças à linha que você pôs no `/etc/hosts` num laboratório anterior, o `ping` para `server.kubernetes.local` deve responder.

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

Gere um kubeconfig para se autenticar como o usuário `admin`:

```bash
{
  kubectl config set-cluster kubernetes-the-hard-way \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --server=https://server.kubernetes.local:6443

  kubectl config set-credentials admin \
    --client-certificate=admin.crt \
    --client-key=admin.key

  kubectl config set-context kubernetes-the-hard-way \
    --cluster=kubernetes-the-hard-way \
    --user=admin

  kubectl config use-context kubernetes-the-hard-way
}
```
O comando acima cria o kubeconfig no lugar padrão do `kubectl`, `~/.kube/config`. Por isso, dá para rodar o `kubectl` sem indicar a configuração.


## Conferir

Confira a versão do cluster:

```bash
kubectl version
```

```text
Client Version: v1.32.3
Kustomize Version: v5.5.0
Server Version: v1.32.3
```

Liste os nodes do cluster:

```bash
kubectl get nodes
```

```
NAME     STATUS   ROLES    AGE    VERSION
node-0   Ready    <none>   10m   v1.32.3
node-1   Ready    <none>   10m   v1.32.3
```

Próximo: [Criar as rotas de rede dos pods](11-pod-network-routes.md)
