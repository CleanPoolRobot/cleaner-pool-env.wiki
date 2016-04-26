## Preparando o Ambiente
Uma observação importante é que esse roteiro é para sistemas *Debian like*.

Para fazer uso do ambiente de desenvolvimento é necessário clonar o repositório em sua máquina, no diretório de sua preferência. Com o comando:
```
$ git clone git@github.com:CleanPoolRobot/cleaner-pool-env.git
```

Assim, você terá o suporte de *scripts* que permitirão facilidade na instalação e execução do ambiente de desenvolvimento.

## Instalando Ambiente de Desenvolvimento
Dentro do diretório do repositório, executo o comando:
```
$ ./scripts/install-env.sh
```

Assim, uma série de dependências serão instaladas em sua máquina para que se possa executar o ambiente de desenvolvimento. Essas dependências são listadas abaixo:
```
   1. Zip
   2. Unzip
   3. Raspbian-wheezy
   4. QEMU
   5. Kernel-rpi
```

Caso algum *script* não execute, provavelmente é porque ele não possui permissão de execução em sua máquina. Para resolver, escreva o seguinte comando no terminal:
```
$ sudo chmod +x scripts/[nome do script]
```

## Iniciando Ambiente de Desenvolvimento
Ao término da execução do *script* de instalação das dependências poder-se-á iniciar o ambiente de desenvolvimento com o comando:
```
$ ./scripts/runme.sh
```

Pronto!
Uma nova janela será aberta. Essa janela é a do próprio QEMU. Minimize-a e aguarde o terminal solicitar o *login* e senha da VM.
```
login: pi
senha: raspberry
```
Ao colocar as informações solicitadas você já estará pronto para iniciar o desenvolvimento.

## Ferramentas para o Desenvolvimento
Todas as ferramentas utilizadas para o desenvolvimento já estão instaladas na VM. Não há necessidade de instalar qualquer outra dependência em sua própria máquina. Tudo que é necessário já está contido na VM.

## Adquirindo o Repositório de Desenvolvimento
Os passos anteriores foram para a execução do ambiente de desenvolvimento. Agora, para como obter o repositório de desenvolvimento será explicado.

Tendo a VM em sua máquina e ela já em execução, siga os passos:

1. Entrar na pasta nomeada Git, assim: `$ cd Git`.
2. Executar o comando: 
```
$ git clone https://github.com/CleanPoolRobot/cleaner-pool-src.git
```
3. Pronto!

Aproveite!

=)