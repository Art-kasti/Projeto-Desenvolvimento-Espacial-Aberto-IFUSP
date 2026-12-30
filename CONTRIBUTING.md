# Como contribuir
Obrigado pelo interesse no Projeto de Desenvolvimento Espacial Aberto. A colaboração pode acontecer por pesquisa bibliográfica, revisão de texto, análise de dados, programação, desenho, documentação, tradução e discussão científica.


## Contribuindo GitHub

<details>
  <summary><h2> Opção software/site(clicar para abrir) </h2></summary>
  
Clicando em fork e apertando o botão create fork, você pode criar um fork:
<img width="1207" height="53" alt="image" src="https://github.com/user-attachments/assets/edef5d97-5ac1-45cd-b24b-6ad50ec7d34c" />

Você pode adicionar(upload) ou criar arquivos também diretamente na página do seu fork:
<img width="930" height="168" alt="image" src="https://github.com/user-attachments/assets/6bbb5bde-c886-487d-9494-8cc258edd3bb" />

Caso você adicione algo, realize um commit vai aparecer uma faixa dizendo "This branch is 1 commit ahead..."
Com o botão contribute> Open pull request. Clique nele, escreva o título/descrição e envie o Pull Request.

Atenção também, com as sincronizações do repositório principal. No fork quando uma atualização acontece é possível sincronizar usando o botão Sync fork.

Outra opção é criar uma pasta em seu computador, mas isso requer alguns passos.

</details>



<details>
  
<summary><h2> Opção Pasta no computador(clicar para abrir) </h2></summary>

Primeiro configurar o Git no computador: no caso do Windows https://git-scm.com/install/windows.

No Linux(Ubuntu/Debian): Abrindo o terminal e rode:
```sudo apt update && sudo apt install git```

No macOS: Abrir o terminal e rodar ```git --version``` (se não estiver instalado, o sitema abrirá uma janela para instalar automaticamente).

### Identificando o usuário 

O Git exige saber quem está fazendo a alteração no código. No terminal (ou Git Bash),
rodar os dois comandos abaixo trocando pelos dados da pessoa (o e-mail deve ser o mesmo usado no GitHub):

```git config --global user.name "Seu Nome"```


```git config --global user.email "seuemail@exemplo.com"```

(Opcional) Definir ``main`` como o nome padrão da branch principal:

```git config --global init.defaultBranch main```

### Conectar com o GitHub (Autentificação)

Opção A: GitHub CLI (Mais fácil para iniciantes)

Instalar o Github CLI ```https://cli.github.com/``` e rodar o comando no terminal. Ele abre o navegador para fazer login com um clique:
```gh auth login```


Opção B: HTTPS com Gerenciador de Credenciais (Padrão no Windows)

No primeiro git push ou git clone de um repositório privado, uma janela do navegador abrirá automaticamente pedindo para fazer login no GitHUB e autorizar o acesso.

*Nota: quando der ```git push``` pode ser exigido o usuário e a senha, e a senha pode dar algum erro, uma coisa que se pode fazer é criar um token e usar ele como senha, para isso:

Clicar no círculo do seu perfil e ir em settings:

<img width="277" height="71" alt="image" src="https://github.com/user-attachments/assets/92bd5930-0a95-4096-bedc-8ed2caaa6f9e" />

<img width="241" height="42" alt="image" src="https://github.com/user-attachments/assets/88b5a294-9600-4dcb-ad8c-9291a1a52fc2" />

Ir em Developer settings:

<img width="322" height="42" alt="image" src="https://github.com/user-attachments/assets/941f007a-da81-4247-ae55-dfc96b4250a5" />

Ir em Personal Acess Tokens:

<img width="228" height="40" alt="image" src="https://github.com/user-attachments/assets/7667759f-f584-4dd7-a7ec-5278379468eb" />

Ir em Generate New Token (Classic):

<img width="318" height="159" alt="image" src="https://github.com/user-attachments/assets/fd47ac21-46b2-47ad-8f05-2404ff59b56f" />

Não se esqueça de Marcar a caixa Repo:

<img width="795" height="241" alt="image" src="https://github.com/user-attachments/assets/cbf6234c-1366-4e33-92e8-c62fcc25f03b" />


Com isso será gerado um código, que no momento que der ```git push``` e caso seja pedido o Username: que é o nome do seu usuário no git.
Esse código pode  ser inserido logo em seguida no Password:(código do token).



### Testar se está funcionando
``gìt config --list``


### Contribuindo

Clicando em fork e apertando o botão create fork,vocẽ pode criar um fork:
<img width="1207" height="53" alt="image" src="https://github.com/user-attachments/assets/edef5d97-5ac1-45cd-b24b-6ad50ec7d34c" />

Você pode adicionar(upload) ou criar arquivos também diretamente na página do seu fork:
<img width="930" height="168" alt="image" src="https://github.com/user-attachments/assets/6bbb5bde-c886-487d-9494-8cc258edd3bb" />

Na página do fork que você criou, apertando o botão verde CODE, copie o link HTTPS,
```https://github.com```

Escolha uma pasta onde vai colocar. No ubuntu, é possivel clicar com o botão direito e abrir no terminal, o windows também tem um recurso semelhante, é possível usar comandos para isso também, escolha a melhor opção para você:

<img width="553" height="456" alt="image" src="https://github.com/user-attachments/assets/dde31cb8-6c5d-41ad-9431-94acaa10bb81" />

Escolha onde quer salvar e rode:
```git clone https://github.com```
```cd NOME_DO_REPO```

Pronto com isso, você vai ter uma pasta semelhante no seu computador. Nessa pasta você pode criar ou editar arquivos, quando por exemplo criar uma pasta, como exemplo a pasta teste:
<img width="660" height="416" alt="image" src="https://github.com/user-attachments/assets/0d93a610-fe38-4460-85b5-5531e47354ab" />

Você pode abrir o terminal na pasta com os arquivos e dar os seguintes comandos para enviar para seu fork no GitHub:

```git add .```

```git commit -m "Minha contribuição"```

```git push```

### Mandar as alterações para o repositório original (Pull Request)
Como você clonou o fork, o ```git push``` atualiza apenas a sua cópia no GitHub. Para enviar ao dono original:
Acesse a página do seu fork no navegador. Vai aparecer uma faixa dizendo "This branch is 1 commit ahead..."
com um botão contribute> Open pull request. Clique nele, escreva o título/descrição e envie o Pull Request. 

Atenção também, com às sincronizações do repositório principal, no fork quando uma atualização acontece é possível sincronizar usan o botão Sync fork.
</details>


## Contribuindo GitLab

<details>
<summary><h2>Contribuindo pelo GitLab da USP(clicar para abrir)</h2></summary>

Esta modalidade é destinada aos colaboradores
que possuem acesso autorizado ao repositório
principal.

### Pelo navegador

1. Acesse o repositório no GitLab.
2. Consulte as Issues e atividades existentes.
3. Crie uma branch para sua contribuição.
4. Crie ou edite os arquivos necessários.
5. Registre as alterações por meio de commits.
6. Abra um Merge Request para a branch main.
7. Aguarde a revisão e integração da contribuição.

### Pelo computador

Clone o repositório principal:

    git clone https://gitlab.uspdigital.usp.br/11882990/projeto-desenvolvimento-espacial-aberto-ifusp.git

Entre na pasta do projeto:

    cd projeto-desenvolvimento-espacial-aberto-ifusp

Atualize a branch principal:

    git switch main
    git pull --ff-only origin main

Crie uma branch de trabalho:

    git switch -c minha-contribuicao

Após realizar as alterações, confira os arquivos:

    git status
    git diff

Adicione os arquivos que deseja compartilhar:

    git add CAMINHO_DO_ARQUIVO

Registre a contribuição:

    git commit -m "Descrição da contribuição"

Envie a branch:

    git push -u origin minha-contribuicao

Abra um Merge Request pelo GitLab para que a
contribuição seja avaliada.

Evite realizar alterações diretamente na branch
principal sem revisão prévia.

</details>


## Antes de começar

1. Leia o `README.md` e o escopo em `docs/proposta-inicial.md`.
2. Procure uma Issue relacionada ao assunto.
3. Se não existir, abra uma Issue descrevendo a pergunta ou proposta antes de iniciar um trabalho grande.
4. Diferencie claramente resultados publicados, hipóteses, estimativas e opiniões.

## Tipos de contribuição

- **Bibliografia:** referências completas, DOI/URL e resumo do que a fonte sustenta.
- **Documentação:** correções, explicações, diagramas e tutoriais.
- **Dados:** conjuntos de dados com unidades, método, instrumentos, incertezas e licença.
- **Software:** scripts reproduzíveis, instruções de execução e exemplos.
- **Hardware/CAD:** arquivos-fonte, versões, materiais e limitações conhecidas.
- **Discussão:** perguntas, críticas construtivas e propostas de novos estudos.

## Pull Requests

- Faça uma alteração por Pull Request sempre que possível.
- Explique o problema e a solução.
- Inclua fontes para afirmações técnicas.
- Não inclua dados pessoais, credenciais, chaves, informações privadas ou material de terceiros sem permissão.
- Não apresente protótipos não testados como sistemas validados.
- Preserve os arquivos-fonte editáveis e descreva as ferramentas/versões usadas.
### Integração das contribuições externas

Os Pull Requests enviados pelo GitHub serão
avaliados pelos responsáveis pela manutenção
do projeto.

Quando aprovadas, as alterações serão integradas
ao repositório principal no GitLab da USP,
preservando a autoria das contribuições.

O GitHub será posteriormente atualizado pelo
espelhamento automático.

A integração não será realizada diretamente na
branch principal do GitHub, evitando divergências
entre os repositórios.

Issues, Pull Requests, Merge Requests e discussões
não são sincronizados automaticamente entre as
duas plataformas.

## Segurança e responsabilidade

A experimentação faz parte do desenvolvimento científico e tecnológico. Reconhecemos que determinadas atividades podem envolver riscos, e entendemos que identificá-los, avaliá-los e estabelecer medidas de prevenção faz parte do próprio processo de pesquisa.

Experimentos e ensaios físicos, elétricos, térmicos, mecânicos, de pressão, de voo ou realizados em ambientes especiais devem considerar suas condições de execução, os possíveis riscos envolvidos e as medidas necessárias para sua realização responsável. Quando aplicável, devem contar com instalações apropriadas, supervisão qualificada e as autorizações pertinentes.

A documentação dos experimentos deve apresentar, sempre que relevante, os riscos identificados, as limitações conhecidas, os procedimentos de segurança e os critérios para interromper uma atividade caso as condições previstas não sejam atendidas.

O objetivo não é desencorajar a experimentação, mas incentivar uma cultura de pesquisa responsável, na qual a investigação, a construção, os testes e o aprendizado aconteçam com consciência dos riscos e respeito à segurança das pessoas e do ambiente.

Atividades que possam causar danos graves ou envolver riscos não controlados não devem ser realizadas ou divulgadas como procedimentos experimentais seguros.

## Respeito e autoria

Seja cordial. Critique ideias e métodos, não pessoas. Reconheça contribuições e fontes. Ao propor conteúdo de terceiros, informe a origem e a licença.

Ao enviar uma contribuição, você confirma que tem direito de compartilhá-la e aceita que ela seja distribuída sob a licença indicada para aquele tipo de conteúdo, a ser explicitada no repositório, salvo acordo explícito diferente estabelecido antes da incorporação.
## Organização do desenvolvimento

O projeto possui dois ambientes complementares de
desenvolvimento e colaboração.

### GitLab da USP — repositório principal

https://gitlab.uspdigital.usp.br/11882990/projeto-desenvolvimento-espacial-aberto-ifusp

O GitLab constitui o núcleo de desenvolvimento do
projeto, concentrando o histórico oficial, as branches
de trabalho e a integração das contribuições.

Colaboradores com acesso autorizado ao repositório
podem participar diretamente pelo GitLab, utilizando
branches, Issues e Merge Requests.

### GitHub — espelho público e colaboração externa

https://github.com/Art-Kasti/Projeto-Desenvolvimento-Espacial-Aberto-IFUSP

O GitHub facilita a participação de colaboradores
externos, incluindo estudantes, professores,
pesquisadores, escolas, instituições e pessoas
interessadas.

Não é necessário possuir uma conta institucional
da USP para contribuir pelo GitHub.

As contribuições podem ser realizadas por meio de
Issues, forks e Pull Requests.

As contribuições aprovadas serão integradas ao
repositório principal no GitLab e posteriormente
sincronizadas com o GitHub.

### Qual ambiente utilizar?

- Possuo acesso autorizado ao GitLab da USP:
  posso contribuir diretamente pelo GitLab.
- Não possuo acesso ao GitLab da USP:
  posso contribuir pelo GitHub.
- Não possuo experiência com Git ou programação:
  posso participar pelo navegador, utilizando
  os tutoriais apresentados neste documento.

Conhecimentos de programação não são requisitos
para participar do projeto.
