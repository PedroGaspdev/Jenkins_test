# Jenkins_test

Projeto de exemplo para praticar uma pipeline Jenkins com uma pequena API em
Node.js. A pipeline baixa o código do repositório, instala as dependências,
executa os testes automatizados e simula um deploy.

## Arquitetura

- **Jenkins Controller:** executa a interface e coordena as etapas da pipeline
  dentro do contêiner `jenkins/jenkins:lts`.
- **Agente de build:** o `Jenkinsfile` declara `agent { docker { image 'node:20' } }`.
  Assim, as etapas do projeto são executadas em um contêiner Node.js 20 separado,
  criado pelo plugin Docker Pipeline.
- **Aplicação:** API Express, iniciada em `server.js` na porta `3000`.
- **Testes:** Jest e Supertest, executados pela etapa de testes da pipeline.

A etapa final é apenas uma simulação: não há publicação ou deploy real da
aplicação.

## Iniciar o Jenkins com Docker

Os contêineres existentes podem ser iniciados com `docker start <nome-ou-id>`,
mas a listagem atual não mostra portas publicadas. Para acessar a interface e
manter os dados do Jenkins, crie um volume e inicie um contêiner com as portas
configuradas:

```bash
docker volume create jenkins_home

docker run -d \
  --name jenkins \
  --restart unless-stopped \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
```

Abra <http://localhost:8080>. Para obter a senha inicial de administrador:

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Siga o assistente inicial do Jenkins para criar o usuário administrador e
instalar os plugins sugeridos. Para parar e iniciar o contêiner depois:

```bash
docker stop jenkins
docker start jenkins
```

O volume `jenkins_home` preserva configurações, jobs e credenciais mesmo quando
o contêiner é recriado. A porta `50000` é usada por agentes inbound; se não for
utilizar esse tipo de agente, a publicação dessa porta pode ser omitida.

### Configurar a pipeline

Crie um job do tipo **Pipeline** e configure a definição como **Pipeline script
from SCM**, selecionando Git e a URL deste repositório. O script Jenkinsfile
deve apontar para `Jenkinsfile` na raiz do projeto. Se o repositório for
privado, configure as credenciais Git no Jenkins.

Como a pipeline usa um agente Docker (`node:20`), o ambiente do Jenkins também
precisa do plugin Docker Pipeline e de acesso a um daemon Docker compatível.
Configure esse acesso de acordo com o ambiente; montar o socket Docker do host
dentro do Jenkins concede ao contêiner Jenkins poderes elevados sobre o host.

## Executar a aplicação e os testes localmente

Requer Node.js 20 ou compatível com as dependências do projeto.

```bash
npm install
npm test
npm start
```

Com o servidor ativo, a API disponibiliza:

- `GET /api/saudacao` — retorna uma saudação.
- `GET /api/soma?a=2&b=3` — retorna a soma dos parâmetros.
