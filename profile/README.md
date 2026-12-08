
<p align="center">
  <img src="fluxhydro.jpg" width="100%">
</p>

# 💧 FluxHydro

> **Transformando pequenas atitudes diárias em um impacto gigante para o planeta.**

A **FluxHydro** é uma startup acadêmica voltada ao desenvolvimento de soluções tecnológicas para promover o **consumo consciente de água**, unindo tecnologia, sustentabilidade e responsabilidade socioambiental.

Desenvolvida no contexto da disciplina de **Programação Orientada a Objetos (POO) — 2026.2**, a FluxHydro reúne três aplicações integradas: o Sistema de Login, a Agenda de Contatos e o Gota+, nosso principal projeto.

O Gota+ permite que os usuários acompanhem seus hábitos de consumo de água, registrem atividades e estabeleçam metas, tornando a economia de água mais simples, acessível e consciente.

---

## 🎯 Missão

Usar a tecnologia para transformar a economia de água em um hábito simples e mensurável, incentivando atitudes conscientes e gerando impacto socioambiental positivo.

---

## 👁️ Visão

Ser referência em tecnologia socioambiental, contribuindo para a preservação dos recursos hídricos e para a construção de hábitos mais sustentáveis nos lares.

---

## 💡 Valores

- 🌱 **Sustentabilidade** — Incentivar o uso consciente dos recursos naturais.
- 💡 **Propósito** — Desenvolver tecnologia com impacto positivo na sociedade.
- ♿ **Acessibilidade** — Criar soluções simples e acessíveis para diferentes usuários.
- ⚙️ **Engajamento** — Estimular a participação e a mudança de hábitos.
- 💗 **Responsabilidade** — Desenvolver soluções pensando no impacto ambiental e social.
- 🤝 **Colaboração** — Valorizar o trabalho em equipe e o compartilhamento de conhecimentos.

---

## 🚀 Nossos projetos

A FluxHydro é composta por três sistemas desenvolvidos de maneira evolutiva, aplicando os conhecimentos adquiridos durante a disciplina de Programação Orientada a Objetos.

### 🔐 Sistema de Login

Responsável pelo acesso inicial e pela integração das aplicações da FluxHydro.

**Principais funcionalidades:**

- Autenticação de usuário;
- Validação dos campos de acesso;
- Interface gráfica desenvolvida com JavaFX;
- Tela de seleção de aplicações;
- Acesso à Agenda de Contatos e ao Gota+;
- Navegação entre as telas.

🔗 [Acessar repositório do Sistema de Login](https://github.com/Flux-Hydro/Sistema-de-Login)

### 📒 Agenda de Contatos

Aplicação destinada à organização e ao gerenciamento de contatos pessoais, com interface gráfica e armazenamento de informações em banco de dados.

**Principais funcionalidades:**

- Cadastro de contatos;
- Listagem de contatos;
- Pesquisa de contatos;
- Alteração de informações;
- Exclusão de contatos;
- Persistência de dados com MySQL;
- Interface gráfica desenvolvida com JavaFX.

🔗 [Acessar repositório da Agenda de Contatos](https://github.com/Flux-Hydro/Agenda-de-Contatos)

### 💧 Gota+ (Gota Mais)

O Gota+ é o projeto livre da FluxHydro, desenvolvido com o objetivo de incentivar o consumo consciente de água por meio do acompanhamento das atividades domésticas.

A aplicação permite que o usuário compreenda melhor seus hábitos e identifique oportunidades de reduzir o desperdício de água.

**Principais funcionalidades:**

- Cadastro e autenticação de usuários;
- Cadastro de residência;
- Registro da quantidade de moradores;
- Registro de atividades relacionadas ao consumo de água;
- Estimativa do consumo em litros;
- Acompanhamento dos registros de consumo;
- Definição de metas de consumo;
- Interface gráfica desenvolvida com JavaFX.

🔗 [Acessar repositório do Gota+](https://github.com/Flux-Hydro/Gota-Mais)

---

## 🔗 Integração dos sistemas

Os três sistemas foram desenvolvidos separadamente e posteriormente integrados, permitindo que o usuário acesse as aplicações a partir de uma interface central.

O fluxo de navegação é organizado da seguinte maneira:

```mermaid
flowchart TD
    A[Sistema de Login] --> B[Tela de Seleção]
    B --> C[Agenda de Contatos]
    B --> D[Gota+]
    C --> B
    D --> B
    B --> A
```

Essa integração permite reunir as aplicações em um mesmo ambiente, mantendo suas funcionalidades e responsabilidades individuais.

---

## 👥 Nossa equipe

| Nome | Área de atuação | GitHub |
|---|---|---|
| **Débora Ribeiro Mota** | Front-End e UI/UX | [@deboramoota](https://github.com/deboramoota) |
| **José William Bezerra Bonfim Neto** | Back-End | [@will-b2009](https://github.com/will-b2009) |
| **Lívia Martins de Castro** | Banco de Dados | [@liviacasttro](https://github.com/liviacasttro) |

O desenvolvimento também envolve a colaboração da equipe nas atividades de integração, testes, documentação e versionamento dos sistemas.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| ☕ Java 21 | Desenvolvimento das aplicações e regras de negócio |
| 🖥️ JavaFX | Construção das interfaces gráficas |
| 🐬 MySQL | Armazenamento e gerenciamento de dados |
| 🔗 JDBC | Comunicação entre as aplicações Java e o banco de dados |
| 🌿 Git | Controle de versões |
| 🐙 GitHub | Hospedagem dos repositórios e colaboração |
| 💻 Eclipse IDE | Ambiente de desenvolvimento |
| 📐 Draw.io | Elaboração de diagramas e modelagem |

---

## 🧩 Programação Orientada a Objetos

Durante o desenvolvimento dos sistemas, foram aplicados conceitos fundamentais de Programação Orientada a Objetos, como:

- Classes e objetos;
- Atributos e métodos;
- Encapsulamento;
- Abstração;
- Herança;
- Polimorfismo;
- Separação de responsabilidades.

A organização do código busca facilitar a manutenção, a reutilização e a evolução das aplicações.

Na Agenda de Contatos, também foram utilizados a arquitetura **MVC (Model-View-Controller)** e o padrão **DAO (Data Access Object)**, contribuindo para a separação entre a interface, o controle das operações e o acesso aos dados.

---

## 🗄️ Banco de dados

A estrutura de persistência dos projetos utiliza bancos de dados relacionais, organizados de acordo com as necessidades de cada aplicação.

### Agenda de Contatos

Banco de dados: `agenda_contatos`

| Tabela | Finalidade |
|---|---|
| `tbContato` | Armazenamento das informações dos contatos |

### Gota+

Banco de dados: `gotamais`

| Tabela | Finalidade |
|---|---|
| `usuarios` | Armazenamento das informações dos usuários |
| `residencias` | Registro das residências e quantidade de moradores |
| `consumos` | Armazenamento dos registros de consumo de água |
| `metas` | Armazenamento das metas de consumo |

Os repositórios das aplicações possuem scripts SQL e documentação da modelagem dos bancos de dados, incluindo:

- Diagramas Entidade-Relacionamento (DER);
- Diagramas Lógicos (DL);
- Scripts de criação dos bancos de dados;
- Definição de chaves primárias e estrangeiras.

---

## 📂 Organização dos repositórios

A organização FluxHydro possui três repositórios principais:

| Repositório | Descrição |
|---|---|
| [Sistema-de-Login](https://github.com/Flux-Hydro/Sistema-de-Login) | Autenticação, tela de seleção e integração das aplicações |
| [Agenda-de-Contatos](https://github.com/Flux-Hydro/Agenda-de-Contatos) | Gerenciamento e armazenamento de contatos |
| [Gota-Mais](https://github.com/Flux-Hydro/Gota-Mais) | Monitoramento do consumo doméstico de água |

Cada repositório reúne os materiais relacionados ao desenvolvimento de sua respectiva aplicação.

---

## 📚 Documentação

A documentação acompanha a evolução dos sistemas, registrando as decisões tomadas e as melhorias realizadas durante o desenvolvimento.

Entre os materiais produzidos estão:

- 📄 Arquivos README;
- 📐 Diagramas de classes UML;
- 👤 Diagramas de casos de uso;
- 🔄 Fluxogramas;
- 🗄️ Diagramas de banco de dados;
- 🎨 Wireframes;
- 🖼️ Mockups;
- 📱 Protótipos;
- 📸 Registros da evolução das interfaces;
- 💻 Scripts SQL;
- 🎥 Vídeos, tutoriais e materiais de apoio.

---

## 🌿 Versionamento e evolução

O desenvolvimento dos sistemas foi realizado de maneira incremental, partindo de implementações iniciais mais simples até versões com interfaces gráficas, novas funcionalidades, persistência de dados e integração.

Para acompanhar esse processo, foram utilizados recursos do Git e do GitHub, como:

- Commits;
- Branches;
- Merges;
- Pull Requests;
- Histórico de versões;
- Repositórios individuais para cada aplicação.

O histórico de desenvolvimento permite acompanhar as alterações, melhorias e contribuições realizadas ao longo do projeto.

---

## 📌 Status do projeto

🏁 **Etapa final de desenvolvimento acadêmico**

O projeto FluxHydro reúne os conhecimentos adquiridos durante a disciplina de Programação Orientada a Objetos, envolvendo:

- Desenvolvimento de três aplicações;
- Construção de interfaces gráficas;
- Aplicação dos conceitos de POO;
- Integração entre sistemas;
- Modelagem de bancos de dados;
- Persistência de informações;
- Versionamento;
- Documentação técnica e visual.

---

## 🔮 Melhorias futuras

- Aprimoramento da segurança e autenticação;
- Ampliação dos relatórios de consumo de água;
- Implementação de novos recursos de conscientização ambiental;
- Sistema de recompensas e incentivo à economia de água;
- Aprimoramento da experiência do usuário;
- Expansão das funcionalidades das aplicações.

---

## 📬 Contato

Para informações sobre o projeto ou sobre a equipe:

📧 **E-mail:** fluxhydro.tech@gmail.com

🐙 **GitHub:** [FluxHydro](https://github.com/Flux-Hydro)

---

<div align="center">

### 💧 FluxHydro

**Tecnologia para economizar hoje e preservar o amanhã.**

**CADA GOTA IMPORTA**

🌱 *Pequenas atitudes. Grandes impactos.*

</div>
