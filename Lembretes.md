

## sha3-base58

Novos requisitos para [sha3-base58.pl](https://github.com/CidadeAmarela/transcri-lex/blob/master/_src/sha3-base58.pl):

* Criar ou atualizar direto o arquivo [_fonte.csv](https://github.com/CidadeAmarela/transcri-lex/blob/master/BR/Federal/Lei/_originais/_fonte.csv), onde os dados de proveniência (URL e URN LEX da autoridade da URL) são preenchidos manualmente, mas os nomes de arquivo e hashes são automáticos. 

* Na atualização se ambos, hash e nome não aparecerem na pasta, a linha de registro é deletada. Se o hash existe (prioridade é o hash), atualiza o nome de arquivo, se o nome existe, atualiza o hash. Demais dados ficam intactos.
