# Guia rápido: como atualizar o site

O site inteiro está em dois arquivos:

* **index.html**: os textos (é o que você vai mexer quase sempre).
* **estilo.css**: cores e aparência (só se quiser mudar o visual).

Abra o `index.html` no Bloco de Notas ou no VS Code. Cada parte do site tem um aviso em letras maiúsculas (SERVIÇOS, EXPERIÊNCIA EM OBRAS, PROJETOS...) para você achar onde mexer.

Depois de qualquer mudança, salve o arquivo e dê dois cliques no `index.html` para ver o resultado no navegador antes de publicar.

---

## 1. Trocar um texto

Procure o texto que quer mudar (Ctrl+F) e escreva o novo no lugar. Mexa só no texto que fica **entre** os sinais `>` e `<`.

Exemplo:

```
<h3>Orçamento de obra</h3>
```

vira

```
<h3>Orçamento de obra e reforma</h3>
```

Regra de ouro: não apague os sinais `< >` nem o que está dentro deles.

## 2. Colocar o número do CREA (depois de 18/12/2026)

No começo do `index.html` existe esta linha:

```
<div id="config" data-crea="" hidden></div>
```

Escreva o número entre as aspas:

```
<div id="config" data-crea="CREA-CE 000000" hidden></div>
```

Só isso. O número aparece sozinho no topo, na formação e no rodapé, e o selo dos serviços muda de "Disponível após o registro no CREA" para "Disponível" (em verde).

Depois, na parte FORMAÇÃO, troque "Em andamento" pelo ano do registro.

## 3. Colocar uma foto

1. Diminua a foto antes (até uns 1600 pixels de largura, menos de 500 KB). O site do Squoosh (squoosh.app) faz isso de graça.
2. Use nome sem espaço e sem acento, por exemplo `obra-condominio-1.jpg`.
3. Coloque o arquivo na pasta **imagens**.
4. No `index.html`, troque o espaço marcado:

```
<div class="espaco-foto" role="img" aria-label="Espaço reservado para fotos da obra"><span>[fotos das obras]</span></div>
```

por:

```
<img class="foto-cartao" src="imagens/obra-condominio-1.jpg" alt="Execução da estrutura do condomínio">
```

O texto do `alt` descreve a foto (ajuda quem usa leitor de tela e o Google).

**Foto profissional:** chame o arquivo de `foto-perfil.jpg`, coloque na pasta imagens e troque o bloco `espaco-foto espaco-perfil` por:

```
<img class="foto-perfil" src="imagens/foto-perfil.jpg" alt="Foto de Jefferson Oliveira, engenheiro civil">
```

**Obra com várias fotos:** o primeiro bloco da parte EXPERIÊNCIA EM OBRAS (área de lazer) mostra uma grade de fotos. Cada foto é um bloco `<figure>`, com a foto (`img`) e a legenda (`figcaption`). Para mais uma foto, copie um `<figure>...</figure>` inteiro e troque o nome do arquivo e a legenda. Para trocar uma foto, basta pôr o arquivo novo na pasta imagens com o mesmo nome (por exemplo `obra-lazer-01.jpg`).

Use só fotos suas, tiradas por você ou com autorização. Cuidado para não aparecer placa, logo ou nome de empresa na foto.

## 4. Acrescentar uma obra, um projeto ou um serviço

Funciona como copiar e colar um bloco de alvenaria pronto:

1. Ache um bloco igual ao que quer criar. Ele começa com `<article class="cartao ...">` e termina com `</article>`.
2. Copie o bloco inteiro, do `<article` até o `</article>`.
3. Cole logo abaixo do último bloco da mesma parte.
4. Troque os textos (tipo, título e descrição) e a foto.

Exemplo de obra nova:

```
<article class="cartao obra">
  <div class="espaco-foto" role="img" aria-label="Espaço reservado para fotos da obra"><span>[fotos das obras]</span></div>
  <p class="tipo">Reforma</p>
  <h3>Reforma de apartamento</h3>
  <p>Acompanhamento da reforma completa de um apartamento.</p>
</article>
```

O site arruma a posição dos blocos sozinho, no computador e no celular.

Curso novo na formação: copie um bloco `<div class="item-tempo">` da parte FORMAÇÃO.

## 5. Publicar a mudança

Depois de salvar, envie para o GitHub (pelo GitHub Desktop: escreva um resumo da mudança, clique em **Commit** e depois em **Push**; ou peça ao Claude). Em 1 ou 2 minutos o site no ar é atualizado.

## Lembretes do que não pode ir para o site

* Nome de empresa, empreendimento ou logo de terceiros.
* Endereço de casa (só "Fortaleza, CE").
* Preços (use "peça um orçamento").
* Experiência, números ou depoimentos que não sejam reais.
* Fotos de banco de imagem.
