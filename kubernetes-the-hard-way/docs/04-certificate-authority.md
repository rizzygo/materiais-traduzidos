# Criar a CA e gerar os certificados TLS

Neste laboratório, você monta uma [infraestrutura de chaves públicas (PKI)](https://en.wikipedia.org/wiki/Public_key_infrastructure) com o openssl: cria uma autoridade certificadora (CA) e gera os certificados TLS destes componentes: kube-apiserver, kube-controller-manager, kube-scheduler, kubelet e kube-proxy. Rode os comandos desta seção no `jumpbox`.

## A autoridade certificadora

Nesta seção, você cria a autoridade certificadora que vai gerar os certificados TLS dos outros componentes do Kubernetes. Montar uma CA e gerar certificados com o `openssl` pode levar tempo, ainda mais na primeira vez. Para simplificar, o autor do tutorial incluiu o arquivo de configuração `ca.conf`, com tudo o que é preciso para gerar o certificado de cada componente.

Leia com calma o arquivo `ca.conf`:

```bash
cat ca.conf
```

Você não precisa entender tudo do `ca.conf` para terminar o tutorial. Use o arquivo como ponto de partida para estudar o `openssl` e a configuração por trás da gestão de certificados.

Toda autoridade certificadora começa com uma chave privada e um certificado raiz. Aqui você cria uma CA autoassinada. Ela basta para o tutorial, mas não é o que se faz num ambiente de produção de verdade.

Gere o certificado e a chave privada da CA:

```bash
{
  openssl genrsa -out ca.key 4096
  openssl req -x509 -new -sha512 -noenc \
    -key ca.key -days 3653 \
    -config ca.conf \
    -out ca.crt
}
```

Resultado:

```txt
ca.crt ca.key
```

## Criar os certificados de cliente e de servidor

Nesta seção, você gera os certificados de cliente e de servidor de cada componente do Kubernetes e um certificado de cliente para o usuário `admin`.

Gere os certificados e as chaves privadas:

```bash
certs=(
  "admin" "node-0" "node-1"
  "kube-proxy" "kube-scheduler"
  "kube-controller-manager"
  "kube-api-server"
  "service-accounts"
)
```

```bash
for i in ${certs[*]}; do
  openssl genrsa -out "${i}.key" 4096

  openssl req -new -key "${i}.key" -sha256 \
    -config "ca.conf" -section ${i} \
    -out "${i}.csr"

  openssl x509 -req -days 3653 -in "${i}.csr" \
    -copy_extensions copyall \
    -sha256 -CA "ca.crt" \
    -CAkey "ca.key" \
    -CAcreateserial \
    -out "${i}.crt"
done
```

O comando acima gera, para cada componente do Kubernetes, uma chave privada, um pedido de certificado e o certificado assinado. Liste os arquivos gerados com:

```bash
ls -1 *.crt *.key *.csr
```

## Distribuir os certificados

Nesta seção, você copia os certificados para cada máquina, na pasta onde cada componente do Kubernetes procura o seu par de certificado e chave. Num ambiente real, trate esses certificados como segredos: os componentes usam eles como credencial para se autenticar uns com os outros.

Copie os certificados e as chaves certas para o `node-0` e o `node-1`:

```bash
for host in node-0 node-1; do
  ssh root@${host} mkdir /var/lib/kubelet/

  scp ca.crt root@${host}:/var/lib/kubelet/

  scp ${host}.crt \
    root@${host}:/var/lib/kubelet/kubelet.crt

  scp ${host}.key \
    root@${host}:/var/lib/kubelet/kubelet.key
done
```

Copie os certificados e as chaves certas para o `server`:

```bash
scp \
  ca.key ca.crt \
  kube-api-server.key kube-api-server.crt \
  service-accounts.key service-accounts.crt \
  root@server:~/
```

> Os certificados de cliente do `kube-proxy`, do `kube-controller-manager`, do `kube-scheduler` e do `kubelet` vão servir, no próximo laboratório, para gerar os arquivos de autenticação.

Próximo: [Gerar os arquivos de autenticação do Kubernetes](05-kubernetes-configuration-files.md)
