# Criar as máquinas do cluster

O Kubernetes precisa de um conjunto de máquinas: uma para o control plane e outras para os worker nodes, onde os contêineres rodam de fato. Neste laboratório, você prepara as máquinas do cluster.

## A lista de máquinas

O tutorial usa um arquivo de texto como uma pequena base de dados das máquinas. Ele guarda os dados de cada máquina que serão usados na configuração do control plane e dos worker nodes. Cada linha é uma máquina, neste formato:

```text
IPV4_ADDRESS FQDN HOSTNAME POD_SUBNET
```

As colunas são o endereço IP da máquina (`IPV4_ADDRESS`), o nome de domínio completo (`FQDN`), o nome da máquina (`HOSTNAME`) e a sub-rede dos pods (`POD_SUBNET`). O Kubernetes dá um endereço IP para cada `pod`, e o `POD_SUBNET` é a faixa de IPs, exclusiva de cada máquina, de onde saem esses endereços.

Veja um exemplo parecido com o usado na criação do tutorial. Os endereços IP foram escondidos. Suas máquinas podem ter qualquer IP, desde que todas se alcancem entre si e sejam alcançadas pelo `jumpbox`.

```bash
cat machines.txt
```

```text
XXX.XXX.XXX.XXX server.kubernetes.local server
XXX.XXX.XXX.XXX node-0.kubernetes.local node-0 10.200.0.0/24
XXX.XXX.XXX.XXX node-1.kubernetes.local node-1 10.200.1.0/24
```

Agora é a sua vez. Crie um arquivo `machines.txt` com os dados das três máquinas do seu cluster, seguindo o exemplo acima.

## Configurar o acesso por SSH

Você vai configurar as máquinas do cluster por SSH. Confira se consegue entrar como `root` por SSH em cada máquina da lista. Talvez precise liberar esse acesso em cada uma, mudando o arquivo sshd_config e reiniciando o servidor SSH.

### Liberar o acesso do root por SSH

Se o acesso do `root` por SSH já funciona em todas as máquinas, pule esta seção.

Uma instalação nova do `debian` bloqueia o SSH do usuário `root`. É uma proteção: o `root` tem controle total em sistemas parecidos com o Unix. Com uma senha fraca numa máquina ligada à internet, é questão de tempo até a máquina ser de outra pessoa. Aqui, vamos liberar o `root` por SSH só para simplificar os passos do tutorial. Segurança é sempre uma troca, e neste caso escolhemos a praticidade. Entre em cada máquina por SSH com o seu usuário e troque para o `root` com o `su`:

```bash
su - root
```

No arquivo de configuração do servidor SSH, `/etc/ssh/sshd_config`, mude a opção `PermitRootLogin` para `yes`:

```bash
sed -i \
  's/^#*PermitRootLogin.*/PermitRootLogin yes/' \
  /etc/ssh/sshd_config
```

Reinicie o servidor SSH (`sshd`) para ele ler a configuração nova:

```bash
systemctl restart sshd
```

### Criar e distribuir as chaves SSH

Nesta seção, você cria um par de chaves SSH e copia para as máquinas `server`, `node-0` e `node-1`. É com essas chaves que você roda comandos nelas durante o tutorial. Rode os comandos abaixo no `jumpbox`.

Crie uma chave SSH nova:

```bash
ssh-keygen
```

```text
Generating public/private rsa key pair.
Enter file in which to save the key (/root/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /root/.ssh/id_rsa
Your public key has been saved in /root/.ssh/id_rsa.pub
```

Copie a chave pública para cada máquina:

```bash
while read IP FQDN HOST SUBNET; do
  ssh-copy-id root@${IP}
done < machines.txt
```

Com as chaves copiadas, confira se o acesso por chave funciona:

```bash
while read IP FQDN HOST SUBNET; do
  ssh -n root@${IP} hostname
done < machines.txt
```

```text
server
node-0
node-1
```

## Nomes das máquinas

Nesta seção, você dá nome às máquinas `server`, `node-0` e `node-1`. O `jumpbox` usa esse nome para rodar comandos em cada uma. O nome também pesa dentro do cluster: os clientes do Kubernetes falam com o API server pelo nome `server`, não pelo IP. E os worker nodes, `node-0` e `node-1`, usam o próprio nome quando se registram no cluster.

Para configurar o nome de cada máquina, rode os comandos abaixo no `jumpbox`.

Defina o nome de cada máquina listada no `machines.txt`:

```bash
while read IP FQDN HOST SUBNET; do
    CMD="sed -i 's/^127.0.1.1.*/127.0.1.1\t${FQDN} ${HOST}/' /etc/hosts"
    ssh -n root@${IP} "$CMD"
    ssh -n root@${IP} hostnamectl set-hostname ${HOST}
    ssh -n root@${IP} systemctl restart systemd-hostnamed
done < machines.txt
```

Confira o nome em cada máquina:

```bash
while read IP FQDN HOST SUBNET; do
  ssh -n root@${IP} hostname --fqdn
done < machines.txt
```

```text
server.kubernetes.local
node-0.kubernetes.local
node-1.kubernetes.local
```

## Tabela de nomes

Nesta seção, você cria um arquivo `hosts` e acrescenta o conteúdo dele ao `/etc/hosts` do `jumpbox` e das três máquinas do cluster. Assim cada máquina pode ser alcançada pelo nome, como `server`, `node-0` ou `node-1`.

Crie o arquivo `hosts` com um cabeçalho que identifica as máquinas:

```bash
echo "" > hosts
echo "# Kubernetes The Hard Way" >> hosts
```

Gere uma linha para cada máquina do `machines.txt` e acrescente ao arquivo `hosts`:

```bash
while read IP FQDN HOST SUBNET; do
    ENTRY="${IP} ${FQDN} ${HOST}"
    echo $ENTRY >> hosts
done < machines.txt
```

Confira as linhas do arquivo `hosts`:

```bash
cat hosts
```

```text

# Kubernetes The Hard Way
XXX.XXX.XXX.XXX server.kubernetes.local server
XXX.XXX.XXX.XXX node-0.kubernetes.local node-0
XXX.XXX.XXX.XXX node-1.kubernetes.local node-1
```

## Acrescentar as linhas no `/etc/hosts` do jumpbox

Nesta seção, você acrescenta as linhas do arquivo `hosts` ao `/etc/hosts` do `jumpbox`.

Acrescente as linhas do `hosts` ao `/etc/hosts`:

```bash
cat hosts >> /etc/hosts
```

Confira se o `/etc/hosts` mudou:

```bash
cat /etc/hosts
```

```text
127.0.0.1       localhost
127.0.1.1       jumpbox

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters

# Kubernetes The Hard Way
XXX.XXX.XXX.XXX server.kubernetes.local server
XXX.XXX.XXX.XXX node-0.kubernetes.local node-0
XXX.XXX.XXX.XXX node-1.kubernetes.local node-1
```

Agora você já entra por SSH em cada máquina do `machines.txt` usando o nome dela.

```bash
for host in server node-0 node-1
   do ssh root@${host} hostname
done
```

```text
server
node-0
node-1
```

## Acrescentar as linhas no `/etc/hosts` das outras máquinas

Nesta seção, você acrescenta as linhas do `hosts` ao `/etc/hosts` de cada máquina do `machines.txt`.

Copie o arquivo `hosts` para cada máquina e acrescente o conteúdo ao `/etc/hosts`:

```bash
while read IP FQDN HOST SUBNET; do
  scp hosts root@${HOST}:~/
  ssh -n \
    root@${HOST} "cat hosts >> /etc/hosts"
done < machines.txt
```

Pronto. Do `jumpbox` ou de qualquer uma das três máquinas do cluster, você já pode usar o nome em vez do IP, como `server`, `node-0` ou `node-1`.

Próximo: [Criar a CA e gerar os certificados TLS](04-certificate-authority.md)
