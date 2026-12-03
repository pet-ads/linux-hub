# Tutorial — Instalando VirtualBox e Ubuntu

## Por que utilizar o VirtualBox?

O VirtualBox é um programa que permite criar máquinas virtuais, ou seja, computadores simulados que funcionam dentro do nosso próprio computador.

Vamos utilizá-lo para instalar o Ubuntu dentro do Windows, sem precisar substituir ou alterar o sistema operacional principal.

Assim, teremos um ambiente Linux separado para praticar os comandos estudados, testar configurações e aprender sem comprometer o Windows.

## 1. Baixar e instalar o VirtualBox

1. Acesse o site: https://www.virtualbox.org/wiki/Downloads
2. Clique em **Windows hosts** para baixar.
3. Abra o instalador e siga as etapas, mantendo as opções de configuração padrão.
4. Ao finalizar, abra o VirtualBox.

## 2. Baixar o Ubuntu

1. Acesse: https://ubuntu.com/download/desktop
2. Escolha a versão **Ubuntu Desktop LTS**.
3. Clique em Download.
4. Aguarde o download do arquivo `.iso`.

## 3. Criar a máquina virtual

1. Abra o VirtualBox e clique em **Novo (New)**.
2. Dê o nome de `Ubuntu`.
3. Selecione o arquivo ISO que você baixou.
4. Configure os recursos:
   - Memória RAM: 4 GB (se disponível).
   - Processadores: 2 CPUs.
   - Disco virtual: 30 GB.
5. Finalize a criação da máquina virtual.

## 4. Instalar o Ubuntu

1. Selecione a máquina virtual `Ubuntu`.
2. Clique em **Iniciar (Start)**.
3. Na tela inicial, escolha instalar o Ubuntu.
4. Selecione o idioma e configure o teclado.
5. Siga as etapas da instalação.
6. Crie seu usuário e senha (Anote para não ter problema depois, ou use algo simples, pode até por o mesmo nome nos dois).
7. Aguarde a instalação terminar e reinicie a máquina virtual.

## 5. Começando a usar o Linux

Após a instalação:

1. Inicie a máquina virtual pelo VirtualBox.
2. Entre com seu usuário e senha.
3. Pronto! Agora você pode começar a praticar os comandos do seu `Guia_Linux.md`.

## 6. Desligar a máquina virtual

Para desligar o Ubuntu, utilize:

```bash
sudo shutdown now
```

Sempre que quiser utilizar novamente, basta abrir o VirtualBox, selecionar a máquina Ubuntu e clicar em **Iniciar** ou dar 2 cliques com o botão esquerdo nela.

