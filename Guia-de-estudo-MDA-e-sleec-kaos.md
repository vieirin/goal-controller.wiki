# Guia de estudo: da MDA ao seu próprio modelo

**Objetivo final.** Ao terminar, você consegue construir o seu próprio modelo: (1) uma **definição** (`definition.ts`), que declara os element kinds e as propriedades tipadas de uma variante de uma linguagem de modelos de objetivo, e (2) um **modelo de objetivo** que está em conformidade com ela, validado pelas ferramentas do projeto. No caminho você aprende MDA e as abordagens dirigidas por modelos, e fica sabendo o que é recente na área.

**Como usar.** São nove módulos (0 a 8), um por semana, de 3 a 5 horas cada. Cada módulo tem: o que você deve saber ao final, os conceitos em poucas linhas, um diagrama, a leitura, uma atividade e perguntas de verificação. Os artigos estão em inglês e os termos técnicos ficam em inglês também aqui, como aparecem nos artigos e no código; o [Glossário](#glossário) explica cada um. Todo artigo citado está em [Referências](#referências), no fim da página, com DOI ou URL. Os caminhos de arquivo são do repositório [goal-controller](https://github.com/vieirin/goal-controller). Os trechos de código são do ramo `main` do repositório em 18/11/2026, encurtados para caber; o caminho do arquivo vem em cada um, e vale abrir o arquivo para ver o resto.

## Mapa do percurso

```mermaid
flowchart TD
  M0["Módulo 0<br/>O problema e o projeto"] --> M1["Módulo 1<br/>Por que modelos? MDE"]
  M1 --> M2["Módulo 2<br/>MDA: viewpoints<br/>e transformações"]
  M2 --> M3["Módulo 3<br/>Metamodelling: M0 a M3"]
  M3 --> M4["Módulo 4<br/>Estender uma linguagem:<br/>profiles, types, marks"]
  M4 --> M5["Módulo 5<br/>Uma definição,<br/>várias ferramentas derivadas"]
  M5 --> M6["Módulo 6<br/>O que há de novo"]
  M6 --> M7["Módulo 7<br/>KAOS no engine:<br/>de sleec-istar a sleec-kaos"]
  M7 --> M8["Módulo 8<br/>Projeto: a definição sleec-kaos"]
  M3 -. "exercício: níveis de um engine" .-> M8
  M4 -. "exercício: profile no papel" .-> M8
```

| Módulo | Pergunta que ele responde | Entrega da semana |
| --- | --- | --- |
| 0 | O que o projeto faz e onde eu entro? | um modelo de objetivo pequeno desenhado à mão |
| 1 | Por que programar com modelos? | meia página: quem consome o modelo no nosso projeto |
| 2 | O que é MDA? | o pipeline do projeto desenhado como CIM, PIM, PSM |
| 3 | O que é um metamodel, e qual é o nosso? | a tabela M0 a M3 de um engine real |
| 4 | Como estender uma linguagem sem quebrá-la? | um UML profile no papel para a definição `mission` |
| 5 | Como uma definição vira editor, validador e tipos? | uma propriedade nova vista no editor |
| 6 | Onde a área está hoje? | uma página: o que é novo e o que isso muda para nós |
| 7 | O que é KAOS no projeto, e o que muda de sleec-istar para sleec-kaos? | a tabela de decisões, propriedade por propriedade |
| 8 | Consigo fazer o meu? | definição sleec-kaos + modelo KAOS + testes + relatório curto |

---

## Módulo 0: o problema e o projeto

**Ao final você sabe:** o que é um modelo de objetivo, o que o goal-controller produz e quais são as três etapas de um engine.

**Conceitos.** Um **modelo de objetivo** (goal model) descreve o que as partes interessadas querem (goals), como isso é feito (tasks), com o quê (resources) e com que qualidade (qualities), e as ligações entre esses elementos. iStar 2.0, KAOS, NFR, GRL e Tropos são linguagens para escrever modelos de objetivo. O goal-controller lê esses modelos e gera **artefatos analisáveis**: modelos probabilísticos PRISM, regras SLEEC, resultados de propagação.

Cada análise (um **engine**) precisa de informações diferentes sobre o modelo: uma requer `priority` nos goals, outra requer `duration` nas tasks. No arquivo do modelo tudo isso é texto. Quem diz qual texto pode aparecer onde, e com que tipo, é o **model stage**: o arquivo `definition.ts` do engine. É sobre ele que este guia trata.

**O seu trabalho.** Hoje o engine que gera regras SLEEC lê modelos iStar, e a sua definição declara todas as propriedades como texto. O seu trabalho é definir a versão sobre KAOS: o metamodel passa a ser KAOS, e a definição diz, com tipos, o que um modelo KAOS precisa ter para gerar SLEEC. Os módulos 1 a 6 dão a base; o módulo 7 mostra o engine SLEEC de hoje e KAOS no projeto; o módulo 8 é a entrega.

```mermaid
flowchart LR
  F["Arquivo do modelo de objetivo<br/>(elementos, ligações,<br/>propriedades como texto)"]
  subgraph E1["1. Model stage"]
    D["definition.ts<br/>element kinds<br/>propriedades e seus tipos<br/>quando se aplicam<br/>named checks"]
  end
  subgraph E2["2. Mapper"]
    M["texto → árvore tipada<br/>(GoalTree)"]
  end
  subgraph E3["3. Template"]
    T["árvore tipada → texto de saída"]
  end
  D -- "deriva" --> V["leitor e validador"]
  D -- "deriva" --> ED["editor: campos,<br/>autocompletar, avisos"]
  D -- "deriva" --> TS["tipos TypeScript<br/>do mapper"]
  F --> V --> M --> T --> O["PRISM, SLEEC, YAML, ..."]
  TS -.-> M
```

**As três etapas, no código do engine `sleec`.** O mesmo dado, uma task do exemplo `examples/sleec/goalModel-sleec2.txt`, passa pelas três.

No arquivo do modelo, a task e as suas propriedades são texto (`customProperties`):

```json
{
  "text": "T5: Track Vital Signs",
  "type": "istar.Task",
  "customProperties": {
    "PreCond": "((({patientDiscomfort} = d_low) or ({patientDiscomfort} = d_moderate)) or ({patientDiscomfort} = d_high))",
    "TriggeringEvent": "PatientAsleep",
    "TemporalConstraint": "300 seconds",
    "PostCond": "{vitalsSignsCollected}"
  }
}
```

Etapa 1, a definição (`packages/lib/src/engines/sleec/definition.ts`): diz quais chaves uma task pode ter e de que tipo. Hoje, todas `text`:

```ts
task: texts(['PreCond', 'TriggeringEvent', 'TemporalConstraint', 'PostCond', 'ObstacleEvent'] as const),
```

Etapa 2, o mapper (`packages/lib/src/engines/sleec/mapper.ts`): lê as chaves que a definição declara e entrega ao template um nó tipado. As chaves vêm da definição, não são escritas de novo:

```ts
export const SLEEC_TASK_KEYS = propertyKeys(sleec, 'task');   // vem da etapa 1

entry({
  kind: 'istar.Task',
  mapProps: ({ props, raw, name }) => ({
    ...required({ props, raw }, REQUIRED_TASK_KEYS, name),      // lança erro se faltar uma das quatro
    ...written({ props, raw }, ['ObstacleEvent'] as const),
  }),
}),
```

Etapa 3, o template (`packages/lib/src/engines/sleec/template/rules.ts`): consulta o nó tipado e escreve o texto de saída:

```ts
const engine = task.properties.engine;
return `
  Rule${renameTaskId(task.id)}_1 when ${engine.TriggeringEvent} and ${engine.PreCond} then ${taskFluentName(task, 'Start')}
  Rule${renameTaskId(task.id)}_3 when ${taskFluentName(task, 'Pursuing')} then ${taskFluentName(task, 'Stop')} within ${engine.TemporalConstraint}
`;
```

**Leitura.** `CLAUDE.md` na raiz do repositório (a tabela de pacotes) e a seção 0 de `packages/dialect/docs/adding-an-engine.md` (o diagrama e a tabela "You write").

**Atividade.** Abra o workbench (`pnpm run dev` na raiz) e carregue um exemplo de `examples/edgeV2/`. Depois, no papel, desenhe um modelo de objetivo de um sistema que você conhece (um robô de entregas, o sistema de matrícula): um goal raiz, três subgoals, duas tasks, um resource.

**Verifique.** (a) Qual a diferença entre goal e task? (b) Quais são as três etapas de um engine e qual delas é só dados? (c) O que significa "no arquivo, tudo é texto"?

---

## Módulo 1: por que modelos? Model-Driven Engineering

**Ao final você sabe:** o que é MDE, por que ela surgiu e quando um modelo vale o esforço.

**Conceitos.** Em **Model-Driven Engineering** (MDE) o modelo deixa de ser um desenho de documentação e passa a ser o artefato principal: ferramentas o verificam e geram outros artefatos a partir dele. Duas ideias sustentam isso: **domain-specific languages** (DSLs), pequenas e próximas do problema, e **geradores**, que transformam modelos em código ou em outros modelos. A lição que os autores repetem: um modelo só se paga quando uma máquina o consome; modelo que ninguém executa vira papel de gaveta.

```mermaid
flowchart LR
  subgraph A["Centrado em código"]
    A1["Diagrama<br/>(documentação)"] -. "ninguém mantém" .-> A2["Código escrito à mão"]
  end
  subgraph B["Dirigido por modelos"]
    B1["Modelo<br/>(em uma DSL)"] --> B2["Verificação<br/>antes de gerar"]
    B2 --> B3["Gerador"] --> B4["Código, regras,<br/>modelos de análise"]
  end
```

**Leitura (cerca de 1h30).**
1. Schmidt, *Model-Driven Engineering* (IEEE Computer, 2006), 7 páginas, fácil. [PDF aberto](https://www.dre.vanderbilt.edu/~schmidt/PDF/GEI.pdf) · [schmidt2006](#referências)
2. Selic, *The pragmatics of model-driven development* (IEEE Software, 2003), 7 páginas, fácil. [PDF aberto](https://www.state-machine.com/doc/Selic-Pragmatics.pdf) · [selic2003](#referências)
3. Whittle, Hutchinson e Rouncefield, *The state of practice in model-driven engineering* (IEEE Software, 2014), 9 páginas, fácil: o que a indústria usa de fato (linguagens pequenas e profiles). [PDF aberto](https://eprints.lancs.ac.uk/id/eprint/69765/1/SO_SW_2012_12_0188.R1_Whittle.pdf) · [whittle2014](#referências)

**Atividade.** Escreva meia página: no goal-controller, quem consome o modelo de objetivo? O que seria perdido se o modelo fosse só um desenho?

**Verifique.** (a) Por que as ferramentas CASE dos anos 1980 e 1990 não deram certo, segundo Schmidt? (b) Que condição Selic põe para um modelo ser útil? (c) O que Whittle encontrou sobre o tamanho das linguagens usadas na prática?

---

## Módulo 2: MDA, a arquitetura de referência

**Ao final você sabe:** os três viewpoints da MDA, o que é uma transformação e onde o goal-controller se encaixa.

**Conceitos.** A **Model-Driven Architecture** (MDA) é a arquitetura de referência do Object Management Group (OMG) para MDE. Ela separa três viewpoints:

- **CIM** (Computation Independent Model): o domínio e os requisitos, sem falar em software.
- **PIM** (Platform Independent Model): o projeto do sistema, sem escolher tecnologia.
- **PSM** (Platform Specific Model): o projeto para uma tecnologia específica.

Passa-se de um a outro por **transformações**: model-to-model (M2M) e model-to-text (M2T). O próprio guia da MDA avisa que esses níveis são relativos: o que é "plataforma" depende de quem olha. Um modelo de objetivo é conteúdo de requisitos, portanto fica no CIM ou na fronteira CIM/PIM.

```mermaid
flowchart TD
  subgraph MDA["MDA"]
    C["CIM<br/>domínio e requisitos"] -- "transformação M2M" --> P["PIM<br/>independente de plataforma"]
    P -- "transformação M2M" --> S["PSM<br/>específico de plataforma"]
    S -- "transformação M2T" --> K["código / artefato"]
  end
  subgraph GC["goal-controller"]
    G["modelo de objetivo<br/>(iStar, KAOS, ...)"] -- "mapper" --> I["GoalTree tipada<br/>(representação intermediária)"]
    I -- "template" --> R["PRISM, SLEEC, ..."]
  end
  C -.- G
  P -.- I
  K -.- R
```

**Leitura (cerca de 2h).**
1. OMG, *MDA Guide rev. 2.0* (2014), 15 páginas, fácil. É a fonte primária: modelo, metamodel, conformance, viewpoints. [PDF aberto](https://www.omg.org/cgi-bin/doc?ormsc/14-06-01.pdf) · [mda2014](#referências)
2. Aguilar, Garrigós, Mazón e Trujillo, *An MDA approach for goal-oriented requirement analysis in web engineering* (J.UCS, 2010): leia as seções 1 e 3. É o artigo que lemos que coloca um modelo de objetivo (i\*) dentro da MDA, no nível CIM, com um UML profile e regras QVT até o PIM. [PDF aberto](https://lib.jucs.org/article/29789/download/pdf/) · [aguilar2010](#referências)

**Atividade.** Redesenhe o diagrama acima para um engine concreto (por exemplo edgeV2, que gera PRISM): o que é o CIM, o que faz o papel de PIM, qual é a "plataforma"? Justifique em cinco linhas onde você pôs cada caixa e diga o que ficou forçado.

**Verifique.** (a) Qual a diferença entre PIM e PSM? (b) Dê um exemplo de transformação M2M e um de M2T no projeto. (c) Por que o guia diz que os níveis são relativos?

---

## Módulo 3: metamodelling

**Ao final você sabe:** o que é um metamodel, o que significa "estar em conformidade", qual é o metamodel no projeto e o que a `definition.ts` é em relação a ele.

**Conceitos.** Um modelo descreve coisas. Um **metamodel** descreve o que um modelo pode conter: quais element kinds existem, que propriedades têm, de que tipo. Um **meta-metamodel** descreve metamodels (na OMG, o MOF). Um modelo **está em conformidade com** (conforms to) o seu metamodel quando obedece a ele; verificar isso é o trabalho de um validador.

```mermaid
flowchart BT
  M0["M0: o sistema real<br/>no projeto: os robôs, as reuniões"]
  M1["M1: modelo<br/>na UML: um diagrama<br/>no projeto: um arquivo de modelo de objetivo"]
  M2["M2: metamodel<br/>na UML: o metamodel da UML<br/>no projeto: iStar 2.0 (ou KAOS, GRL, ...)"]
  EXT["extensão do metamodel<br/>na UML: um profile<br/>no projeto: uma definition.ts"]
  M3["M3: meta-metamodel<br/>na OMG: MOF<br/>no projeto: o esquema do dialect (schema.ts)<br/>e a gramática única"]
  M0 -- "representado por" --> M1
  M1 -- "conforme a" --> M2
  M2 -- "conforme a" --> M3
  EXT -- "estende" --> M2
  M1 -. "e obedece também a" .-> EXT
```

No projeto, o metamodel é a linguagem-base: **iStar 2.0** (ou KAOS, GRL, NFR, Tropos), com seus goals, tasks, resources, qualities e ligações. A `definition.ts` não é um metamodel novo: ela é uma extensão do metamodel de iStar 2.0, como um profile é uma extensão do metamodel da UML. Ela acrescenta as propriedades tipadas, e às vezes novos element kinds, que um engine requer. Um modelo de objetivo conforma a iStar 2.0 e, além disso, obedece à definição do engine escolhido.

Os mesmos níveis, em trechos do repositório:

```ts
// papel de M3: o que qualquer definição pode dizer (packages/dialect/src/schema.ts)
export type ValueConfig =
  | { type: 'int'; min?: number; max?: number }
  | { type: 'number'; min?: number; max?: number }
  | { type: 'text' }
  | { type: 'bool' }
  | { type: 'refList'; kind: DialectKind }
  | { type: 'formula'; language: string; symbols?: FormulaSymbols }
  | { type: 'pairList'; value: 'int' | 'number' | 'text' }
  // ... enum, assertion, expression, reference, nameList e outros
```

```ts
// M2 e a sua extensão: os element kinds de KAOS e as propriedades que o dialect declara
// (packages/lib/src/dialects/kaos/index.ts)
'kaos.BehavioralGoal': element('G', { fill: FILL }),
'kaos.Agent': element('A', { fill: FILL }),
'kaosObstacles.Obstacle': element('O', { fill: FILL }),

Type: ['Achieve', 'Cease', 'Maintain', 'Avoid', 'Optimize', 'softgoal'],   // as opções do enum Type de um goal
```

```json
// M1: um elemento de um modelo (examples/sleec/goalModel-sleec2.txt)
{ "text": "T5: Track Vital Signs", "type": "istar.Task",
  "customProperties": { "TriggeringEvent": "PatientAsleep", "TemporalConstraint": "300 seconds" } }
```

Ler de cima para baixo: `schema.ts` diz que existe um value type `int` com `min`; uma definição usa esse tipo em uma propriedade; um modelo escreve um valor para ela; o validador confere o valor contra o tipo.

Há dois sentidos de "é instância de", e confundi-los é o erro mais comum de quem começa: o **linguístico** (este elemento foi escrito com esta construção da linguagem: `G1` é uma `goal`) e o **ontológico** (este objeto é um exemplo deste conceito: o robô r2 é um `Robô`).

**Leitura (cerca de 1h30; mais 2h se fizer a opcional).**
1. Atkinson e Kühne, *Model-driven development: a metamodeling foundation* (IEEE Software, 2003), 7 páginas, dificuldade média. [PDF aberto](https://homepages.ecs.vuw.ac.nz/~tk/publications/papers/mda-foundation.pdf) · [atkinson2003](#referências)
2. Para saber como o MOF e o Ecore declaram o tipo de um atributo, veja as referências [mof2019](#referências) e [emfdoc](#referências).
3. Opcional, difícil: Kühne, *Matters of (meta-)modeling* (SoSyM, 2006), 14 páginas com notação formal. [PDF aberto](https://homepages.ecs.vuw.ac.nz/~tk/publications/papers/kuehne-matters.pdf) · [kuhne2006](#referências)

**Atividade.** Escolha um engine e preencha a tabela M0 a M3 com arquivos reais do repositório e um exemplo de `examples/`. Faça duas vezes: para o engine `sleec` de hoje (metamodel: iStar 2.0; definição: `packages/lib/src/engines/sleec/definition.ts`; modelo: `examples/sleec/`) e para um engine KAOS (metamodel: KAOS; dialect: `packages/lib/src/dialects/kaos/index.ts`; modelo: `examples/kaos/`). Depois escreva um erro de conformidade de propósito em cada modelo e compare o que o workbench mostra nos dois.

**Verifique.** (a) Qual é o metamodel de um modelo de objetivo no projeto? O que a `definition.ts` é em relação a ele? E `schema.ts`? (b) Dê um exemplo de instanciação linguística e um de ontológica no projeto. (c) Quem verifica a conformidade no goal-controller?

---

## Módulo 4: estender uma linguagem com element kinds e propriedades tipadas

**Ao final você sabe:** o que são profile, stereotype, tagged value, constraint e mark, e reconhece cada um em uma definição.

**Conceitos.** Há dois jeitos de adaptar uma linguagem de modelagem: mexer no metamodel dela (**heavyweight extension**) ou anotar por cima sem alterá-la (**lightweight extension**). O mecanismo padrão de lightweight extension é o **UML profile**:

- **stereotype**: um novo element kind, derivado de um existente;
- **tagged value**: uma propriedade tipada desse stereotype;
- **constraint** (em geral escrita em OCL): uma regra que os tipos não conseguem expressar.

A MDA 1.0.1 tem uma ideia vizinha, as **marks**: informações postas em elementos do modelo para orientar uma transformação, válidas só em certos element kinds e que podem ser tipadas e restringidas. Uma `definition.ts` é isso para iStar 2.0:

```mermaid
flowchart LR
  subgraph PU["UML profile"]
    ES["Stereotype"] --> VE["Tagged value<br/>(com tipo)"]
    ES --> RE["Constraint (OCL)"]
  end
  subgraph DEF["definition.ts"]
    TE["Element kind<br/>goal, task, resource, quality"] --> PR["Propriedade<br/>chave + value type"]
    PR --> VN["Named check"]
    PR --> AP["Aplicabilidade<br/>applies / required<br/>when chave = valor"]
  end
  ES -. "corresponde a" .- TE
  VE -. "corresponde a" .- PR
  RE -. "corresponde a" .- VN
  AP -. "sem par nas fontes lidas" .- X["?"]
```

Cada caixa do lado direito, em código real:

```ts
// element kind (packages/lib/src/dialects/kaos/index.ts; no arquivo a chave é a constante OPERATION)
'kaosOperations.Operation': element('OP', { fill: FILL }),

// propriedade com value type enum: as opções são verificadas
Priority: vocabulary('Priority', 'how much it matters, against the others: high, medium, low'),

// propriedade com value type formula: os nomes da condição são verificados contra o modelo
condition('ReqPre', 'its required precondition for the requirement: when it may be applied'),
```

```ts
// aplicabilidade e named check (packages/lib/src/engines/mutrose/definition.ts)
const isAchieve = { when: { key: 'GoalType', equals: 'Achieve' } } as const;

ocl('AchieveCondition', {
  applies: isAchieve,                          // só vale quando GoalType = Achieve
  required: isAchieve,                         // e então é obrigatória
  notApplying: 'Only read when GoalType is Achieve (it is {GoalType})',
  check: 'mutrose.goal.achieveCondition',      // named check: implementado no engine
}),
```

Compare com a propriedade equivalente no `sleec` de hoje, em que nada disso é dito:

```ts
{ key: 'Condition', value: { type: 'text' }, help: 'its SLEEC Condition' }
```

A caixa **Aplicabilidade** não tem par do lado do profile. Nas fontes que lemos não achamos equivalente direto para "esta propriedade só vale quando aquela outra tem tal valor", nem para um tipo que depende do valor de outra propriedade. Isso é resultado de busca, não prova de ausência; veja o módulo 6.

Os value types que uma definição pode usar (tabela completa em `adding-an-engine.md`, seção 2.2):

| Tipo | Exemplo de valor | Para quê |
| --- | --- | --- |
| `enum` (aberto ou fechado) | `high` | uma escolha entre opções |
| `int`, `number` (com faixa) | `30` | quantidades |
| `bool`, `text` | `true`, `r2` | sinalizadores, texto livre |
| `assertion` | `battery > 20 & !charging` | condição cujos nomes devem existir no modelo |
| `expression` | `0.5 + 0.9 * previous(t)` | expressão numérica |
| `refList` | `G2, G5` | referências a elementos de certo tipo |
| `pairList`, `nameList` | `speed:3, mode:2` | listas de pares ou de nomes |
| valor condicional | `initialValue` é `int` ou `bool` conforme `type` | tipo que depende de outra propriedade |

**Leitura (cerca de 3h).**
1. OMG, *MDA Guide 1.0.1* (2003): só a seção 3.4, sobre marks. A versão 2.0 retirou essa seção. [PDF aberto](https://www.omg.org/cgi-bin/doc?omg/03-06-01.pdf) · [mda2003](#referências)
2. Langer, Wieland, Wimmer e Cabot, *EMF Profiles: a lightweight extension approach for EMF models* (JOT, 2012), dificuldade média: como acrescentar stereotypes e tagged values a uma linguagem existente sem tocar no metamodel. [aberto, pelo DOI](https://doi.org/10.5381/jot.2012.11.1.a8) · [langer2012](#referências)
3. Greifenberg, Look, Roidl e Rumpe, *Engineering tagging languages for DSLs* (MODELS 2015), dificuldade média: um esquema tipado de etiquetas do qual se geram a linguagem de etiquetas e suas verificações. É o desenho publicado mais próximo de "no arquivo é tudo texto, a definição dá o tipo". [PDF aberto](https://arxiv.org/pdf/1606.05112) · [greifenberg2015](#referências)
4. Gonçalves, Araújo e Castro, *Supporting creation of new iStar extensions through a process* (CBSoft 2020), 15 páginas, fácil: o que dá errado quando se estende iStar à mão (a maioria dos artigos de extensão não traz regras de boa formação). [PDF aberto](https://sol.sbc.org.br/index.php/cbsoft_estendido/article/download/14627/14472) · [goncalves2020c](#referências)

**Atividade.** Pegue a definição `mission` (em `adding-an-engine.md`, seção 2). No papel, escreva o UML profile equivalente: stereotypes, tagged values com tipo, constraints. Marque o que não coube. Depois abra `packages/lib/src/engines/mutrose/definition.ts` (linhas 22 e 23, `isAchieve` e `isQuery`), ache as propriedades cuja aplicabilidade depende de `GoalType` e diga o que um profile precisaria ter para expressar isso. Por fim, olhe a definição do `sleec` (`packages/lib/src/engines/sleec/definition.ts`): todas as propriedades são `text`. Escolha três e diga, pela tabela de value types acima, que tipo cada uma deveria ter; você vai retomar isso no módulo 7.

**Verifique.** (a) Diferença entre lightweight e heavyweight extension, com um exemplo de cada. (b) O que é uma mark na MDA 1.0.1 e por que ela se parece com uma propriedade da definição? (c) Que problema Greifenberg aponta nos valores de stereotypes? (d) Quando usar um named check em vez de um value type?

---

## Módulo 5: uma definição, várias ferramentas derivadas

**Ao final você sabe:** por que a definição é dados e não código, o que é derivado dela e que problema isso evita.

**Conceitos.** Um **language workbench** é um ambiente em que se define uma linguagem (seu esquema ou sintaxe abstrata, seus editores, seus geradores) em um só lugar. A ideia central é o **single-sourcing**: escreve-se a definição uma vez e as ferramentas são derivadas dela. O problema que isso evita tem nome na literatura: partes redundantes de uma definição se dessincronizam, e o tipo e a validação "precisam ficar em sincronia".

No goal-controller a definição é um objeto de dados congelado (`defineDialect` o verifica e o congela). Como é dado, vários observadores independentes podem lê-lo:

```mermaid
flowchart LR
  D["definition.ts<br/>(dados)"]
  D --> P["Configuração do leitor<br/>operadores habilitados, prefixos"]
  D --> V["Validador<br/>cada valor contra o seu tipo;<br/>named checks"]
  D --> E["Editor<br/>campos do inspetor, autocompletar,<br/>avisos, dicas"]
  D --> T["Tipos TypeScript<br/>ler uma propriedade não declarada<br/>não compila"]
  D --> K["Chaves do mapper<br/>propertyKeys()"]
  P -.- L1["precedente: language workbenches<br/>(Fowler; Erdweg et al.)"]
  E -.- L2["precedente: Eugenia;<br/>formulários derivados"]
  V -.- L3["precedente: JSON Schema + OCL<br/>(Colantoni et al.)"]
  T -.- L4["precedente: type providers; zod"]
```

O que "derivado" quer dizer, em código. As chaves do mapper saem da definição:

```ts
// packages/lib/src/engines/sleec/mapper.ts
export const SLEEC_GOAL_KEYS = propertyKeys(sleec, 'goal');
export type SleecGoalKey = (typeof SLEEC_GOAL_KEYS)[number];
// 'Type' | 'Source' | 'Class' | 'NormPrinciple' | 'Proxy' | 'AddedValue' | 'Condition' | 'Event' | 'ContextEvent'
```

E o tipo TypeScript de cada propriedade sai do seu value type. Em um teste do projeto (`packages/goal-tree/test/mapper/props.test.ts`), um `int` chega como `number`, um enum como a união das suas opções, um `refList` como `string[]`, e ler uma chave que o element kind não declara não compila:

```ts
const retries: number | null | undefined = props.maxRetries;          // int
const type: 'achieve' | 'maintain' | null | undefined = props.type;   // enum
const dependsOn: string[] | undefined = props.dependsOn;              // refList
// @ts-expect-error a task's key
void props.optional;                                                   // não é de um goal: erro de compilação
```

No `sleec` de hoje, como tudo é `text`, o mapper só recebe `string`: `TemporalConstraint` é `"300 seconds"`, não um número com uma unidade. Tipar a definição muda o que o template recebe, sem escrever um parser.

**Leitura (cerca de 2h).**
1. Fowler, *Language workbenches: the killer-app for domain specific languages?* (2005), artigo web, fácil. [aberto](https://martinfowler.com/articles/languageWorkbench.html) · [fowler2005](#referências). O levantamento que veio depois: [erdweg2013](#referências).
2. Leia os resumos de: Kolovos et al., *Eugenia* (SoSyM, 2017) [kolovos2017](#referências), que deriva um editor gráfico de um metamodel anotado e relata o custo (as anotações poluem o metamodel); e Colantoni et al. (MODELS 2021) [colantoni2021](#referências), que define a linguagem como dados em JSON Schema e deixa as regras entre propriedades para uma linguagem de constraints.
3. Tipos estáticos a partir de um esquema: [syme2012](#referências) (type providers de F#) e [zoddocs](#referências); depois a página de inferência de tipos da documentação do zod.

**Atividade.** Em um ramo seu, troque o value type de uma propriedade do `sleec` (por exemplo `Type` de um goal, de `text` para um `enum` com Achieve, Maintain e Avoid). Recompile (`pnpm run build:lib`) e observe, sem escrever mais nada: o campo do inspetor que vira uma lista de opções, o erro quando o valor é inválido, e o tipo que muda no mapper. Desfaça ao final; não abra pull request com isso.

**Verifique.** (a) O que significa "single-sourcing"? (b) Que custo Eugenia relata por pôr anotações no metamodel, e onde a nossa definição corre o mesmo risco? (c) Por que uma definição que é dado permite mais de um consumidor? (d) Em Colantoni, o que fica no esquema e o que vai para a linguagem de constraints? Qual é a divisão correspondente na nossa definição?

---

## Módulo 6: o que há de novo

**Ao final você sabe:** para onde MDE está indo desde 2021, o que disso toca o model stage e o que a nossa definição faz que não achamos na literatura.

**Conceitos.** As leituras dos módulos 1 a 5 são de 2003 a 2017. A área mudou desde então, em cinco direções:

1. **LLMs em modelagem.** Os levantamentos recentes separam duas frentes: usar LLMs para tarefas de MDE (LLM4MDE: gerar modelos, completar, transformar) e usar MDE para construir sistemas com LLMs (MDE4LLM). A maior parte do trabalho gera modelos; a engenharia de DSLs e de metamodels continua marginal. Os primeiros experimentos com ChatGPT e UML relataram deficiências sintáticas e semânticas.
2. **Geração restrita pela definição da linguagem.** Um modelo gerado por LLM pode satisfazer a gramática e ainda violar o metamodel ou as suas constraints. Trabalhos de 2025 e 2026 (ainda preprints) usam a definição da linguagem para restringir a geração em três camadas: gramática, metamodel, regras de boa formação. É a direção mais próxima do nosso model stage.
3. **Low-code e vibe modelling.** Plataformas low-code só contam como model-driven quando seus modelos conformam a uma linguagem ou metamodel definido explicitamente. Em vibe modelling, o LLM produz o modelo e templates baseados em regras produzem o código: o modelo fica no meio, verificável.
4. **Ferramentas na web e blended modelling.** Editores no navegador, protocolos que separam o editor do servidor de linguagem (LSP, GLSP) e blended modelling: uma única sintaxe abstrata com notação gráfica e textual ao mesmo tempo.
5. **Roteiros da área.** Os autores perguntam se ainda há lugar para modelos em processos altamente automatizados, e respondem com digital twins, sistemas com IA e a combinação de MDE com DevOps.

```mermaid
flowchart LR
  subgraph Y1["2003 a 2010: fundamentos"]
    A1["MDA Guide, MOF"] --> A2["metamodelling:<br/>M0 a M3"] --> A3["UML profiles"]
  end
  subgraph Y2["2010 a 2020: ferramentas"]
    B1["language workbenches"] --> B2["editores derivados<br/>do metamodel"] --> B3["LSP, editores na web,<br/>blended modelling"]
  end
  subgraph Y3["2021 a 2026: o que há de novo"]
    C1["low-code como MDE"] --> C2["LLMs geram modelos"] --> C3["geração restrita por<br/>gramática + metamodel<br/>+ constraints"]
  end
  Y1 --> Y2 --> Y3
```

**O que isso tem a ver com a nossa definição.** As três camadas da direção 2 correspondem a três partes de uma `definition.ts`:

```mermaid
flowchart LR
  subgraph LIT["Geração restrita (2025 e 2026)"]
    L1["gramática"]
    L2["metamodel"]
    L3["regras de boa formação"]
  end
  subgraph DEF["definition.ts"]
    D1["operadores habilitados<br/>da linguagem única"]
    D2["element kinds e<br/>propriedades com value type"]
    D3["named checks"]
    D4["aplicabilidade e value type<br/>condicionais"]
    D5["editor, validador e tipos TypeScript<br/>derivados da mesma definição"]
  end
  L1 -.- D1
  L2 -.- D2
  L3 -.- D3
  D4 -. "sem par nas fontes lidas" .- N1["?"]
  D5 -. "pares existem; os quatro juntos, não achamos" .- N2["?"]
```

**O que é novo no nosso projeto em relação ao que lemos.** Três pontos, todos resultado de busca e não prova de ausência; nenhum passou por uma revisão de prior art:

- uma propriedade cuja aplicabilidade ou cujo tipo depende do valor de outra (`applies: { when: … }`, valor condicional);
- um catálogo de value types que inclui condições cujos nomes são resolvidos contra element kinds e variáveis do modelo;
- uma única definição, como dados, da qual saem a configuração do leitor, o editor, a validação e os tipos estáticos da linguagem hospedeira. Pares existem na literatura (editor e validação; tipos e validação); os quatro juntos, não achamos.

Uma hipótese aberta, ainda não testada no repositório: derivar da definição o esquema que restringe um LLM ao gerar modelos de objetivo. Nenhum trabalho encontrado faz isso a partir de uma definição como a nossa.

**Leitura (cerca de 3h).**
1. Di Ruscio, Kolovos, de Lara, Pierantonio, Tisi e Wimmer, *Low-code development and model-driven engineering: two sides of the same coin?* (SoSyM, 2022), 11 páginas, fácil. [PDF aberto](https://eprints.whiterose.ac.uk/id/eprint/183381/1/DiRuscio2022_Article_Low_codeDevelopmentAndModel_dr.pdf) · [diruscio2022](#referências)
2. Cabot, *Vibe modeling: challenges and opportunities* (ER 2025 Workshops), 14 páginas, fácil. [PDF aberto](https://arxiv.org/pdf/2507.23120) · [cabot2025vibe](#referências)
3. Burgueño, Di Ruscio, Sahraoui e Wimmer, *Automation in model-driven engineering: a look back, and ahead* (ACM TOSEM, 2025): só as seções 1 e 3.1, cerca de 6 páginas, dificuldade média. [PDF aberto](https://arxiv.org/pdf/2405.18539) · [burgueno2025](#referências)
4. Chen, Babikian e Hernández López, *Metamodel-guided LLM decoding for consistent DSL generation* (preprint, arXiv, 2026), 12 páginas, dificuldade média; leia depois do módulo 3. [PDF aberto](https://arxiv.org/pdf/2610.29749) · [chen2026memodecode](#referências)
5. Para o panorama de LLMs em MDE, o artigo de Di Rocco et al. (SoSyM, 2025): [dirocco2025](#referências). O relato com ChatGPT e UML (Cámara et al., SoSyM, 2023) só foi lido pelo resumo e a cópia aberta que tínhamos não abre mais: [DOI](https://doi.org/10.1007/s10270-023-01105-5) · [camara2023](#referências).

Sobre aprender MDE: um levantamento com 47 professores aponta ferramentas imaturas ou complexas e a abstração como as duas maiores dificuldades ([ciccozzi2018](#referências), [PDF aberto](https://ris.utwente.nl/ws/files/248000084/Ciccozzi2018how.pdf)). Se uma ferramenta travar você, isso é esperado; peça ajuda cedo.

**Atividade.** Peça a um LLM que escreva um modelo de objetivo para a definição `mission`, dando a ele só uma descrição em texto do domínio. Valide o resultado no workbench e classifique cada erro em uma das três camadas (gramática, metamodel, regra de boa formação). Repita dando ao LLM a definição. Escreva uma página: o que mudou, e que parte da definição mais ajudou.

**Verifique.** (a) Qual a diferença entre LLM4MDE e MDE4LLM? (b) Segundo Di Ruscio et al., quando uma plataforma low-code é model-driven? (c) Por que um modelo que satisfaz a gramática ainda pode estar errado? (d) Cite um dos três pontos em que a nossa definição vai além do que lemos e diga por que isso é hipótese e não fato estabelecido.

---

## Módulo 7: KAOS no engine, e de sleec-istar a sleec-kaos

**Ao final você sabe:** quais element kinds de KAOS o projeto já tem, como o engine SLEEC lê hoje um modelo iStar, por que as suas propriedades são texto e como cada uma poderia ser tipada sobre KAOS. Este módulo prepara diretamente o seu trabalho.

### O engine SLEEC hoje (sleec-istar)

SLEEC são regras sociais, legais, éticas, empáticas e culturais para agentes autônomos, da forma "quando um evento ocorre e uma condição vale, então uma resposta, dentro de um prazo, a menos que...". O engine `sleec` lê um modelo iStar e, para cada task, gera quatro regras (cinco quando há um obstáculo). O template monta cada regra colando o texto das propriedades da task (`packages/lib/src/engines/sleec/template/rules.ts`):

```
Rule T1_1 when <TriggeringEvent> and <PreCond> then StartT1
Rule T1_2 when StartT1 then PursuingT1 within 5 seconds
Rule T1_3 when PursuingT1 then StopT1 within <TemporalConstraint>
Rule T1_4 when StopT1 and <PostCond> then AchievedT1 unless (not <PostCond>) then ReportFailureT1
Rule T1_5 when PursuingT1 and <ObstacleEvent> then StopT1        (só se ObstacleEvent estiver preenchido)
```

A definição do engine (`packages/lib/src/engines/sleec/definition.ts`) declara todas as propriedades com o mesmo value type, `text`:

```ts
const texts = (keys) => keys.map((key) => ({ key, value: { type: 'text' }, help: `its SLEEC ${key}` }));

export const sleec = {
  name: 'SLEEC',
  properties: {
    goal: texts(['Type', 'Source', 'Class', 'NormPrinciple', 'Proxy', 'AddedValue', 'Condition', 'Event', 'ContextEvent']),
    task: texts(['PreCond', 'TriggeringEvent', 'TemporalConstraint', 'PostCond', 'ObstacleEvent']),
    quality: texts(['NormPrinciple', 'Proxy']),
  },
};
```

Lembre do módulo 4: `text` é o último recurso, porque nada é verificado. O que isso custa aqui:

```mermaid
flowchart LR
  subgraph HOJE["Hoje: tudo é text"]
    A1["TriggeringEvent = PatientAslep<br/>(erro de digitação)"] --> A2["validador: aceita"] --> A3["template: cola o texto na regra"] --> A4["erro aparece só na<br/>ferramenta SLEEC, ou nunca"]
  end
  subgraph TIPADO["Com value types"]
    B1["TriggeringEvent = PatientAslep"] --> B2["validador: não existe<br/>um event com esse nome"] --> B3["erro no editor,<br/>antes de gerar"]
  end
```

- Um nome de evento errado, um `300 secs` no lugar de `300 seconds`, um `Achive` no lugar de `Achieve`: tudo passa pelo validador e vai parar na saída.
- A regra "toda task precisa de PreCond, TriggeringEvent, PostCond e TemporalConstraint" existe, mas está em código no mapper (`required(...)` em `mapper.ts`, que lança um erro na geração), não na definição. O editor não sabe dela.
- As condições (`(not {purposeProtocolInformed})`) citam nomes que não são declarados em lugar nenhum do modelo; ninguém verifica se existem.

### KAOS no projeto

KAOS é a outra linguagem-base com mais suporte no projeto. O seu dialect está em `packages/lib/src/dialects/kaos/index.ts` e o metamodel em `packages/lib/src/dialects/kaos/metamodel.ts`. Os engines kaosdoc, kaosprop, kaosexpert, kaosres e kaossim leem modelos KAOS; kaosdoc usa o dialect `kaos` como está, os outros o estendem com as suas propriedades. Exemplos em `examples/kaos/`.

Os element kinds de KAOS são mais ricos que os de iStar, e é isso que interessa para SLEEC:

```mermaid
flowchart TD
  G["BehavioralGoal (G)<br/>Type: Achieve, Cease, Maintain, Avoid"] -- "refinement (and)" --> R["goal folha:<br/>requirement ou expectation"]
  SG["Softgoal (G)"]
  O["Obstacle (O)"] -- "obstruction" --> R
  AG["Agent (A)"] -- "responsibility" --> R
  OP["Operation (OP)<br/>DomPre, DomPost"] -- "operationalisation<br/>ReqPre, ReqTrig, ReqPost" --> R
  AG -- "performance" --> OP
  EV["Event (EV)"] -- "cause (Delay)" --> OP
  OP -- "monitoring / control" --> EN["Entity (EN)<br/>Attributes"]
```

Três coisas que o dialect `kaos` já faz e que o `sleec` não faz:

- **Vocabulários como enum.** `Type`, `Category`, `Priority` e outros são enums com as opções da literatura de KAOS; um valor fora da lista é um problema no editor.
- **Condições verificadas.** `FormalSpec`, `DomPre`, `DomPost`, `ReqPre`, `ReqTrig` e `ReqPost` têm o value type `formula`, verificado contra os predicates, entities e associations que o próprio modelo declara.
- **Regras entre elementos na definição.** Um agent que executa uma operation que operacionaliza um requirement precisa ser responsável por ele; isso está declarado no dialect (`closures`) e vira um erro no modelo.

As três, no código do dialect (`packages/lib/src/dialects/kaos/index.ts`):

```ts
// 1. vocabulário como enum
export const KAOS_VOCABULARIES = {
  Type: ['Achieve', 'Cease', 'Maintain', 'Avoid', 'Optimize', 'softgoal'],
  Priority: ['high', 'medium', 'low'],
  // ...
};
const vocabulary = (vocabularyKey, help, key = vocabularyKey) =>
  property.enum(key, ['', ...KAOS_VOCABULARIES[vocabularyKey]], { help });

// 2. condição verificada contra o que o modelo declara
const condition = (key, help) =>
  property.formula(key, 'ltl', { help, symbols: OBJECT_MODEL_SYMBOLS });

// as condições de uma operation para um requirement ficam no link, não no elemento
'kaosOperations.OperationalisationLink': [
  condition('ReqPre',  'its required precondition for the requirement: when it may be applied'),
  condition('ReqTrig', 'its required trigger condition for the requirement: when it must be applied (its domain precondition holding)'),
  condition('ReqPost', 'its required postcondition for the requirement: what must hold after it'),
],

// 3. regra entre elementos, declarada como dado
closures: [{
  path: ['kaosOperations.PerformanceLink', 'kaosOperations.OperationalisationLink'],
  closedBy: 'kaos.ResponsibilityAssignment',
  severity: 'error',
  message: '{start} performs {via}, which operationalises {end}, but is not responsible for it: assign {end} to {start}',
}],
```

Compare `ReqPre`, `ReqTrig` e `ReqPost` com `PreCond`, `TriggeringEvent` e `PostCond` do `sleec`: são os mesmos três papéis, mas em KAOS eles têm tipo e lugar no metamodel.

### De sleec-istar a sleec-kaos

O seu trabalho é definir o que um modelo KAOS precisa ter para gerar SLEEC: uma definição construída sobre o dialect `kaos`. A pergunta para cada propriedade do `sleec` de hoje é: isso continua sendo uma propriedade (e com que value type), ou em KAOS já existe um element kind ou um link que diz a mesma coisa?

```mermaid
flowchart LR
  subgraph I["sleec-istar (hoje)"]
    IG["Goal<br/>Type, Class, NormPrinciple, ..."]
    IQ["Quality<br/>NormPrinciple, Proxy"]
    IT["Task<br/>PreCond, TriggeringEvent,<br/>TemporalConstraint, PostCond,<br/>ObstacleEvent"]
  end
  subgraph K["sleec-kaos (a definir)"]
    KG["BehavioralGoal"]
    KS["Softgoal"]
    KO["Operation + operationalisation<br/>ReqPre, ReqTrig, ReqPost"]
    KE["Event"]
    KB["Obstacle + obstruction"]
    KA["Agent + responsibility"]
  end
  IG -.-> KG
  IQ -.-> KS
  IT -.-> KO
  IT -. "TriggeringEvent" .-> KE
  IT -. "ObstacleEvent" .-> KB
  KA -. "novo: quem responde pela regra" .-> KO
```

A tabela abaixo usa os valores do exemplo `examples/sleec/goalModel-sleec2.txt`. A última coluna traz **candidatos**, não a resposta: decidir e justificar cada linha é parte do trabalho, e as decisões de sintaxe se fecham com o orientador.

| Propriedade hoje | Em | Valor no exemplo | Hoje | Candidato em sleec-kaos |
| --- | --- | --- | --- | --- |
| `Type` | goal | `Achieve` | `text` | já existe em KAOS: `Type`, enum (Achieve, Cease, Maintain, Avoid, ...) |
| `Source` | goal | `Healthcare and data-protection regulations (e.g., GDPR); ...` | `text` | já existe em KAOS: `Source`, `text` (texto livre de fato) |
| `Class` | goal | `Ethical; Legal; Social` | `text` | lista de opções fechadas: Social, Legal, Ethical, Empathetic, Cultural |
| `NormPrinciple` | goal, quality | `Autonomy; Privacy` | `text` | lista de opções abertas (os princípios conhecidos, aceitando outros) |
| `Proxy` | goal, quality | `ConsentStatus ∈ {Full, Partial, Withdrawn}` | `text` | uma medida declarada, com nome e tipo: em KAOS, um atributo de uma Entity (`Attributes`, pairList) |
| `AddedValue` | goal | `Preserved patient autonomy and ...` | `text` | `text` |
| `Condition` | goal | `(not {purposeProtocolInformed})` | `text` | condição com nomes resolvidos contra o que o modelo declara (`formula` ou `assertion`) |
| `Event`, `ContextEvent` | goal | `StartInformPurposeandProtocol` | `text` | `reference` a um element kind Event |
| `TriggeringEvent` | task | `PatientAsleep` | `text` | um Event ligado à Operation (link cause), ou `ReqTrig` |
| `PreCond` | task | `(not {purposeProtocolInformed})` | `text` | `ReqPre` no link de operationalisation (`formula`) |
| `PostCond` | task | `{dataCollected}` | `text` | `ReqPost` no link de operationalisation (`formula`) |
| `TemporalConstraint` | task | `300 seconds` | `text` | um número com mínimo e uma unidade de uma lista fechada (seconds, minutes, hours, days) |
| `ObstacleEvent` | task | `AchievedObtainConsentPartialTracking` | `text` | um Obstacle com um link de obstruction, no lugar de uma propriedade |
| obrigatoriedade das quatro propriedades da task | mapper | lança erro na geração | código | `required: 'always'` na definição |

Antes e depois, para as propriedades de uma task. Hoje:

```ts
// packages/lib/src/engines/sleec/definition.ts
task: texts(['PreCond', 'TriggeringEvent', 'TemporalConstraint', 'PostCond', 'ObstacleEvent'] as const),

// packages/lib/src/engines/sleec/mapper.ts: a obrigatoriedade, em código
const REQUIRED_TASK_KEYS = ['PreCond', 'TriggeringEvent', 'PostCond', 'TemporalConstraint'] as const;
// ...
throw new Error(`Task "${taskName}" is missing required SLEEC properties: ${missing.join(', ')}. ...`);
```

Um esboço do depois, com os helpers que o projeto já tem (não compilado; chaves, opções e o lugar de cada propriedade são decisões do trabalho):

```ts
const { enum: choice, int } = property.for<SleecKaosCheckName>();

// PreCond, TriggeringEvent e PostCond não aparecem: são ReqPre, ReqTrig e ReqPost,
// que o dialect kaos já declara no link de operationalisation, como formula.
// ObstacleEvent não aparece: é um Obstacle ligado por obstruction.

int('TemporalConstraint', { min: 1, required: 'always', help: 'prazo para a resposta' }),
choice('TemporalUnit', ['seconds', 'minutes', 'hours', 'days'], { required: 'always' }),
```

O que muda para quem modela: `300 secs` deixa de ser aceito; o inspetor mostra um campo numérico e uma lista de unidades; a falta do prazo aparece no editor, não como exceção na geração; e o template recebe um `number` e uma unidade, não um texto para colar.

Há três jeitos de melhorar um `text`, do mais simples ao mais forte:

```mermaid
flowchart TD
  T["uma propriedade text"] --> Q1{"O valor é mesmo<br/>texto livre?"}
  Q1 -- "sim" --> K1["fica text<br/>(Source, AddedValue)"]
  Q1 -- "não" --> Q2{"KAOS já tem um element kind<br/>ou link que diz isso?"}
  Q2 -- "sim" --> K3["3. use o metamodel:<br/>a propriedade vira elemento ou link<br/>(ObstacleEvent → Obstacle + obstruction)"]
  Q2 -- "não" --> Q3{"O valor cita algo<br/>que o modelo declara?"}
  Q3 -- "sim" --> K2["2. reference, formula ou assertion:<br/>o nome precisa existir<br/>(Event, Condition)"]
  Q3 -- "não" --> K4["1. value type mais preciso:<br/>enum, int com faixa, lista<br/>(Class, TemporalConstraint)"]
```

Nem tudo cabe nos value types que existem hoje. Uma lista de opções fechadas (`Class`) e uma duração com unidade (`TemporalConstraint`) não têm um value type próprio: dá para aproximar (um `nameList` com um named check; duas propriedades, número e unidade) ou propor um value type novo. Registrar onde os tipos atuais não bastam é um resultado do trabalho, não um defeito dele.

O jeito de construir sobre um dialect existente está em `packages/lib/src/engines/nfrprop/definition.ts`, que é o dialect `nfr` com uma propriedade a mais. Um esboço para o seu caso (não compilado; os nomes são provisórios):

```ts
import { defineDialect, property } from '@goal-controller/dialect';
import { kaos } from '../../dialects/kaos';

export const sleecKaos = defineDialect({
  ...kaos,
  id: 'sleeckaos',
  name: 'SLEEC (KAOS)',
  properties: {
    ...kaos.properties,
    'kaos.BehavioralGoal': [
      ...kaos.properties['kaos.BehavioralGoal'],
      // as propriedades SLEEC de um goal, cada uma com o seu value type
    ],
  },
  propertyLineOrder: [...kaos.propertyLineOrder /* , as chaves novas */],
});
```

**Leitura (cerca de 4h).**
1. KAOS, pelo tutorial transcrito no repositório: `docs/papers/respectit-kaos-tutorial.md`, seções 3.3 (responsibility model), 3.4 (object model), 3.5 (operation model) e o glossário 6.2.
2. Operations e as condições ReqPre, ReqTrig e ReqPost: `docs/papers/letier-fse02-icse02.md`, o segundo artigo (Letier e van Lamsweerde, *Deriving operational software specifications from system goals*, FSE 2002) · [letier2002](#referências). Os artigos de origem de KAOS: [dardenne1993](#referências), [lamsweerde2001](#referências).
3. SLEEC: [townsend2022](#referências) (de princípios normativos a regras), [getiryaman2025](#referências) (especificação, validação e verificação de requisitos SLEEC) e [feng2024](#referências) (análise de regras SLEEC).
4. No código: `packages/dialect/docs/frameworks.md` (seção "Dialects") e `packages/dialect/docs/adding-an-engine.md`, seção 2.7 (um engine de outro framework). Depois o dialect `kaos` inteiro, devagar.

**Atividade.** (1) Gere SLEEC a partir de `examples/sleec/goalModel-sleec2.txt` no workbench e encontre, na saída, de qual propriedade veio cada pedaço de uma regra. (2) Introduza três erros no modelo (um nome de evento errado, uma unidade de tempo inválida, um `Type` inexistente) e anote quais o validador pega hoje. (3) No papel, redesenhe em KAOS uma task do exemplo com tudo o que a cerca: o goal, o requirement, o agent responsável, a operation, o event que a dispara, o obstacle. (4) Complete a tabela acima com a sua decisão e uma frase de justificativa por linha.

**Verifique.** (a) Por que o validador aceita hoje um `TriggeringEvent` com erro de digitação? (b) Onde está hoje a regra das quatro propriedades obrigatórias, e onde ela deveria estar? (c) Dê uma propriedade do `sleec` que em KAOS vira um element kind ou um link, e explique por que isso é melhor que tipar a propriedade. (d) Cite duas coisas que o dialect `kaos` já verifica e o `sleec` não. (e) Qual é o metamodel do seu trabalho, e o que a sua definição é em relação a ele?

---

## Módulo 8: projeto, a definição sleec-kaos

**Entrega.** A definição que diz o que um modelo KAOS precisa ter para gerar SLEEC, construída sobre o dialect `kaos`; o exemplo de `examples/sleec/` reescrito como modelo KAOS em conformidade com ela; testes; e um relatório de duas páginas. O mapper e o template que geram o SLEEC a partir do modelo KAOS vêm depois e ficam fora desta entrega.

```mermaid
flowchart TD
  A["1. Inventário: toda propriedade<br/>do sleec de hoje e como o template a usa"] --> B["2. Para cada uma: fica propriedade,<br/>ou vira element kind / link de KAOS?"]
  B --> C["3. Para as que ficam: value type,<br/>faixa ou opções"]
  C --> D["4. Quando cada uma se aplica<br/>ou é obrigatória"]
  D --> E["5. O que os tipos não expressam<br/>vira named check"]
  E --> F["6. Escreva a definição<br/>sobre o dialect kaos"]
  F --> G["7. Reescreva o exemplo SLEEC<br/>como modelo KAOS"]
  G --> H{"O validador<br/>aceita o modelo?"}
  H -- "não" --> I["O erro está no modelo<br/>ou na definição?"] --> F
  H -- "sim" --> J["8. Modelos errados de propósito:<br/>cada regra deve produzir um erro"]
  J --> K["9. Relatório"]
```

**Passo a passo.**

1. **Inventário.** Liste cada propriedade de `packages/lib/src/engines/sleec/definition.ts`, um valor real de `examples/sleec/` e o lugar do template em que ela entra (`packages/lib/src/engines/sleec/template/`). Uma propriedade que nenhum template lê não precisa existir.
2. **Propriedade, elemento ou link.** Use o diagrama de decisão do módulo 7. Para cada linha da tabela do módulo 7, escreva a sua decisão. Prefira o que KAOS já tem (um Event, um Obstacle, `ReqPre`) a uma propriedade nova.
3. **Value types.** Preencha antes de programar:

   | element kind ou link de KAOS | Propriedade | value type | Faixa ou opções | Obrigatória? | Aplica-se quando | named check |
   | --- | --- | --- | --- | --- | --- | --- |
   | `kaos.BehavioralGoal` | `Class` | lista de opções fechadas | Social, Legal, Ethical, Empathetic, Cultural | ? | sempre | ? |
   | link de operationalisation | `ReqPre` | `formula` (já existe) | | sempre? | | |

   Para escolher o value type:

   ```mermaid
   flowchart TD
     Q1{"O valor é uma escolha<br/>entre opções conhecidas?"} -- "sim" --> T1["enum<br/>(aberto se outras opções<br/>forem aceitáveis)"]
     Q1 -- "não" --> Q2{"É um número?"}
     Q2 -- "sim" --> T2["int ou number,<br/>com mínimo e máximo"]
     Q2 -- "não" --> Q3{"Cita outros elementos<br/>do modelo?"}
     Q3 -- "um elemento" --> T3["reference<br/>(dos element kinds permitidos)"]
     Q3 -- "em uma condição" --> T4["formula ou assertion"]
     Q3 -- "não" --> Q4{"É verdadeiro ou falso?"}
     Q4 -- "sim" --> T6["bool"]
     Q4 -- "não" --> T7["text<br/>(último recurso:<br/>nada é verificado)"]
   ```

4. **Aplicabilidade.** Para cada propriedade: vale sempre, ou só quando outra tem certo valor (`applies: { when: … }`)? É obrigatória (`required`)? As quatro propriedades que o mapper de hoje exige em código devem aparecer aqui.
5. **Named checks.** Toda regra que envolve duas propriedades ou dois elementos e que nenhum tipo expressa recebe um nome e uma frase dizendo o que verifica (por exemplo: toda operation que gera regras tem um event que a dispara). Implementar um named check é código do engine (`checks.ts`, seção 3.3 de `adding-an-engine.md`); para a entrega basta um implementado e os demais descritos.
6. **Escreva a definição.** Sobre o dialect `kaos`, como `nfrprop` faz sobre `nfr` (esboço no módulo 7; seção 2.7 de `adding-an-engine.md`). Trabalhe em um ramo próprio, em uma pasta nova de `packages/lib/src/engines/`. Não altere o engine `sleec` atual nem `engines/edge/`: o sleec-istar continua funcionando ao lado. `defineDialect` recusa chaves repetidas, condições sobre chaves que não existem, kinds que o framework não tem e nomes de named check desconhecidos: leia os erros, eles fazem parte do aprendizado.
7. **Reescreva o exemplo.** O modelo de `examples/sleec/goalModel-sleec2.txt` como modelo KAOS: os goals, os requirements, os agents, as operations, os events, os obstacles. Use os exemplos de `examples/kaos/` como referência de formato.
8. **Teste.** Um teste de definição com pelo menos: o modelo válido sem diagnósticos, e um modelo errado para cada regra (opção inexistente, valor fora da faixa, propriedade obrigatória ausente, referência a um event que não existe, condição com um nome não declarado), cada um com o diagnóstico esperado. Moldes: `packages/lib/test/engines/cgm/definition.test.ts` e os testes dos engines KAOS em `packages/lib/test/engines/`. Para rodar só a sua área: `pnpm --filter @goal-controller/lib run test:only 'test/engines/<sua-pasta>/**/*.test.ts'`.
9. **Relatório (duas páginas).** (a) A tabela M0 a M3 do seu trabalho, com KAOS como metamodel. (b) A tabela de decisões: para cada propriedade do sleec de hoje, o que ela virou e por quê. (c) O que os value types atuais não conseguiram expressar e o que você propõe. (d) Quais erros o validador pega agora que antes só apareciam na ferramenta SLEEC, ou nunca. (e) Uma das novidades do módulo 6 que mudaria o seu trabalho.

**Critérios.**

| Critério | Atende quando |
| --- | --- |
| Definição mínima | não há propriedade que a geração de SLEEC não use |
| Uso do metamodel | o que KAOS já tem como element kind ou link não foi repetido como propriedade |
| Tipos precisos | nenhum `text` onde um tipo mais restrito serviria; cada `text` que ficou está justificado |
| Conformidade verificada | o modelo válido passa; cada regra tem um modelo errado que falha |
| Vocabulário | o relatório usa corretamente metamodel, conformance, profile, stereotype, tagged value, transformation |
| Posicionamento | o relatório diz o que a definição faz que um UML profile não faz, citando as referências |

Quem terminar cedo pode começar o mapper do modelo KAOS (seção 3 de `adding-an-engine.md`, com `packages/lib/src/engines/kaosdoc/mapper.ts` como molde).

---

## Glossário

Os termos ficam em inglês no texto; aqui está o que cada um quer dizer.

| Termo | Significado aqui |
| --- | --- |
| modelo de objetivo (goal model) | diagrama do que se quer (goals), como (tasks), com o quê (resources) e com que qualidade (qualities) |
| Model-Driven Engineering (MDE) | desenvolver com o modelo como artefato principal, verificado e transformado por ferramentas |
| Model-Driven Architecture (MDA) | a arquitetura de referência do OMG para MDE |
| CIM, PIM, PSM | Computation Independent, Platform Independent e Platform Specific Model: os três viewpoints da MDA |
| model-to-model (M2M), model-to-text (M2T) | os dois tipos de transformação; no projeto, o mapper e o template |
| metamodel | descrição do que um modelo pode conter; aqui, iStar 2.0 (ou KAOS, GRL, ...), que uma definição estende |
| meta-metamodel (MOF) | descrição do que um metamodel e suas extensões podem conter; aqui, `schema.ts` e a gramática |
| conforms to, conformance | o modelo obedece ao metamodel; aqui, o validador não relata nada |
| domain-specific language (DSL) | linguagem pequena, próxima de um problema |
| engine | uma análise do projeto, com suas três etapas: model stage, mapper, template |
| KAOS | linguagem de modelos de objetivo com behavioural goals, softgoals, agents, obstacles, operations, events e entities; o metamodel do seu trabalho |
| requirement, expectation | em KAOS, um goal folha atribuído a um agent do software (requirement) ou do ambiente (expectation) |
| operation, operationalisation | em KAOS, o que um agent executa; o link que diz como uma operation garante um requirement (ReqPre, ReqTrig, ReqPost) |
| obstacle | em KAOS, uma condição que impede um goal |
| SLEEC | regras sociais, legais, éticas, empáticas e culturais para agentes autônomos; a saída do engine `sleec` |
| model stage | a etapa em que se declara, como dados, o que um engine acrescenta ao metamodel de iStar 2.0: a `definition.ts` |
| dialect | a variante de uma linguagem de modelos de objetivo que um engine lê: element kinds, propriedades, operadores |
| element kind | goal, task, resource, quality, ou um tipo que uma extensão acrescenta |
| value type | o que o texto de uma propriedade precisa ser |
| named check | regra que um value type não expressa, citada por nome na definição e implementada no engine |
| profile, stereotype, tagged value, constraint | o mecanismo da UML para estender sem alterar: o pacote de extensões, um novo tipo de elemento, uma propriedade tipada, uma regra |
| mark | na MDA 1.0.1, informação posta em um elemento para orientar uma transformação |
| lightweight, heavyweight extension | anotar por cima da linguagem; alterar o metamodel |
| language workbench | ambiente para definir uma linguagem com seus editores e geradores |
| single-sourcing | uma definição da qual as ferramentas são derivadas |

## Ressalvas

- Parte dos artigos foi lida por inteiro e parte só pelo resumo; as citações usadas na preparação deste guia não foram conferidas uma segunda vez contra os PDFs. Os DOIs foram.
- Livros-texto que serviriam bem a iniciantes (Kleppe et al., *MDA Explained*; Brambilla, Cabot e Wimmer, *Model-Driven Software Engineering in Practice*; Stahl e Völter) não têm cópia aberta. Se preferir um livro, pegue um na biblioteca.
- A introdução usual a UML profiles (Fuentes-Fernández e Vallecillo, 2004) não está nas referências: não foi possível confirmar DOI nem cópia aberta.
- Os dois trabalhos de 2025 e 2026 sobre geração restrita por metamodel são preprints.

## Referências

- **schmidt2006**: Schmidt (2006). *Guest editor's introduction: model-driven engineering*. IEEE Computer 39(2):25–31. [doi](https://doi.org/10.1109/MC.2006.58)
- **selic2003**: Selic (2003). *The pragmatics of model-driven development*. IEEE Software 20(5):19–25. [doi](https://doi.org/10.1109/MS.2003.1231146)
- **whittle2014**: Whittle, Hutchinson, Rouncefield (2014). *The state of practice in model-driven engineering*. IEEE Software 31(3):79–85. [doi](https://doi.org/10.1109/MS.2013.65)
- **mda2014**: OMG (2014). *MDA Guide rev. 2.0*, OMG ormsc/2014-06-01. [url](https://www.omg.org/cgi-bin/doc?ormsc/14-06-01.pdf)
- **aguilar2010**: Aguilar, Garrigós, Mazón, Trujillo (2010). *An MDA approach for goal-oriented requirement analysis in web engineering*. J. Universal Computer Science 16(17):2475–2494. [doi](https://doi.org/10.3217/jucs-016-17-2475)
- **atkinson2003**: Atkinson, Kühne (2003). *Model-driven development: a metamodeling foundation*. IEEE Software 20(5):36–41. [doi](https://doi.org/10.1109/MS.2003.1231149)
- **mof2019**: OMG (2019). *Meta Object Facility (MOF) Core Specification 2.5.1*, formal/19-10-01. [url](https://www.omg.org/spec/MOF/2.5.1/PDF)
- **emfdoc**: Eclipse Modeling Framework Project. *EMF Documentation, Javadoc 2.9.0: EAttribute, EDataType, EEnum, EClassifier*. [url](https://download.eclipse.org/modeling/emf/emf/javadoc/2.9.0/org/eclipse/emf/ecore/EAttribute.html)
- **kuhne2006**: Kühne (2006). *Matters of (meta-) modeling*. SoSyM 5(4):369–385. [doi](https://doi.org/10.1007/s10270-006-0017-9)
- **mda2003**: Miller, Mukerji (eds.) (2003). *MDA Guide Version 1.0.1*, OMG omg/2003-06-01. [url](https://www.omg.org/cgi-bin/doc?omg/03-06-01.pdf)
- **langer2012**: Langer, Wieland, Wimmer, Cabot (2012). *EMF Profiles: A Lightweight Extension Approach for EMF Models*. JOT 11(1), 8:1–29. [doi](https://doi.org/10.5381/jot.2012.11.1.a8)
- **greifenberg2015**: Greifenberg, Look, Roidl, Rumpe (2015). *Engineering Tagging Languages for DSLs*. MODELS 2015. [doi](https://doi.org/10.1109/MODELS.2015.7338233) ([arXiv:1606.05112](https://arxiv.org/pdf/1606.05112))
- **goncalves2020c**: Gonçalves, Araújo, Castro (2020). *Supporting Creation of New iStar Extensions through a Process*. CBSoft 2020 Extended Annals, pp. 180–195 (thesis summary; no DOI; entered by URL). [pdf](https://sol.sbc.org.br/index.php/cbsoft_estendido/article/download/14627/14472)
- **fowler2005**: Fowler (2005). *Language Workbenches: The Killer-App for Domain Specific Languages?* [url](https://martinfowler.com/articles/languageWorkbench.html)
- **erdweg2013**: Erdweg et al. (2013). *The State of the Art in Language Workbenches*. SLE 2013, LNCS 8225. [doi](https://doi.org/10.1007/978-3-319-02654-1_11) (reused key)
- **kolovos2017**: Kolovos, García-Domínguez, Rose, Paige (2017, online 2015). *Eugenia: towards disciplined and automated development of GMF-based graphical model editors*. SoSyM 16. [doi](https://doi.org/10.1007/s10270-015-0455-3)
- **colantoni2021**: Colantoni, Garmendia, Berardinelli, Wimmer, Bräuer (2021). *Leveraging Model-Driven Technologies for JSON Artefacts: The Shipyard Case Study*. MODELS 2021. [doi](https://doi.org/10.1109/models50736.2021.00033)
- **syme2012**: Syme et al. (2012). *Strongly-Typed Language Support for Internet-Scale Information Sources*. MSR-TR-2012-101. [url](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/information-rich-themes-v4.pdf)
- **zoddocs**: Zod project. *Zod: TypeScript-first schema validation with static type inference*. [url](https://zod.dev/) (documentation, grey)
- **diruscio2022**: Di Ruscio, Kolovos, de Lara, Pierantonio, Tisi, Wimmer (2022). *Low-code development and model-driven engineering: Two sides of the same coin?* SoSyM 21(2):437–446. [doi](https://doi.org/10.1007/s10270-021-00970-2) [open copy](https://eprints.whiterose.ac.uk/id/eprint/183381/1/DiRuscio2022_Article_Low_codeDevelopmentAndModel_dr.pdf)
- **cabot2025vibe**: Cabot (2025). *Vibe Modeling: Challenges and Opportunities*. ER 2025 Workshops, LNCS, 105–118. [doi](https://doi.org/10.1007/978-3-032-08620-4_7) [arXiv](https://arxiv.org/pdf/2507.23120)
- **burgueno2025**: Burgueño, Di Ruscio, Sahraoui, Wimmer (2025). *Automation in Model-Driven Engineering: A Look Back, and Ahead*. ACM TOSEM 34(5):1–25. [doi](https://doi.org/10.1145/3712008) [arXiv](https://arxiv.org/pdf/2405.18539)
- **chen2026memodecode**: Chen, Babikian, Hernández López (2026). *Metamodel-Guided LLM Decoding for Consistent DSL Generation*. arXiv:2610.29749. [arXiv](https://arxiv.org/abs/2610.29749)
- **dirocco2025**: Di Rocco, Di Ruscio, Di Sipio, Nguyen, Rubei (2025). *On the use of large language models in model-driven engineering*. Software and Systems Modeling 24(3):923–948. [doi](https://doi.org/10.1007/s10270-025-01263-8) [arXiv](https://arxiv.org/pdf/2410.17370)
- **camara2023**: Cámara, Troya, Burgueño, Vallecillo (2023). *On the assessment of generative AI in modeling tasks: an experience report with ChatGPT and UML*. SoSyM 22(3):781–793. [doi](https://doi.org/10.1007/s10270-023-01105-5) [open copy](https://riuma.uma.es/xmlui/bitstream/10630/26825/1/s10270-023-01105-5.pdf) (the fetch returned a web page, not a PDF)
- **ciccozzi2018**: Ciccozzi, Famelis, Kappel, Lambers, Mosser, Paige, Pierantonio, Rensink, Salay, Taentzer, Vallecillo, Wimmer (2018). *How do we teach modelling and model-driven engineering? A survey*. MODELS 2018 Companion (Educators Symposium). [doi](https://doi.org/10.1145/3270112.3270129) [open copy](https://ris.utwente.nl/ws/files/248000084/Ciccozzi2018how.pdf)
- **letier2002**: Letier, van Lamsweerde (2002). *Deriving operational software specifications from system goals*. SIGSOFT 2002/FSE-10, pp. 119–128. [doi](https://doi.org/10.1145/587068.587070) [author copy](http://www0.cs.ucl.ac.uk/staff/e.letier/publications/OperationalizationFSE02.pdf)
- **dardenne1993**: Dardenne, van Lamsweerde, Fickas (1993). *Goal-directed requirements acquisition*. Science of Computer Programming 20(1–2):3–50. [doi](https://doi.org/10.1016/0167-6423(93)90021-G)
- **lamsweerde2001**: van Lamsweerde (2001). *Goal-oriented requirements engineering: a guided tour*. RE'01, pp. 249–262. [doi](https://doi.org/10.1109/ISRE.2001.948567)
- **townsend2022**: Townsend, Paterson, Arvind, Nemirovsky, Calinescu, Cavalcanti, Habli, Thomas (2022). *From Pluralistic Normative Principles to Autonomous-Agent Rules*. Minds and Machines 32, 683–715. [doi](https://doi.org/10.1007/s11023-022-09614-w)
- **getiryaman2025**: Getir Yaman, Ribeiro, Cavalcanti, Calinescu, Paterson, Townsend (2025). *Specification, validation and verification of social, legal, ethical, empathetic and cultural requirements for autonomous agents*. Journal of Systems and Software 220, 112229. [doi](https://doi.org/10.1016/j.jss.2024.112229)
- **feng2024**: Feng, Marsso, Getir Yaman, Townsend, Baatartogtokh et al. (2024). *Analyzing and Debugging Normative Requirements via Satisfiability Checking*. ICSE 2024. [doi](https://doi.org/10.1145/3597503.3639093) [arXiv](https://arxiv.org/abs/2401.05673)
- **brambilla2017**: Brambilla, Cabot, Wimmer (2017). *Model-driven software engineering in practice*, 2nd ed. Morgan & Claypool. [doi](https://doi.org/10.2200/S00751ED2V01Y201701SWE004)
