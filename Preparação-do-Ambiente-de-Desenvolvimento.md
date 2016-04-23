## Preparando as dependências
O **_Cleaner Pool_** possui meios para que a preparação do ambiente de desenvolvimento seja a mais simples e automatizada possível. Para isso, deve-se instalar algumas dependências, listadas a seguir.

1. **Git:** ferramenta de controle de versão.
2. **QEMU:** ferramenta livre de virtualização de máquinas virtuais.
3. **Imagem da VM:** imagem da máquina virtual, já preparada para o desenvolvimento do projeto.

### Git
Para a instalação do Git no sistema Ubuntu utilize a linha de comando:
```
$ sudo apt-get install git
```

### QEMU
Para a instalação do QEMU no sistema Ubuntu utilize a linha de comando:
```
$ sudo apt-get install qemu-system
```

### Imagem da VM
Para fazer o *download* da VM no sistema Ubuntu utilize a linha de comando:
```
$ wget [endereço onde está localizada a VM]
```

## Iniciando Ambiente de Desenvolvimento
Com as dependências instaladas basta seguir os seguintes passos:

1. Clone o repositório: `$ git clone git@github.com:CleanPoolRobot/cleaner-pool.git`.
2. Coloque a imagem da VM dentro do diretório do repositório.
3. Execute o comando: `$ ./runme`.

Pronto!
Uma nova janela será aberta. Minimize essa janela e aguarde o terminal solicitar o *login* e senha da VM. Ao colocar as informações solicitadas você já estará pronto para iniciar o desenvolvimento.