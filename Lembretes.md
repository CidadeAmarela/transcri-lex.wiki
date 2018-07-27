
## do HTML pro EPUB
A receita basica é simples, esta em https://stackoverflow.com/a/4404159/287948
* em PHP parece mais atualizado https://github.com/Grandt/PHPePub
* https://github.com/setanta/ebookmaker
* revisar http://www.jedisaber.com/eBooks/Introduction.shtml
* http://www.jedisaber.com/eBooks/Introduction.shtml

## sha3-base58

Novos requisitos para [sha3-base58.pl](https://github.com/CidadeAmarela/transcri-lex/blob/master/_src/sha3-base58.pl). 

Controle em pasta `_originais`:

* Criar ou atualizar direto o arquivo [_fonte.csv](https://github.com/CidadeAmarela/transcri-lex/blob/master/BR/Federal/Lei/_originais/_fonte.csv), onde os dados de proveniência (URL e URN LEX da autoridade da URL) são preenchidos manualmente, mas os nomes de arquivo e hashes são automáticos. 

* Na atualização se ambos, hash e nome não aparecerem na pasta, a linha de registro é deletada. Se o hash existe (prioridade é o hash), atualiza o nome de arquivo, se o nome existe, atualiza o hash. Demais dados ficam intactos.

Controle em pasta usual: basta o arquivo `_sha3-256sum.b58btc.txt`, visto que metadados são parte integrante de do formato *html-lex*.

## Large files

Qualquer git comum pode incorporar *large files* (lfs) com dois comandos:

 1. `git lfs track "*.pdf"`
 2. `git add .gitattributes`
 3. `git push`  # nem precisa de commit

Mais detalhes em [git-lfs.github](https://git-lfs.github.com).





