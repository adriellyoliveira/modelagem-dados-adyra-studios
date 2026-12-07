# B-SIDE — Modelagem de Dados

## 1. Fundamentação Teórica e Normalização

### Integrante: Yasmin Emiliano Alves

## 1.1. Fundamentação teórica

### 1.1.1. Modelos conceitual, lógico e físico

**Modelo conceitual:** representa de uma maneira geral, as informacões necessária para funcinamento do banco, sem se preocupar com os detalhes técnicos de implementação.

**Modelo lógico:** vai organizar os dados em uma estrutura que pode ser representada por tabelas, atributos, chaves primárias e estrangeiras. Aqui é definido as regras para relacionar e organizar as informações.

**Modelo físico:** etapa final da estruturação, aqui à implementação da estrutura de dados em um Sistema Gerenciador de Banco de Dados (SGBD), como o MySQL. Nessa etapa, são definidos os tipos de dados, as restrições e os comandos SQL utilizados para criar e configurar as tabelas.

No projeto B-SIDE, o modelo físico foi desenvolvido em MySQL, com tabelas destinadas ao armazenamento das informações dos usuários, das photocards, das coleções e dos recursos de gamificação. Essa estrutura permite armazenar os dados e estabelecer relações entre as informações utilizadas pelo sistema.

### 1.1.2. Chaves primárias e estrangeiras

As chaves são utilizadas para identificar registros e estabelecer relações entre tabelas no banco de dados.

A chave primária (PK — Primary Key) é responsável por identificar cada registro de maneira única dentro de uma tabela. Ela não deve apresentar valores duplicados e não pode ser nula.

A chave estrangeira (FK — Foreign Key) é um campo que referencia uma chave de outra tabela, permitindo relacionar informações e contribuir para a integridade dos dados.

No B-SIDE, a tabela `users` possui o campo `id` como chave primária. Já a tabela `photocards` possui o campo `collection_id`, que referencia a tabela `collections`, e o campo `member_id`, que referencia a tabela `members`.

Além disso, a tabela `user_photocards` utiliza uma chave primária composta por `user_id` e `photocard_id`, permitindo identificar cada associação entre um usuário e uma photocard.

Dentro do banco de dados, as chaves estrangeiras mantêm uma relação entre as tabelas, ajudando a referenciar registros de outras tabelas e garantindo a integridade dos dados. Elas permitem que as informações sejam conectadas de maneira organizada, evitando referências a registros inexistentes. No B-SIDE, por exemplo, a tabela `photocards` utiliza as chaves estrangeiras `collection_id` e `member_id` para se relacionar com as tabelas `collections` e `members`, respectivamente.

### 1.1.3. Relacionamentos e cardinalidade

Os relacionamentos representam as associações entre informações armazenadas no banco de dados. A cardinalidade determina quantas ocorrências podem estar relacionadas entre duas tabelas.

As principais cardinalidades são:

- **Um para um (1:1):** um registro de uma tabela está associado a, no máximo, um registro de outra tabela.
- **Um para muitos (1):** um registro de uma tabela pode estar associado a vários registros de outra tabela.
- **Muitos para muitos (N):** vários registros de uma tabela podem estar associados a vários registros de outra tabela. Esse tipo de relacionamento normalmente utiliza uma tabela intermediária.

No B-SIDE, um artista pode estar associado a vários integrantes, caracterizando uma relação de um para muitos. Já usuários e photocards possuem uma relação de muitos para muitos, pois um usuário pode possuir várias cartas e uma mesma carta pode fazer parte da coleção de diferentes usuários.

```text
artista <-> integrantes

usuàrios <-> photocards

Essa associação é armazenada na tabela user_photocards.
```

## 1.2. Normalização do banco de dados

A normalização acontece de forma progressiva, assim só sendo possível atingir a segunda forma normal estando na primeira forma normal antes.

Essa etapa impede que tenha informações redundantes, repetidas.

### 1.2.1. Primeira Forma Normal (1FN)

*A Primeira Forma Normal determina que cada campo deve armazenar um único valor, sem listas de informações ou grupos repetidos dentro de uma mesma célula.*

Por exemplo, uma tabela que armazena todas as photocards de um usuário em um único campo, como “Lisa, Jennie e Rosé”, não atende à 1FN. Para corrigir essa estrutura, cada associação entre usuário e photocard deve ser registrada individualmente.

No B-SIDE, a tabela `user_photocards` segue essa organização, pois cada registro contém um `user_id`, um `photocard_id` e a respectiva quantidade de cartas.

### 1.2.2. Segunda Forma Normal (2FN)

*A Segunda Forma Normal determina que a tabela deve estar na 1FN e que todos os atributos que não fazem parte da chave devem depender da chave primária completa, sem depender apenas de uma parte dela.*

> Essa regra é especialmente importante em tabelas que utilizam chaves primárias compostas.

No B-SIDE, a tabela `user_photocards` possui uma chave primária composta pelos campos `user_id` e `photocard_id`. A quantidade armazenada nessa tabela depende da combinação entre o usuário e a photocard, pois diferentes usuários podem possuir quantidades distintas da mesma carta.

Caso o nome do usuário fosse armazenado nessa mesma tabela, ele dependeria apenas do identificador do usuário. Por isso, essa informação permanece na tabela `users`, evitando uma dependência parcial.

### 1.2.3. Terceira Forma Normal (3FN)

*A Terceira Forma Normal determina que a tabela deve estar na 2FN e não apresentar dependências transitivas entre atributos que não fazem parte da chave.*

Isso significa que informações que dependem de outro atributo não-chave devem ser organizadas de maneira adequada, evitando repetições desnecessárias.

No B-SIDE, os dados dos artistas são armazenados na tabela `artists`, enquanto os integrantes são registrados na tabela `members`. A tabela `photocards` referencia o integrante por meio do campo `member_id`, sem precisar repetir todas as informações do artista em cada registro de photocard.

Essa organização facilita a atualização dos dados e reduz a possibilidade de inconsistências causadas pela repetição de informações.

### 1.2.4. Exemplo antes e depois da normalização

**Exemplo de estrutura antes da normalização:**

| ID do usuário | Nome do usuário | Photocards | Quantidades |
|---|---|---|---|
| 1 | siyeonie | Lisa, Jennie | 2, 1 |
| 2 | moa4ever | Lisa, Rosé | 1, 3 |

> Essa estrutura apresenta um problema: os campos Photocards e Quantidades armazenam listas de valores. Isso dificulta a consulta e a atualização de informações e não atende à Primeira Forma Normal.

A maneira correta seria fazer a separação dessas informações para não causar nenhum erro futuro.

---

## 2. Das telas às entidades

<img src="../modelagem-dados-adyra-studios/docs/telas/login.jpeg" alt="Página de Login">
A página de login permite que o usuário acesse sua conta utilizando nome de usuário ou e-mail e senha. Também oferece opções para lembrar o login, recuperar a senha e criar uma nova conta. No banco de dados, são utilizadas três entidades: Usuário, Seção e Recuperação de senha, responsáveis por armazenar os dados de acesso e garantir o gerenciamento das contas.

<img src="../modelagem-dados-adyra-studios/docs/telas/esquecisenha.jpeg" alt="Esqueci a Senha">
A página de recuperação de senha permite que o usuário redefina sua senha caso tenha esquecido. Para isso, ele informa seu e-mail e recebe instruções para criar uma nova senha. No banco de dados, são utilizadas duas entidades: Usuário e Recuperação de senha, responsáveis por armazenar os dados do usuário e controlar as solicitações de recuperação.

<img src="../modelagem-dados-adyra-studios/docs/telas/senhalink.jpeg" alt="Link Senha">
Essa página confirma ao usuário que o e-mail foi cadastrado e que um link para redefinir a senha foi enviado. Caso não encontre o e-mail, ele pode verificar o spam ou solicitar o reenvio do link

<img src="../modelagem-dados-adyra-studios/docs/telas/novasenha.jpeg" alt="Nova senha">
Essa página permite que o usuário crie uma nova senha após solicitar a recuperação. Ele deve preencher os campos de nova senha e confirmação da senha e, em seguida, clicar em salvar para atualizar o acesso à conta. No banco de dados, são utilizadas duas entidades: Usuário e Recuperação, responsáveis por armazenar os dados do usuário e controlar o processo de redefinição da senha.

<img src="../modelagem-dados-adyra-studios/docs/telas/cadastro.jpeg" alt="Cadastro">
A página de cadastro permite que um novo usuário crie uma conta na plataforma, preenchendo seu nome de usuário, e-mail e senha, além de confirmar a senha

<img src="../modelagem-dados-adyra-studios/docs/telas/escolhagrupo.jpeg" alt="Escolha um grupo">
A página de escolha de grupo permite que o usuário selecione seu grupo de K-pop favorito entre as opções disponíveis. Após escolher, ele pode clicar em continuar para avançar no cadastro. No banco de dados, são utilizadas duas entidades: Usuário e Grupo , responsáveis por armazenar os dados da conta e as informações dos grupos, como nome, imagem e descrição.

<img src="../modelagem-dados-adyra-studios/docs/telas/integrantefavorita.jpeg" alt="Integrante Favorita">
Essa página permite que o usuário escolha sua integrante favorita dentro do grupo selecionado anteriormente. Ele pode selecionar uma das integrantes e clicar em continuar para avançar no cadastro. No banco de dados, são utilizadas duas entidades: Usuário e Integrante , responsáveis por armazenar os dados da conta e as informações das integrantes, incluindo nome, imagem e grupo ao qual pertencem.

<img src="../modelagem-dados-adyra-studios/docs/telas/perfilusuario (2).jpeg" alt="Perfil Usuário">

A página de perfil apresenta as principais informações do usuário, como foto de perfil, nível, experiência e moedas conquistadas. Também permite visualizar seus photocards, artistas favoritos, wishlist, coleções e conquistas. No banco de dados, são utilizadas seis entidades: Usuário, Photocard, Coleção, Conquistas, Artistas e Wishlist, responsáveis por armazenar e organizar as informações do perfil e o progresso do usuário na plataforma.

<img src="../modelagem-dados-adyra-studios/docs/telas/artista.jpeg" alt="Artista">
A página de edição de artistas permite que o usuário selecione até quatro artistas favoritos entre as opções disponíveis. Após escolher, basta clicar em confirmar para salvar suas preferências. No banco de dados, são utilizadas duas entidades: Usuário e Artistas, responsáveis por armazenar as informações do perfil e os dados dos artistas selecionados.

<img src="../modelagem-dados-adyra-studios/docs/telas/notconfigu.jpeg" alt="NotConfig">
A página de notificações permite que o usuário visualize avisos sobre novas coleções, atualizações e solicitações de amizade, podendo aceitar ou recusar pedidos. Já a página de configurações oferece opções para gerenciar a conta, perfil, segurança, aparência e preferências. No banco de dados, são utilizadas quatro entidades: Notificação, Solicitação, Usuário e Configuração, responsáveis por armazenar e organizar as notificações, pedidos de amizade, dados da conta e preferências do usuário.

<img src="../modelagem-dados-adyra-studios/docs/telas/pacote.jpeg" alt="Pacotes">

A página de pacotes permite que o usuário compre e abra pacotes de photocards, escolhendo entre as opções Normal, Premium e Especial, utilizando moedas ou diamantes. No banco de dados, são utilizadas cinco entidades: Pacotes, Moeda, Usuário, Compra e Photocard, responsáveis por armazenar os dados dos pacotes, saldos, compras realizadas e cards obtidos.

<img src="../modelagem-dados-adyra-studios/docs/telas/colecaogrupo.jpeg" alt="ColeçãoGrupo">

A página de coleção de grupos permite que o usuário explore os grupos de K-pop disponíveis e visualize seus álbuns, temas e photocards. Assim, ele pode acompanhar e completar suas coleções. No banco de dados, são utilizadas cinco entidades: Grupo, Álbum, Temas, Photocard e Coleção, responsáveis por armazenar as informações dos grupos, álbuns, temas e cards disponíveis e coletados pelo usuário.

<img src="../modelagem-dados-adyra-studios/docs/telas/cartasgrupo.jpg" alt="CartasGrupo">

A página de cartas do grupo permite que o usuário visualize os photocards disponíveis de um grupo, podendo organizá-los por recentes, integrante ou tema. Também é possível visualizar mais cartas e acompanhar os cards disponíveis para completar a coleção. No banco de dados, são utilizadas seis entidades: Grupo, Álbum, Temas, Photocard, Coleção e Integrante, responsáveis por armazenar e organizar as informações dos grupos, integrantes e cartas.

<img src="../modelagem-dados-adyra-studios/docs/telas/colecaoalbum.jpg" alt="ColeçãoAlbum">

A página de coleção de álbuns permite que o usuário explore os álbuns disponíveis, visualizando suas capas e informações. Também é possível filtrar por grupo e acompanhar o progresso das coleções. No banco de dados, são utilizadas seis entidades: Grupo, Álbum, Usuário, Photocard, Coleção e Integrante, responsáveis por armazenar os dados dos álbuns, grupos, cards e o progresso de cada usuário em suas coleções.

<img src="../modelagem-dados-adyra-studios/docs/telas/cartasalbum.jpg" alt="CartasAlbum">
A página de cartas do álbum permite que o usuário visualize todos os photocards disponíveis, podendo filtrar entre cartas obtidas, faltantes e todas. Também mostra o progresso da coleção e identifica quais cartas ainda estão bloqueadas. No banco de dados, são utilizadas cinco entidades: Álbum, Usuário, Photocard, Coleção Usuário e Integrante, responsáveis por armazenar os dados do álbum, os cards e o progresso de cada usuário na coleção.

<img src="../modelagem-dados-adyra-studios/docs/telas/detalhescartas.jpeg" alt="DetalhesCarta">
Nessa página, mostra como funciona a visualização dos detalhes de uma Photocard quando o usuário seleciona uma carta. Do lado esquerdo, temos as informações exibidas na interface, como nome, integrante, raridade, coleção e tema. são utilizadas tres entidades: Grupo, Integrante e Photocard, com seus respectivos atributos, mostrando como os dados serão organizados e relacionados no banco de dados.

<img src="../modelagem-dados-adyra-studios/docs/telas/recompensas.jpeg" alt="recompensas">
Essa tela aparece quando o usuário conclui uma missão. Ela mostra as recompensas recebidas, como pontos de XP e moedas. Ao clicar em Coletar Recompensas, os valores são adicionados à conta do usuário. No banco de dados, essas informações são organizadas para registrar as recompensas, as missões concluídas e o histórico de coletas.

<img src="../modelagem-dados-adyra-studios/docs/telas/detalhescompra.jpeg" alt="detalhesCompra">
Essa tela apresenta os detalhes de uma compra, mostrando o produto selecionado, a quantidade de moedas que o usuário receberá e o preço em diamantes. Ao clicar em **Comprar**, a transação é realizada e o saldo é atualizado. No banco de dados, as entidades organizam as informações dos produtos, das compras, dos usuários e dos saldos.

<img src="../modelagem-dados-adyra-studios/docs/telas/lojadimas.jpeg" alt="LojasDimas">
Essa tela apresenta a loja de diamantes, onde o usuário pode visualizar os pacotes disponíveis, suas quantidades e preços. Ao selecionar um pacote e clicar em **Comprar**, o usuário realiza a compra. No banco de dados, as entidades organizam as informações dos produtos, das compras, dos usuários e dos saldos, permitindo registrar as transações e atualizar os valores disponíveis na conta.

<img src="../modelagem-dados-adyra-studios/docs/telas/lojacolecoes.jpeg" alt="LojaColeções">
Essa tela apresenta a loja de coleções, onde o usuário pode visualizar diferentes coleções disponíveis, seus grupos, álbuns e preços em diamantes. Ao selecionar uma coleção, é possível realizar a compra utilizando o saldo disponível. No banco de dados, as entidades organizam as informações das coleções, grupos, álbuns, usuários e compras, permitindo registrar as aquisições e atualizar os saldos.






---

## 3. Diagrama Entidade-Relacionamento (DER)

<img src="../modelagem-dados-adyra-studios/docs/telas/DER-BSIDE-Page-1.drawio (1).png" alt="DER">

O DER do B-SIDE representa a organização do banco de dados do projeto. Ele possui 20 tabelas responsáveis por armazenar informações dos usuários, amizades, artistas, coleções, photocards, missões, conquistas e loja.

As tabelas se conectam por meio de chaves primárias (PK) e chaves estrangeiras (FK), permitindo relacionar as informações e manter os dados organizados.

---

## 4. Parte individual

### Integrante: Adrielly Oliveira Araujo

**Área:** Modelagem e banco de dados

Durante o desenvolvimento do banco de dados, uma das minhas dúvidas foi como garantir que os dados inseridos respeitassem as regras de negócio do projeto. Para resolver isso, fui analisando as tabelas e seus relacionamentos e verificando quais restrições poderiam ser aplicadas diretamente no MySQL. Com isso, utilizei chaves primárias e estrangeiras para manter os relacionamentos entre as tabelas e restrições `CHECK` para evitar valores inválidos, como quantidades e saldos negativos. Também realizei testes com inserções e consultas SQL para verificar se a estrutura estava funcionando como esperado.

---

### Integrante: Yasmin Emiliano Alves

**Área:** Documentação - Fundamentação e normalização

No meu caso, a maior dificuldade durante a análise foi justamente analisar e entender a estrutura do banco de dados. Por ser um projeto grande, a sensação de confusão no início foi inevitável, principalmente por ter muitos pontos e muitas tabelas.
No fim, todas as tabelas precisam se relacionar e ter as informações bem separadas para não causar confusão no nosso código.

---

### Integrante: Alana Julia Oliveira

**Área:** Minha dificuldade eu diria que foi organizar imagens por imagens no figma, porque eu não consegui encontrar exatamente uma tabela e precisei desenhar do zero, mas logo peguei o jeito e consegui montar, uma parte dificil também foi a parte do DER porque fazer as conexões requer muita atenção para não conectar as linhas erradas e também prestar atenção no tamanho das tabelas para que elas não ficassem em um tamanho desproporcional



---

## 5. Declaração de Uso de IA

### Integrante: Adrielly Oliveira Araujo

OPENAI. ChatGPT (GPT-6). Ferramenta de inteligência artificial generativa.

**Data de uso:** 24 out. 2026.

**Finalidade:** esclarecimento de dúvidas sobre modelagem e implementação de banco de dados, revisão do script, validação de relacionamentos e restrições `CHECK`, além de orientação sobre dados de teste e consultas.

**Arquivos impactados:** `database/schema.sql`

### Integrante: Yasmin Emiliano Alves

A Inteligência Artificial foi utilizada como ferramenta de apoio para auxiliar na revisão gramatical dos textos e na compreensão de alguns conceitos relacionados à modelagem e à normalização de bancos de dados. O desenvolvimento, a análise e as decisões do projeto foram realizados pelo grupo.

OpenAI. ChatGPT (GPT-6). Ferramenta de inteligência artificial generativa. Disponível em: https://chatgpt.com/.

**Data de uso:** 25 out. 2026.

**Arquivos impactados:** `fundamentacao-normalizacao.md`


### Integrante: Alana Julia Oliveira

OPENAI. ChatGPT (GPT-6). Ferramenta de inteligência artificial generativa.

**Data de uso:** 31 out. 2026.

**Finalidade:** Esclarecimento de Dúvidas, organizção na grámatica e auxilio na modelagem do DER.

**Arquivos impactados:** `das telas as entidades, diagrama de relacionamento`


---

## 6. Referências

**[ESPAÇO RESERVADO PARA AS REFERÊNCIAS UTILIZADAS PELO GRUPO]**

Inserir as referências utilizadas na fundamentação teórica, na modelagem e na normalização do banco de dados.