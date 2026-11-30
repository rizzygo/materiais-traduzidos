# Kubernetes The Hard Way, em português

Tradução para o português do Brasil do tutorial [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way), de Kelsey Hightower.

Este tutorial monta um cluster Kubernetes do jeito difícil, peça por peça. Ele não serve para quem procura uma ferramenta que sobe o cluster sozinha. O Kubernetes The Hard Way foi feito para aprender: o caminho é longo de propósito, para você entender cada tarefa que coloca um cluster de pé.

> O resultado deste tutorial não é para produção, e a comunidade pode dar pouco suporte. Mas não deixe isso te impedir de aprender!

## Sobre esta tradução

- Traduzido a partir do commit [`52eb26d`](https://github.com/kelseyhightower/kubernetes-the-hard-way/tree/52eb26dad1a3e9e8083a899bc854421eb4842a73) do original, de 9 de abril de 2025.
- Só o texto foi traduzido. Comandos, saídas e arquivos de configuração ficam iguais ao original, e os links continuam apontando para as páginas originais.
- No laboratório 2 você clona o repositório **original**. É de lá que vêm os arquivos de configuração (`ca.conf`, `configs/`, `units/`) usados nos outros laboratórios.
- Termos técnicos ficam em inglês, como se usa no dia a dia: control plane, worker node, pod, deployment, kubeconfig.
- Achou um erro ou o original mudou? Abra uma issue ou um pull request neste repositório.

## Licença

O original é de Kelsey Hightower. O README e o arquivo COPYRIGHT.md dele dizem que o trabalho está sob a licença [Creative Commons Atribuição-NãoComercial-CompartilhaIgual 4.0 Internacional (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt_BR). O repositório original também traz um arquivo LICENSE com a Apache 2.0, copiado aqui sem mudança.

Esta tradução é uma adaptação do texto original, feita pela Rizzygo, e segue a CC BY-NC-SA 4.0: você pode copiar e adaptar, dando o crédito, sem uso comercial e mantendo a mesma licença. Veja [COPYRIGHT.md](COPYRIGHT.md) e [LICENSE](LICENSE).

## Para quem é

Para quem quer entender os fundamentos do Kubernetes e como os componentes principais se encaixam.

## O cluster

O tutorial monta um cluster Kubernetes básico, com todos os componentes do control plane num node só e mais dois worker nodes. É o suficiente para aprender os conceitos principais.

Versões dos componentes:

* [kubernetes](https://github.com/kubernetes/kubernetes) v1.32.x
* [containerd](https://github.com/containerd/containerd) v2.1.x
* [cni](https://github.com/containernetworking/cni) v1.6.x
* [etcd](https://github.com/etcd-io/etcd) v3.6.x

## Laboratórios

O tutorial precisa de quatro (4) máquinas virtuais ou físicas, ARM64 ou AMD64, na mesma rede.

* [Pré-requisitos](docs/01-prerequisites.md)
* [Preparar o jumpbox](docs/02-jumpbox.md)
* [Criar as máquinas do cluster](docs/03-compute-resources.md)
* [Criar a CA e gerar os certificados TLS](docs/04-certificate-authority.md)
* [Gerar os arquivos de autenticação do Kubernetes](docs/05-kubernetes-configuration-files.md)
* [Gerar a chave e a configuração de criptografia dos dados](docs/06-data-encryption-keys.md)
* [Subir o cluster do etcd](docs/07-bootstrapping-etcd.md)
* [Subir o control plane do Kubernetes](docs/08-bootstrapping-kubernetes-controllers.md)
* [Subir os worker nodes](docs/09-bootstrapping-kubernetes-workers.md)
* [Configurar o kubectl para acesso remoto](docs/10-configuring-kubectl.md)
* [Criar as rotas de rede dos pods](docs/11-pod-network-routes.md)
* [Teste rápido do cluster (smoke test)](docs/12-smoke-test.md)
* [Limpar tudo](docs/13-cleanup.md)

## Antes de começar

Este tutorial é avançado. Antes, vale estudar contêineres e usar Kubernetes num cluster local. As trilhas gratuitas do [Rizzygo Ako](https://ako.rizzygo.com.br/trilhas/?trilha=platform-engineering#/t/kubernetes) cobrem essa base, em português.
