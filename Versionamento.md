
## Versionamento Semântico

A criação de softwares necessita em algum momento do versionamento. Com a documentação não é diferente, pois é de suma importância que a cada alteração seja dada uma nova versão para uma melhor gestão das mudanças e para garantir que cada nova versão lançada represente corretamente as mudanças feitas em relação à versão anterior.

### 1. Versionando Documentos

Para versionamento de documentos, faz-se necessário um histório de versão que deve seguir o padrão abaixo:

|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|00/00/00|x.y.z|Inserindo descrição de algum tópico|Fulano|

Em que a definição de cada versão segue a regra:

* Versões de primeiro nível (1.0, 2.0, 3.0 etc) são utilizadas para documentos aprovados pela alta direção, cliente ou alguém que tenha autoridade formal para isso;

* Versões de segundo nível (1.1, 1.2, 1.3 etc) são utilizadas para alterações de maior porte, que alteram a estrutura ou a composição do documento, como a inserção de algum tópico ou alguma mudança maior no mesmo;

* Versões de terceiro nível (1.1.1, 1.1.2., 1.1.3), embora sejam menos comuns, são utilizadas para pequenos ajustes que não alteram a composição do documento, como correções de gramática ou de digitação.

### 2. Versionando Software

O versionamento do software se dá a cada release, quando:

* O software ganha novos recursos;
* Alguns bugs são corrigidos no software;
* Mudanças na API pública acontecem;

O formato do número da versão deve respeitar a seguinte regra:

Para uma versão x.y.z:

* x é a versão principal (ou major version);
* y é a versão secundária (ou minor version);
* z é a versão de remendo (ou patch version).

Em que a versão x só é alterada quando há quebra de API, a y quando novas funcionalidades são incluídas e a z quando ***bugs*** são resolvidos.

### Referências

1. https://fjorgemota.com/versionamento-semantico-ou-como-versionar-software/
2. https://semver.org/
3. https://www.elirodrigues.com/2016/02/12/como-controlar-mudancas-em-documentos/

