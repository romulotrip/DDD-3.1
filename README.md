# 📚 Trabalho — Design Tático no DDD (Template para qualquer domínio)

> **Como usar:** copie este arquivo e substitua os **[colchetes]** com informações do **seu domínio** (e-commerce, marketplace, logística, educação, fintech, games, etc.).
> O objetivo é praticar Entidades, Value Objects, Agregados/AR, Repositórios e Eventos de Domínio — com foco em **invariantes** e **domínio rico**.

---

## 🚀 Quick start (5 passos)

1.  Escolha um **domínio** que você conheça (ex.: **Gamificação e bem-estar corporativo**).
2.  Liste 3–7 **invariantes** que devem estar corretas no **commit**.
    * A pontuação de um participante não pode diminuir, a menos que haja uma penalidade clara definida por uma regra.
    * Um desafio só pode ser concluído uma vez por participante.
    * Um participante não pode se juntar a um desafio após a data de início.
    * A pontuação total de um desafio deve ser a soma das pontuações das atividades concluídas.
3.  Escolha 1–2 **Agregados principais** (comece por **Desafio**).
4.  Desenhe a **máquina de estados** e os **eventos** que surgem das transições.
    * **Máquina de Estados:** Desafio e Participação.
5.  Defina o **Repositório** da AR e como lidará com **consistência** entre agregados.
    * **Repositório:** O repositório de Desafio irá lidar com a consistência transacional do desafio e de suas participações internas. A consistência entre agregados (ex: Participante e Desafio) será tratada via eventos.

---

## 🩺 1) Sobre o Domínio Escolhido

**Nome do domínio:** Gamificação de Bem-Estar Corporativo

**Objetivo do sistema:** Promover o bem-estar dos colaboradores de empresas através de desafios gamificados com pontuação e premiação.

**Principais atores:**
* **Participante:** O colaborador que participa dos desafios.
* **Administrador da Empresa (ou Gestor):** Responsável por criar, gerenciar e premiar os desafios para sua equipe.
* **Sistema:** Automatiza o cálculo de pontuação e o status dos desafios.

**Contextos (opcional):**
* **Contexto de Gamificação:** Lida com Desafios, Pontuações, Classificações (Core Domain).
* **Contexto de Contas e Usuários:** Gerencia Participantes e Empresas (Supporting Domain).

---

## 🧩 2) Entidades vs Value Objects
Preencha a tabela justificando cada tipo (identidade vs. imutabilidade).


| Elemento | Tipo (Entidade/VO) | Por quê? (identidade/imutável) |
| :--- | :--- | :--- |
| **`ParticipanteId`** | VO | Imutável, representa a identidade de um participante em um contexto específico (imutabilidade e igualdade por valor). |
| **`Desafio`** | Entidade | Possui uma identidade única (`DesafioId`) e um ciclo de vida com estados e transições. |
| **`Pontuacao`** | VO | Imutável, representa o valor da pontuação em um momento. É comparado por valor (ex: 50 é igual a 50). |
| **`Atividade`** | Entidade | Possui uma identidade (`AtividadeId`) e seu estado pode mudar (ex: de `Pendente` para `Concluída`). |
| **`Premio`** | Entidade | Possui uma identidade (`PremioId`) e um ciclo de vida (pode ser resgatado, alterado, etc.). |

> Dica: Promova tipos semânticos: `Email`, `CPF/CNPJ`, `Money`, `IntervaloDeTempo`, `Endereco`, `Percentual`, `Quantidade`, etc. **VOs devem ser imutáveis** e com **igualdade por valor**.

---

## 🏗️ 3) Agregados e Aggregate Root (AR)
**Agregado Principal:** **Desafio**

**AR:** **Desafio**

**Conteúdo interno do agregado (apenas o necessário para consistência local):**
* **`Participação`**: Entidade interna. Representa a inscrição e o progresso de um participante em um desafio específico.
* **`Atividade`**: Entidade interna. Um desafio é composto por atividades que os participantes devem completar (necessário para calcular a pontuação total do desafio).

**Referências a outros agregados (por ID):**
* **`ParticipanteId`**: Referência ao Agregado `Participante` (que vive no `Contexto de Contas e Usuários`).

**Boundary — Por que cada item está dentro/fora?**
* **Dentro (Participação e Atividade)**: Estão dentro porque a **invariante crucial** (`Pontuação Total = Soma das Atividades Concluídas`) exige consistência transacional imediata. A `Participação` e o cálculo de sua pontuação só existem dentro do escopo de um `Desafio`.
* **Fora (Participante)**: Está fora porque a entidade `Participante` pertence ao contexto de "Usuários". Ele não precisa de consistência transacional com o `Desafio`. As informações do participante (nome, e-mail) podem ser consultadas de forma assíncrona (eventual) usando o `ParticipanteId`.

---

## 🧭 4) Invariantes e Máquina de Estados
Liste invariantes (devem ser verdadeiras ao final de cada transação).

**Invariantes:**
* Um **Participante** só pode ser adicionado a um **Desafio** se o status do `Desafio` for `AbertoParaInscricao`.
* A **Pontuação** final de um `Participante` em um `Desafio` deve ser igual à soma das **Pontuações** de suas `Atividades` concluídas dentro desse desafio.
* A **Classificação** (ranking) do `Desafio` só pode ser calculada e definida após o `Desafio` atingir o estado `Concluido`.
* Não é possível adicionar ou remover **Atividades** de um `Desafio` que já começou (estados `EmProgresso` ou `Concluido`).

**Estados e transições da AR Desafio:**
```
[EstadoInicial] -> [Estado1] -> [Estado2] -> [EstadoFinal]
Regras:
- [Transição A] permitida se [condições/invariantes]
- [Transição B] bloqueada se [condições]
- [Transição C] exige [política/serviço]
```

---

## 🗃️ 5) Repositório do Agregado (interface)
A interface do Repositório (Repository) garante que o Agregado Raiz (`Desafio`) seja a única porta de acesso para buscar e salvar o estado transacional, respeitando a consistência local.

**Java**

```java
public interface IDesafioRepository {
    // Busca um Desafio pelo seu ID. O Optional garante que a busca pode falhar.
    Optional<Desafio> buscarPorId(UUID desafioId);

    // Salva ou atualiza um Desafio no banco de dados, garantindo que todo o agregado
    // (incluindo Participações e Atividades internas) seja persistido atomicamente.
    void salvar(Desafio desafio);
}
```


---

## 📣 6) Eventos de Domínio
Defina **2–4 eventos** com **payload mínimo** e **momento de publicação** (preferir **pós-commit**). Diferencie **evento interno** vs **evento de integração**.

| Evento | Quando ocorre | Payload mínimo | Interno/Integração | Observações |
| :--- | :--- | :--- | :--- | :--- |
| **`ParticipanteInscritoNoDesafio`** | Ao confirmar a inscrição de um participante em um desafio. | `desafioId`, `participanteId` | Interno | Pode ser consumido para notificar o participante (ex: e-mail) ou atualizar uma tabela de leitura (read model). |
| **`AtividadeConcluida`** | Quando um participante marca uma atividade como concluída. | `desafioId`, `participanteId`, `atividadeId`, `pontosGanhos` | Interno | Dispara a lógica de atualização da pontuação do participante dentro do Agregado `Desafio`. |
| **`DesafioConcluido`** | Quando um desafio atinge a data de término. | `desafioId`, `dataConclusao` | Integração | Consumido por outros contextos (Análise Corporativa, Prêmios) para calcular a classificação final e iniciar o processo de premiação. |
| **`RankingAtualizado`** | Após o `DesafioConcluido` e o cálculo final da pontuação. | `desafioId`, `ranking` | Integração | Disparado para que o contexto de UI (User Interface) possa exibir a classificação final atualizada. |

---

## 🗺️ 8) Diagrama (Mermaid ou ferramenta à sua escolha)
> Mostre **Agregados/AR**, **VOs** e **relacionamentos por ID** entre agregados (não “contenha” outros agregados).

**Diagrama do Agregado 'Desafio' (Mermaid):**

```mermaid
classDiagram
  class Desafio {
    +UUID desafioId (AR ID)
    +Status estado
    +String titulo
    +Data inicio
    +Data fim
    +adicionarParticipante(participanteId)
    +concluirAtividade(participanteId, atividadeId)
  }

  class Participacao {
    -UUID participanteId (Referência por ID)
    -Pontuacao pontuacao
  }
  
  class Atividade {
    -UUID atividadeId
    -String descricao
    -int pontos
    -Status status
  }
  
  class Pontuacao {
    -int valor (VO)
  }

  class Participante {
    +UUID participanteId (Agregado Externo)
  }

  Desafio "1" -- "N" Participacao : contem (Entidade Interna)
  Desafio "1" -- "N" Atividade : contem (Entidade Interna)
  Participacao "1" -- "1" Pontuacao : contem (Value Object)
  Desafio --> Participante : referência por Id
```

---

## ✅ Checklist de Aceitação
- [x] **VOs imutáveis** e com **igualdade por valor** (nada de “string de CPF/Email”).
    * *Confirmação: Tipos como `ParticipanteId` e `Pontuacao` foram modelados como Value Objects.*
- [x] **Boundary do agregado** pequeno e com **invariantes claras**.
    * *Confirmação: O agregado `Desafio` contém apenas `Participação` e `Atividade` para manter a consistência transacional da pontuação.*
- [x] **Domínio rico**: operações do negócio como métodos (evitar `set` aberto).
    * *Confirmação: O AR `Desafio` tem métodos de negócio como `adicionarParticipante()` e `concluirAtividade()`.*
- [x] **Repositório** focado na **AR** (sem `IQueryable`/detalhes de ORM no domínio).
    * *Confirmação: O `IDesafioRepository` expõe apenas `buscarPorId` e `salvar` do objeto `Desafio`.*


## 📤 Entrega

- **Inclua**: link/imagem do **diagrama** + todas as seções acima preenchidas.
---

