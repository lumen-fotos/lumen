# Lumen

**Anos de fotos, organizados no seu computador.** Tudo no seu computador · sem conta · grátis.

O Lumen junta as fotos parecidas, sugere a melhor de cada grupo, aponta as tremidas e de olhos fechados e tira da
frente prints e documentos. Você revisa, decide e exporta. Nada vai para a nuvem.

**[Baixar o Lumen](https://lumen-fotos.github.io/)** · [Todas as versões](https://github.com/lumen-fotos/lumen/releases)

[![O Lumen organizando 15 fotos de exemplo](https://lumen-fotos.github.io/demo.jpg)](https://lumen-fotos.github.io/)

## Como funciona

1. **Escolha as pastas:** as suas pastas, um Google Takeout ou um HD externo. Os originais ficam como estão.
2. **Revise os grupos:** as parecidas lado a lado, a melhor já marcada e as ruins apontadas. Você só confirma ou
   troca.
3. **Exporte as escolhidas:** uma pasta pronta para o Google Fotos. Os descartes ficam na lixeira do app até você
   esvaziá-la; de lá vão para a do sistema.

## O que ele faz

- **Organiza por mês:** monta uma biblioteca por mês com as suas pastas, sem mexer nos originais e sem ocupar
  espaço a mais no mesmo disco.
- **Junta as parecidas:** as várias fotos da mesma cena ficam num grupo só, lado a lado, para comparar.
- **Escolhe as melhores ★:** pela nitidez, pela qualidade e por todos sorrindo, olhando para a câmera e de olhos
  abertos. Você troca com uma tecla.
- **Aponta as ruins:** tremidas, escuras, estouradas ou de olhos fechados ganham uma marca e um filtro para
  revisar de uma vez.
- **Tira da frente o que não é lembrança:** prints, documentos, comida, ingressos e placas ficam numa triagem à
  parte.
- **Exporta para o Google Fotos:** copia as fotos para uma pasta, menos as que você mandou para a lixeira, na ordem
  certa e com a data e o local que faltavam.

## Privacidade

A análise roda na sua máquina, e na placa de vídeo, se houver.

- **Sem nuvem e sem conta:** nenhuma foto é enviada para lugar nenhum.
- **Nada é apagado sem você pedir:** a lixeira do app vai para a do sistema, de onde dá para restaurar.
- **O que você decidiu fica:** ao processar fotos novas, os grupos que você revisou não mudam.
- **Internet só para o essencial:** para baixar os modelos de análise na primeira vez e ver se há versão nova.

## Instalar

Requisitos: Linux de 64 bits, de 2023 em diante (Ubuntu 23.04, Debian 12, Mint 22 ou mais novos), ou Windows 10
ou 11 de 64 bits.

Baixe o arquivo da [versão mais recente](https://github.com/lumen-fotos/lumen/releases/latest).

**Ubuntu, Debian, Mint (.deb):** abra o arquivo na central de programas ou, no terminal, na pasta dele:

```sh
sudo apt install ./lumen_*_amd64.deb
```

**Outras distribuições (AppImage):** permita a execução do arquivo e abra:

```sh
chmod +x lumen_*_amd64.AppImage
./lumen_*_amd64.AppImage
```

**Windows (.exe):** abra o arquivo baixado. O Lumen instala só para o seu usuário, sem pedir senha de
administrador. Se aparecer "O Windows protegeu o computador", clique em **Mais informações** e depois em
**Executar assim mesmo**: o aviso aparece em programas novos que ainda não têm a assinatura paga da Microsoft.

Na primeira vez, o app baixa os modelos de análise: cerca de 1,2 GB, e mais 1,5 GB com placa NVIDIA. Se a conexão
cair, continua de onde parou. As versões novas aparecem sozinhas ao abrir o app, e ele pergunta antes de
atualizar.

## O que há neste repositório

Este repositório guarda a página de download e as versões publicadas do app. O código do app fica em outro
repositório.

- **Versões `vX.Y.Z`:** os instaladores (`.deb`, AppImage e o `.exe` do Windows), com as assinaturas (`.sig`) que o app confere antes
  de se atualizar.
- **Versões `modelos-*`:** os modelos de análise. O app baixa e confere sozinho na primeira vez que abre; não é
  preciso baixá-los à mão.
- **Versão `atualizacao`:** o aviso de versão nova que o app consulta ao abrir.

## Problemas e sugestões

Abra uma [issue](https://github.com/lumen-fotos/lumen/issues). Não anexe fotos pessoais: uma descrição do que
aconteceu e a versão do app bastam.
