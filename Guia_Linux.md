# Linux — Guia de estudos e anotações

> **Meu material de consulta:**  Este material reúne os conceitos e comandos essenciais para começar a trabalhar com o terminal Linux e serve como referência para consultas e prática.


---

## Sumário

1. [Conhecendo o Linux](#1-conhecendo-o-linux)
2. [Terminal, Shell e linha de comando](#2-terminal-shell-e-linha-de-comando)
3. [Sistema de arquivos e navegação](#3-sistema-de-arquivos-e-navegação)
4. [Comandos para manipular arquivos e diretórios](#4-comandos-para-manipular-arquivos-e-diretórios)
5. [Leitura e pesquisa de arquivos](#5-leitura-e-pesquisa-de-arquivos)
6. [Ajuda, manuais e opções dos comandos](#6-ajuda-manuais-e-opções-dos-comandos)
7. [Usuários, grupos e permissões](#7-usuários-grupos-e-permissões)
8. [Programas, processos e variáveis de ambiente](#8-programas-processos-e-variáveis-de-ambiente)
9. [Entrada, saída e redirecionamento](#9-entrada-saída-e-redirecionamento)
10. [Informações do computador e do sistema](#10-informações-do-computador-e-do-sistema)
11. [Comandos básicos de rede](#11-comandos-básicos-de-rede)
12. [Armazenamento e espaço em disco](#12-armazenamento-e-espaço-em-disco)
13. [Gerenciamento de pacotes](#13-gerenciamento-de-pacotes)
14. [Scripts e automação com Shell](#14-scripts-e-automação-com-shell)
15. [Tabela de consulta rápida](#15-tabela-de-consulta-rápida)
16. [Cuidados e boas práticas](#16-cuidados-e-boas-práticas)

---

# 1. Conhecendo o Linux

## 1.1 O que é Linux?

Linux é um sistema baseado em um kernel (núcleo) que permite a comunicação entre os programas e o hardware do computador.

Neste material, o foco será aprender a utilizar o Linux por meio do terminal, conhecendo comandos para navegar entre pastas, manipular arquivos, consultar informações do sistema e executar tarefas.

## 1.2 Distribuições Linux

Existem diferentes distribuições Linux, como Ubuntu, Debian e Fedora. Elas possuem ferramentas e configurações próprias, mas compartilham muitos comandos básicos de terminal.

# 2. Terminal, Shell e linha de comando

## 2.1 GUI e CLI

Existem duas formas comuns de interagir com o computador:

- **GUI (Graphical User Interface):** interface gráfica, com janelas, botões, menus e ícones.
- **CLI (Command Line Interface):** interface de linha de comando, em que digitamos comandos para realizar operações.

## 2.2 Terminal e Shell

- **Terminal:** ambiente onde digitamos comandos e visualizamos os resultados.
- **Shell:** programa que interpreta os comandos digitados e solicita sua execução.

Um dos Shells mais utilizados no Linux é o **Bash**.

## 2.3 Executando comandos

Os comandos são digitados no terminal e executados pelo Shell.

Exemplo:

```bash
echo "Olá, mundo!"
```

O comando `echo` exibe o texto informado no terminal.

## 2.4 Atalhos úteis do terminal

| Atalho | Função |
|---|---|
| `Ctrl + L` | Limpa a tela visível do terminal. |
| `Ctrl + C` | Envia uma interrupção para tentar parar o comando/programa em execução. |
| `Tab` | Completa automaticamente nomes de arquivos, pastas e comandos quando possível. |
| `Seta para cima` | Recupera comandos digitados anteriormente. |

Também existe o comando `clear`, que limpa a tela:

```bash
clear
```

**Observação:** `Ctrl + L` e `clear` limpam a visualização da tela; não apagam o histórico de comandos.

---

# 3. Sistema de arquivos e navegação

## 3.1 Como os diretórios são organizados?

No Linux, os arquivos e diretórios são organizados em uma estrutura hierárquica, como uma árvore. O ponto inicial dessa estrutura é a raiz, representada por `/`.

Alguns diretórios importantes:

| Diretório | Para que serve |
|---|---|
| `/` | Raiz do sistema de arquivos. |
| `/home` | Guarda os diretórios pessoais dos usuários. |
| `/root` | Diretório pessoal do usuário administrador `root`. |
| `/etc` | Arquivos de configuração do sistema e de serviços. |
| `/bin` | Comandos essenciais do sistema. |
| `/var` | Dados variáveis, como arquivos de log. |
| `/tmp` | Arquivos temporários. |
| `/usr` | Aplicativos, bibliotecas e outros recursos do sistema. |
| `/dev` | Arquivos que representam dispositivos de hardware, como discos, teclados e terminais. |
| `/media` | Ponto de montagem de mídias removíveis, como pendrives e CDs. |
| `/mnt` | Diretório utilizado para montar temporariamente sistemas de arquivos e dispositivos. |

É importante ter cuidado ao alterar arquivos em diretórios do sistema, pois eles podem ser necessários para o funcionamento do Linux.

## 3.2 Símbolos importantes nos caminhos

| Símbolo | Significado |
|---|---|
| `/` | Diretório raiz. |
| `~` | Diretório pessoal do usuário atual (`home`). |
| `.` | Diretório atual. |
| `..` | Diretório imediatamente acima (diretório pai). |

Exemplos:

```bash
cd ~       # vai para o diretório pessoal
cd ..      # sobe um nível
cd .       # permanece no diretório atual
cd /       # vai para a raiz
```

## 3.3 Comandos de navegação

### `pwd` — mostrar o diretório atual

Exibe o caminho completo do diretório em que estamos.

```bash
pwd
```

### `ls` — listar arquivos e diretórios

Mostra o conteúdo do diretório atual ou de um caminho informado.

```bash
ls
ls /home
```

Opções úteis:

```bash
ls -a      # inclui arquivos ocultos
ls -l      # exibe detalhes, como permissões, proprietário e tamanho
ls -la     # combina listagem detalhada e arquivos ocultos
```

Arquivos ocultos geralmente têm nomes iniciados por ponto (`.`).

### `cd` — mudar de diretório

```bash
cd Documentos       # entra em Documentos
cd ..               # volta para o diretório pai
cd ~                # vai para a home
cd /var/log         # acessa um caminho absoluto
```

### `whoami` — identificar o usuário atual

```bash
whoami
```

Mostra o nome do usuário com o qual a sessão está sendo executada.

## 3.4 Entendendo o prompt

O prompt é a linha que aparece antes de digitarmos um comando. Ele pode mostrar informações como usuário, computador e diretório atual.

Em muitos ambientes:

- `$` indica uma sessão de usuário comum.
- `#` costuma indicar uma sessão do usuário `root`.
---

# 4. Comandos para manipular arquivos e diretórios

## 4.1 Criar diretórios — `mkdir`

Cria uma nova pasta.

```bash
mkdir projetos
mkdir pasta1 pasta2 pasta3
```

Para criar um diretório com espaços no nome, use aspas:

```bash
mkdir "Curso de Linux"
```

## 4.2 Criar arquivos vazios — `touch`

Cria um arquivo vazio quando ele ainda não existe. Também pode atualizar as datas de acesso e modificação de um arquivo existente.

```bash
touch anotacoes.txt
```

## 4.3 Copiar arquivos — `cp`

Copia um arquivo para outro local.

```bash
cp origem.txt copia.txt
cp anotacoes.txt ~/Documentos/
```

Para copiar diretórios e todo o seu conteúdo, use a opção recursiva `-R`:

```bash
cp -R pasta_original pasta_copia
```

## 4.4 Mover ou renomear — `mv`

O comando `mv` move arquivos e diretórios. Também pode ser utilizado para renomear.

Mover para outra pasta:

```bash
mv anotacoes.txt Documentos/
```

Renomear:

```bash
mv anotacoes.txt linux.txt
```

## 4.5 Remover arquivos e diretórios — `rm` e `rmdir`

Remover um arquivo:

```bash
rm arquivo.txt
```

Remover um diretório vazio:

```bash
rmdir pasta_vazia
```

Remover um diretório e seu conteúdo de forma recursiva:

```bash
rm -r pasta/
```

A opção `-r` percorre o diretório e remove também o que estiver dentro dele.

### Atenção ao `rm -rf`

```bash
rm -rf pasta/
```

- `-r`: remoção recursiva.
- `-f`: força a remoção, sem solicitar algumas confirmações.

Esse comando pode apagar muitos arquivos rapidamente e normalmente não envia os itens para a lixeira. Confira cuidadosamente o caminho antes de executar. Nunca copie comandos de remoção sem entender o que eles fazem.

---

# 5. Leitura e pesquisa de arquivos

## 5.1 `cat` — exibir conteúdo

Mostra o conteúdo de um arquivo de texto, sem abrir de fato o arquivo. É mais indicado para arquivos pequenos.

```bash
cat anotacoes.txt
```

Também pode concatenar arquivos, mas no dia a dia é bastante usado para visualizar conteúdos.

## 5.2 `head` — primeiras linhas

Exibe as primeiras linhas de um arquivo. Por padrão, mostra 10 linhas.

```bash
head arquivo.txt
head -n 5 arquivo.txt
```

## 5.3 `tail` — últimas linhas

Exibe as últimas linhas. Por padrão, mostra 10 linhas.

```bash
tail arquivo.txt
tail -n 5 arquivo.txt
```

É útil para consultar o final de arquivos de log.

## 5.4 `less` — visualizar por páginas

Permite percorrer arquivos grandes sem imprimir todo o conteúdo de uma vez.

```bash
less arquivo.log
```

Dentro do `less`:

- `Espaço`: avança uma página.
- `b`: volta uma página.
- `q`: sai do visualizador.

Para mostrar números de linha:

```bash
less -N arquivo.log
```

## 5.5 `more` — visualizar por páginas

Permite visualizar arquivos grandes uma página por vez, avançando pelo conteúdo.

```bash
more arquivo.log
```

Dentro do `more`:

- `Espaço`: avança uma página.
- `Enter`: avança uma linha.
- `q`: sai do visualizador.

## 5.6 `nano` — editar arquivos pelo terminal

O `nano` é um editor de texto que funciona dentro do terminal.

```bash
nano anotacoes.txt
```

Atalhos comuns dentro do Nano:

| Atalho | Função |
|---|---|
| `Ctrl + O` | Salvar o arquivo (Write Out). |
| `Enter` | Confirmar o nome do arquivo ao salvar. |
| `Ctrl + X` | Sair do editor. |

Ao sair, se houver alterações não salvas, o Nano pergunta se deseja salvar.

## 5.7 `find` — localizar arquivos e diretórios

Procura arquivos e diretórios a partir de um caminho.

```bash
find . -name "anotacoes.txt"
```

- `.` indica que a busca começa no diretório atual.
- `-name` informa o nome ou padrão procurado.

Exemplos:

```bash
find . -name "*.txt"       # procura arquivos com extensão .txt
find ~/Documentos -name "*.pdf" # procura arquivos com extensão.pdf
```

O asterisco `*` funciona como curinga, representando qualquer sequência de caracteres.

## 5.8 `grep` — pesquisar texto

Procura uma palavra ou padrão dentro de arquivos e mostra as linhas correspondentes.

```bash
grep "erro" sistema.log
```

Opções úteis:

```bash
grep -i "erro" sistema.log     # ignora diferença entre maiúsculas e minúsculas
grep -n "erro" sistema.log     # mostra o número das linhas
grep -c "erro" sistema.log     # conta as linhas que correspondem
grep -r "erro" ./logs          # pesquisa recursivamente em um diretório
grep -v "erro" sistema.log     # mostra linhas que não correspondem
```

Também é possível pesquisar em mais de um arquivo:

```bash
grep "falha" arquivo1.txt arquivo2.txt
```

O `grep` é muito útil para procurar informações em arquivos de log.

## 5.9 `wc` — contar linhas, palavras e caracteres

O comando `wc` apresenta contagens de um arquivo ou de uma entrada recebida.

```bash
wc arquivo.txt
wc -l arquivo.txt     # quantidade de linhas
wc -w arquivo.txt     # quantidade de palavras
wc -c arquivo.txt     # quantidade de bytes
```

---

# 6. Ajuda, manuais e opções dos comandos

Nem sempre precisamos decorar todas as opções de um comando. O próprio Linux oferece ferramentas de consulta.

## 6.1 `man` — manual

Abre o manual de um comando:

```bash
man ls
man grep
```

Dentro do manual, pressione `q` para sair.

## 6.2 `--help` — ajuda rápida

Muitos comandos aceitam a opção `--help`, que apresenta um resumo das funcionalidades e opções disponíveis.

```bash
ls --help
curl --help
```

Nem todos os programas oferecem exatamente as mesmas opções de ajuda.

## 6.3 Flags e argumentos

Um comando pode receber opções (flags) e argumentos.

Exemplo:

```bash
ls -la /home
```

- `ls`: comando.
- `-l` e `-a`: opções que alteram o comportamento.
- `/home`: argumento que indica onde listar.

Em muitos comandos, opções curtas usam um hífen (`-`) e opções longas usam dois (`--`). A ordem das opções pode ser flexível, mas a posição dos argumentos pode importar. Sempre consulte o manual quando houver dúvida.

---

# 7. Usuários, grupos e permissões

O Linux permite controlar quem pode acessar arquivos e diretórios e quais operações cada usuário pode realizar.

## 7.1 Usuários e grupos

- **Usuário:** conta utilizada para acessar o sistema.
- **Grupo:** conjunto de usuários que pode compartilhar permissões de acesso.
- **Proprietário:** usuário associado a um arquivo ou diretório.
- **Root:** usuário administrador, com privilégios elevados.

## 7.2 Tipos de permissão

As permissões básicas são:

| Símbolo | Permissão | Significado |
|---|---|---|
| `r` | Read | Ler o arquivo ou listar o conteúdo de um diretório. |
| `w` | Write | Alterar o arquivo ou modificar o conteúdo de um diretório. |
| `x` | Execute | Executar um arquivo ou acessar um diretório. |
| `-` | Sem permissão | A permissão correspondente não foi concedida. |

As permissões são definidas para três categorias:

1. **Usuário (`u`):** proprietário do arquivo.
2. **Grupo (`g`):** grupo associado ao arquivo.
3. **Outros (`o`):** demais usuários.

## 7.3 Visualizar permissões

Use: 

```bash
ls -l
```

Uma linha pode começar assim:

```text
-rwxr-xr--
```

O primeiro caractere indica o tipo de item (por exemplo, `-` para arquivo comum e `d` para diretório). Os nove caracteres seguintes representam as permissões de usuário, grupo e outros, nessa ordem.

No exemplo:

- Proprietário: `rwx` — ler, escrever e executar.
- Grupo: `r-x` — ler e executar.
- Outros: `r--` — somente ler.

## 7.4 Alterar permissões — `chmod`

O comando `chmod` modifica as permissões.

Exemplo para permitir a execução de um script:

```bash
chmod +x script.sh
```

Também é possível definir permissões usando valores numéricos. Os valores básicos são:

- `r` = 4
- `w` = 2
- `x` = 1

Exemplo:

```bash
chmod 755 script.sh
```

Nesse exemplo, o proprietário recebe `rwx` (7), enquanto grupo e outros recebem `r-x` (5). Sendo 7/5 ou qualquer outro valor, a soma dos correspondentes numéricos que estão permitidos.

Mas por que chmod 755? 
No sistema binário:

1 significa que permitido.
0 significa que não está permitido.

Por isso:

7 = 111 = rwx: as três permissões estão permitidas.
5 = 101 = r-x: leitura e execução estão permitidas, mas escrita não.

Observe que cada posição do binário indica se aquela permissão está ativa ou não.

## 7.5 Alterar proprietário — `chown`

O comando `chown` altera o proprietário de um arquivo ou diretório. Normalmente, essa operação exige privilégios administrativos.

```bash
sudo chown usuario arquivo.txt
```

Para alterar também o grupo:

```bash
sudo chown usuario:grupo arquivo.txt
```
### 7.6 `chgrp` — alterar o grupo

O comando `chgrp` altera o grupo proprietário de um arquivo ou diretório.

Exemplo:

```bash
sudo chgrp alunos arquivo.txt
```

Nesse exemplo, o grupo proprietário do arquivo passa a ser `alunos`.

**Diferença:**
- `chown`: altera o proprietário.
- `chgrp`: altera o grupo.

## 7.7 `sudo`

O `sudo` permite executar um comando com privilégios administrativos, conforme as permissões configuradas para o usuário.

```bash
sudo apt update
```

Use `sudo` apenas quando necessário. Um comando executado com privilégios elevados pode modificar partes importantes do sistema.

O arquivo sudoers define quais usuários podem utilizar o sudo e quais comandos estão autorizados a executar. Para editá-lo com segurança, utiliza-se:

sudo visudo

---

# 8. Programas, processos e variáveis de ambiente

## 8.1 Executar programas

Muitos programas podem ser iniciados digitando seu nome no terminal. Também é possível executar scripts e programas passando argumentos.

Exemplo:

```bash
python3 programa.py
```

Para executar um arquivo localizado no diretório atual, normalmente é necessário indicar o caminho:

```bash
./script.sh
```

O prefixo `./` significa “no diretório atual”.

## 8.2 Localizar um programa — `which`

Mostra o caminho do executável encontrado no ambiente atual:

```bash
which python3
which grep
```

## 8.3 Processos

Um processo é um programa em execução. O sistema operacional identifica cada processo por um número chamado **PID (Process ID)**.

### `ps`

Lista processos.

```bash
ps
ps aux
```

A forma `ps aux` é bastante utilizada para visualizar processos de diferentes usuários e obter mais informações sobre eles.

Para filtrar um processo:

```bash
ps aux | grep firefox
```

### `pgrep`

Procura processos pelo nome e retorna seus PIDs:

```bash
pgrep firefox
```

### `top`

Exibe uma visão dinâmica dos processos e do uso de recursos, como CPU e memória.

```bash
top
```

Para sair, normalmente pressione `q`.

### `htop`

Oferece uma visualização interativa dos processos, com informações de CPU, memória e opções de navegação. Pode precisar ser instalado.

```bash
htop
```

### `kill`

Envia um sinal para um processo, normalmente identificado pelo PID:

```bash
kill 1234
```

O comando `kill` não significa necessariamente encerramento imediato: ele envia um sinal ao processo. O comportamento depende do sinal e de como o programa o trata.

### `sleep` — aguardar um tempo

O comando `sleep` faz o terminal aguardar por um período determinado.

```bash
sleep 10
```

Nesse exemplo, o comando aguarda 10 segundos antes de terminar.

### `&` — executar em segundo plano

O símbolo `&` permite executar um comando em segundo plano, sem bloquear o terminal.

```bash
sleep 30 &
```

Nesse exemplo, o comando aguarda 30 segundos em segundo plano, permitindo utilizar o terminal enquanto isso.

## 8.4 Interromper um comando

Durante a execução de um comando no terminal, `Ctrl + C` envia normalmente o sinal de interrupção (`SIGINT`).

É uma forma comum de parar um comando que está demorando ou não está respondendo.

## 8.5 Variáveis de ambiente

Variáveis armazenam informações que podem ser utilizadas pelo Shell e por programas.

Criar uma variável no Bash:

```bash
nome="Laura"
echo "$nome"
```

Para consultar variáveis de ambiente:

```bash
env
```

Para definir uma variável e disponibilizá-la aos programas iniciados a partir daquele Shell:

```bash
export NOME="Laura"
```

Para visualizar o valor de uma variável:

```bash
echo "$NOME"
```

## 8.6 A variável `PATH`

A variável `PATH` contém diretórios nos quais o Shell procura executáveis quando digitamos um comando.

```bash
echo "$PATH"
```

Se um programa estiver em um diretório que não faz parte do `PATH`, pode ser necessário informar o caminho até ele.

## 8.7 Código de saída

Quando um programa termina, ele retorna um código de saída (exit code/status code).

- `0`: geralmente indica sucesso.
- Diferente de `0`: geralmente indica que ocorreu algum erro ou situação diferente do sucesso.

No Bash, `$?` guarda o código de saída do último comando executado:

```bash
ls
echo $?
```

---

# 9. Entrada, saída e redirecionamento

Programas utilizam fluxos padrão para receber dados e apresentar resultados.

## 9.1 Os três fluxos padrão

| Nome | Identificador | Função |
|---|---|---|
| Entrada padrão (`stdin`) | `0` | Dados recebidos pelo programa. |
| Saída padrão (`stdout`) | `1` | Resultado normal do programa. |
| Saída de erro (`stderr`) | `2` | Mensagens de erro e diagnóstico. |

Por padrão, esses fluxos costumam estar ligados ao terminal, mas podem ser redirecionados.

## 9.2 Redirecionar a saída — `>`

O operador `>` envia a saída padrão para um arquivo. Se o arquivo já existir, seu conteúdo será substituído.

```bash
echo "Olá!" > mensagem.txt
```

## 9.3 Acrescentar conteúdo — `>>`

O operador `>>` acrescenta a saída ao final do arquivo, sem substituir o conteúdo anterior.

```bash
echo "Outra linha" >> mensagem.txt
```

## 9.4 Redirecionar erros — `2>`

O operador `2>` envia a saída de erro para um arquivo:

```bash
comando_inexistente 2> erros.log
```

## 9.5 Pipes — `|`

O pipe conecta a saída padrão de um comando à entrada padrão de outro.

Exemplo:

```bash
ps aux | grep firefox
```

Nesse caso, a listagem produzida por `ps aux` é enviada ao `grep`, que filtra as linhas relacionadas ao Firefox.

Outro exemplo:

```bash
cat arquivo.txt | wc -l
```

Conta as linhas recebidas pelo `wc`.

O pipe permite combinar ferramentas pequenas para realizar tarefas mais específicas.

## 9.6 Entrada padrão interativa — `read`

Em scripts Shell, o comando `read` pode aguardar uma informação digitada pelo usuário e armazená-la em uma variável.

```bash
echo "Digite seu nome:"
read nome
echo "Olá, $nome!"
```

---

# 10. Informações do computador e do sistema

O terminal também permite consultar informações sobre o computador, o sistema operacional e seus componentes.

## 10.1 Nome da máquina — `hostname`

Mostra o nome do computador na rede:

```bash
hostname
```

O nome da máquina também é chamado de hostname.

## 10.2 Informações do kernel — `uname`

Mostra informações sobre o sistema.

```bash
uname
uname -r
```

A opção `-r` exibe a versão do kernel Linux em execução.

`dmesg` — mensagens do sistema

Exibe mensagens do kernel Linux, incluindo informações sobre dispositivos e inicialização do sistema.

## 10.3 Informações do processador — `lscpu`

Apresenta informações sobre a CPU, como arquitetura e quantidade de CPUs:

```bash
lscpu
```

## 10.4 Histórico de comandos — `history`

Exibe comandos executados anteriormente na sessão do Shell:

```bash
history
```

É útil para consultar ou relembrar comandos utilizados.

## 10.5 Desligar e reiniciar o computador — `shutdown`

O comando `shutdown` permite desligar ou reiniciar o computador.

Para desligar imediatamente:

```bash
sudo shutdown now
```

Para reiniciar imediatamente:

```bash
sudo shutdown -r now
```

Use esses comandos com cuidado, pois eles encerram a sessão e desligam ou reiniciam o sistema.

---

# 11. Comandos básicos de rede

Os comandos abaixo ajudam a consultar informações de rede e testar conectividade. Eles não substituem ferramentas de configuração ou diagnóstico mais completas.

## 11.1 Consultar o nome e IP — `hostname`

O comando `hostname` mostra o nome da máquina. Em alguns ambientes, a opção `-i` consulta o endereço IP associado ao hostname:

```bash
hostname -i
```

O resultado pode depender da configuração de nomes da máquina e da rede.

## 11.2 Consultar interfaces — `ip`

O comando `ip` permite consultar e administrar informações de rede.

Para listar interfaces e endereços:

```bash
ip a
```

A saída pode mostrar:

- Nome das interfaces de rede.
- Endereços IP.
- Endereços MAC.
- Estado das interfaces.

## 11.3 Filtrar informações de rede com `grep`

É possível combinar o comando `ip` com `grep` para localizar trechos da saída:

```bash
ip a | grep inet
```

Assim, são exibidas as linhas que contêm `inet`.

## 11.4 Testar conectividade — `ping`

O `ping` envia solicitações para um destino e verifica se há resposta.

```bash
ping google.com
```

A saída informa o tempo de resposta e, ao interromper com `Ctrl + C`, apresenta um resumo dos pacotes enviados, recebidos e perdidos.

O `ping` ajuda a verificar conectividade, mas a ausência de resposta não significa necessariamente que o destino esteja fora do ar: firewalls e configurações de rede podem bloquear esse tipo de solicitação.

---

# 12. Armazenamento e espaço em disco

## 12.1 Memória RAM — `free`

Mostra informações sobre o uso da memória.

```bash
free -h
free -m
```

- `-h`: apresenta valores em unidades mais fáceis de ler (formato human-readable).
- `-m`: apresenta os valores em megabytes.

A saída inclui informações de memória e, quando disponível, de swap.

## 12.2 Espaço das partições — `df`

Mostra o espaço utilizado e disponível nos sistemas de arquivos montados.

```bash
df -h
```

A opção `-h` facilita a leitura dos tamanhos.

## 12.3 Dispositivos de bloco — `lsblk`

Apresenta discos, partições e dispositivos de bloco em formato organizado:

```bash
lsblk
```

É útil para visualizar a estrutura de armazenamento do computador.

## 12.4 Uso de disco por diretório — `ncdu`

O `ncdu` permite analisar o espaço ocupado por diretórios e arquivos, ordenando os itens pelo tamanho.

```bash
ncdu
```

É possível informar um caminho para analisar uma pasta específica:

```bash
ncdu ~/Documentos
```

O programa pode não estar instalado por padrão. Atenção: a ferramenta também oferece opções para apagar arquivos. Confira o item selecionado antes de confirmar qualquer exclusão.

---

# 13. Gerenciamento de pacotes

## 13.1 O que é um pacote?

Um pacote reúne arquivos necessários para instalar um programa ou componente no sistema. O gerenciador de pacotes facilita a instalação, atualização e remoção desses programas, além de lidar com dependências.

O gerenciador utilizado depende da distribuição Linux.

## 13.2 `apt`

O `apt` é utilizado em distribuições como Ubuntu e Debian.

Atualizar a lista de pacotes disponíveis:

```bash
sudo apt update
```

Atualizar os pacotes instalados:

```bash
sudo apt upgrade
```

Instalar um programa:

```bash
sudo apt install nome-do-pacote
```

Remover um programa:

```bash
sudo apt remove nome-do-pacote
```

Exemplo:

```bash
sudo apt install htop
```

## 13.3 Outros gerenciadores

Existem outros gerenciadores, dependendo da distribuição, como `dnf` e `pacman`. No macOS, um gerenciador bastante conhecido é o Homebrew (`brew`).

Os comandos e opções não são necessariamente iguais entre eles.

---

# 14. Scripts e automação com Shell

## 14.1 O que é um Shell Script?

Um Shell Script é um arquivo de texto que contém comandos para serem executados em sequência pelo Shell. Ele permite automatizar tarefas repetitivas.

## 14.2 Criar um script

Crie um arquivo:

```bash
touch meu_script.sh
```

Edite com o Nano:

```bash
nano meu_script.sh
```

Exemplo de conteúdo:

```bash
#!/bin/bash

echo "Olá!"
echo "Este é meu primeiro script."
```

A primeira linha é chamada de **shebang**. Ela indica qual interpretador deve executar o arquivo.

## 14.3 Permitir execução

Adicione permissão de execução:

```bash
chmod +x meu_script.sh
```

Execute no diretório atual:

```bash
./meu_script.sh
```

Também é possível chamar o interpretador diretamente:

```bash
bash meu_script.sh
```

## 14.4 Argumentos e entrada

Um script pode receber argumentos na execução:

```bash
bash meu_script.sh Laura
```

No Bash, o primeiro argumento posicional é acessado por `$1`. Para receber uma informação digitada durante a execução, pode-se utilizar `read`, como no exemplo da seção de entrada e saída.

---

# 15. Tabela de consulta rápida

Resumo rápido de tudo que vimos nesse documento 

| Comando / atalho | Para que serve |
|---|---|
| `Ctrl + L` | Limpar a tela visível do terminal. |
| `Ctrl + C` | Interromper um comando em execução. |
| `Tab` | Autocompletar nomes. |
| `echo` | Exibir texto ou valores. |
| `whoami` | Mostrar o usuário atual. |
| `pwd` | Mostrar o diretório atual. |
| `ls` | Listar arquivos e diretórios. |
| `cd` | Mudar de diretório. |
| `mkdir` | Criar diretórios. |
| `touch` | Criar arquivo vazio/atualizar timestamps. |
| `nano` | Editar arquivos no terminal. |
| `cat` | Exibir conteúdo de arquivos. |
| `head` | Mostrar o início de um arquivo. |
| `tail` | Mostrar o final de um arquivo. |
| `less` | Visualizar arquivos por páginas. |
| `more arquivo.log` | Visualiza o conteúdo de um arquivo por páginas, avançando. |
| `cp` | Copiar arquivos e diretórios. |
| `mv` | Mover ou renomear. |
| `rm` | Remover arquivos. |
| `rmdir` | Remover diretórios vazios. |
| `find` | Procurar arquivos e diretórios. |
| `grep` | Pesquisar texto. |
| `wc` | Contar linhas, palavras e bytes. |
| `man` | Abrir o manual de um comando. |
| `history` | Consultar o histórico de comandos. |
| `sudo shutdown now` | Desliga o computador imediatamente. |
| `sudo shutdown -r now` | Reinicia o computador imediatamente. |
| `which` | Localizar o executável de um comando. |
| `env` | Listar variáveis de ambiente. |
| `chmod` | Alterar permissões. |
| `chown` | Alterar proprietário/grupo. |
| `chgrp grupo arquivo` | Altera o grupo proprietário de um arquivo. |
| `sudo` | Executar comando com privilégios administrativos. |
| `ps aux` | Listar processos. |
| `pgrep` | Localizar processos pelo nome. |
| `top` / `htop` | Monitorar processos e recursos. |
| `kill` | Enviar sinal a um processo. |
| `sleep 10` | Aguarda 10 segundos antes de terminar. |
| `comando &` | Executa um comando em segundo plano. |
| `hostname` | Mostrar o nome da máquina. |
| `uname -r` | Mostrar a versão do kernel. |
| `lscpu` | Mostrar informações da CPU. |
| `ip a` | Consultar interfaces e endereços de rede. |
| `ping` | Testar conectividade com um destino. |
| `free -h` | Consultar uso da memória. |
| `df -h` | Consultar espaço dos sistemas de arquivos. |
| `lsblk` | Listar discos e partições. |
| `ncdu` | Analisar uso de espaço por diretório. |
| `apt` | Gerenciar pacotes em Ubuntu/Debian. |

---

# 16. Cuidados e boas práticas

- **Confira onde está antes de alterar arquivos:** use `pwd` e `ls`.
- **Leia o comando antes de executar:** principalmente quando envolver `rm`, `sudo` ou opções recursivas.
- **Use aspas em nomes com espaços:** por exemplo, `cd "Curso de Linux"`.
- **Prefira consultar antes de decorar:** use `man comando` ou `comando --help`.
- **Use `Ctrl + L` para organizar a tela:** isso não apaga arquivos nem o histórico.
- **Tenha cuidado com privilégios administrativos:** `sudo` permite realizar alterações importantes no sistema.
- **Pratique em uma pasta de estudos:** evite testar comandos de remoção em diretórios importantes.
- **Observe a saída dos comandos:** mensagens e códigos de saída ajudam a identificar se a operação funcionou.

## Roteiro de prática

- [ ] Abrir o terminal e identificar o usuário com `whoami`.
- [ ] Verificar o diretório atual com `pwd`.
- [ ] Listar arquivos com `ls -la`.
- [ ] Criar uma pasta de testes com `mkdir`.
- [ ] Entrar nela com `cd`.
- [ ] Criar um arquivo com `touch`.
- [ ] Editar o arquivo com `nano` e visualizar com `cat`.
- [ ] Copiar e renomear o arquivo com `cp` e `mv`.
- [ ] Pesquisar um texto com `grep`.
- [ ] Localizar um arquivo com `find`.
- [ ] Consultar processos com `ps aux`.
- [ ] Verificar memória e disco com `free -h` e `df -h`.
- [ ] Consultar interfaces de rede com `ip a`.
- [ ] Limpar a tela com `Ctrl + L`.

---

**Fim das anotações.**
