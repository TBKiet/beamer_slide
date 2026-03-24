# ChatKBQA Notes

<aside>
🎯

**TL;DR:** ChatKBQA = **generate-then-retrieve**. First generate a logical-form skeleton with a fine-tuned open-source LLM, then **ground** entity/relation phrases via phrase-level retrieval.

</aside>

## 1. Task overview

**Knowledge Base Question Answering (KBQA)** aims to answer natural language questions over a large-scale knowledge base such as Freebase, Wikidata, or DBpedia.

A KB is usually represented as a **knowledge graph (KG)** built from triples of the form:

(head entity, relation, tail entity)

For example:

- (Barack Obama, place_of_birth, Honolulu)
- (Justin Bieber, profession, Singer)

In general, KBQA can be summarized into two core challenges:

- **Knowledge retrieval**: identifying the relevant entities, relations, or subgraphs from the KB
- **Semantic parsing**: converting a natural language question into a structured logical form that can be executed against the KB

In the case of **ChatKBQA**, the main problem is:

> **Given a natural language question, generate the correct logical form, then ground its entities and relations to the knowledge base in order to produce the final answer.**
> 

---

## 2. Background: previous KBQA methods

Previous KBQA methods mainly focused on two major components: **knowledge retrieval** and **semantic parsing**.

### 2.1 Knowledge retrieval in previous KBQA systems

The goal of knowledge retrieval is to align the natural language question with structured elements in the KB, such as entities, relations, or triples.

Common techniques include:

- **Named Entity Recognition (NER)**: detecting entity mentions in the question
- **Entity Linking (EL)**: mapping detected mentions to the correct KB entities
- **Subgraph Retrieval**: retrieving a local subgraph or candidate triples relevant to the question

These methods try to reduce the search space before semantic parsing or answer prediction.

### 2.2 Semantic parsing in previous KBQA systems

Semantic parsing transforms an unstructured natural language question into a structured representation, such as:

- **SPARQL**
- **S-expression**
- other logical forms

A common approach is to use **seq2seq models** such as **T5** to generate the logical form directly, which is then converted into a SPARQL query to retrieve the final answer.

---

## 3. Related work

### 3.1 KBQA paradigms

The paper categorizes KBQA methods into three broad groups:

1. **IR-based methods**
    
    These methods focus on retrieving relevant triples, texts, or subgraphs from the KB and then inferring the answer from the retrieved evidence.
    
2. **SP-based methods**
    
    These methods focus on **semantic parsing**, i.e., translating the question into an executable logical form such as SPARQL or S-expression.
    
    This group can be further divided into:
    
    - **step-wise query graph generation**
    - **seq2seq-based logical form generation**, such as using T5 to generate the whole S-expression
3. **LLM-based methods**
    
    These methods use the reasoning ability of large language models to answer questions, often by retrieving information from the graph step by step.
    

### 3.2 Position of ChatKBQA

ChatKBQA belongs mainly to the **semantic parsing-based (SP-based)** line of research, but differs from earlier methods in one key way:

> It is the first SP-based KBQA framework to leverage **fine-tuned open-source LLMs** for logical form generation, followed by retrieval.
> 

Its core design is a **generate-then-retrieve** paradigm:

1. first generate the logical form skeleton
2. then retrieve and replace entities and relations with exact KB items

This is the opposite of many earlier pipelines that retrieve knowledge first and then perform generation.

### 3.3 Large Language Models and fine-tuning

The paper also builds on recent progress in LLMs:

- decoder-only models such as ChatGPT showed strong instruction-following and generation ability
- open-source LLMs such as **LLaMA**, **ChatGLM**, and **Baichuan** can be adapted to specific tasks through **supervised fine-tuning (SFT)**

To make fine-tuning efficient, the paper uses **PEFT (Parameter-Efficient Fine-Tuning)** methods such as:

- **LoRA**
- **QLoRA**
- **P-Tuning v2**
- **Freeze**

These methods improve task-specific performance without the cost of fully training all model parameters.

### 3.4 Knowledge retrieval for KBQA

The paper reviews several retrieval tools used in KBQA:

- **Lexical retrieval**: e.g. BM25
- **Dense retrieval**: e.g. DPR, SimCSE, Contriever
- **Specialized entity retrieval tools**: e.g. ELQ, FACC1

The main improvement of ChatKBQA is that it does **not** retrieve entities and relations directly from the original question.

Instead, it performs **unsupervised phrase-level retrieval after the logical form has been generated**.

This makes retrieval more focused and better aligned with the question structure inferred by the LLM.

---

## 4. Problems of previous KBQA methods

The paper highlights several limitations of earlier KBQA systems.

### 4.1 Inefficient knowledge retrieval

Traditional methods often begin by identifying entity spans in the question and then performing entity and relation retrieval.

However, the structure of natural language is often very different from the structure of KB facts. As a result, previous approaches usually require several dedicated models, such as:

- entity mention detector
- entity linker
- relation retriever
- subgraph retriever

This makes the retrieval process complicated and often inefficient.

### 4.2 Retrieval errors hurt semantic parsing

Many earlier methods feed retrieved triples or subgraphs into the seq2seq model together with the original question.

This creates two problems:

- if the retrieved knowledge is wrong or noisy, it can mislead the semantic parser
- if too many triples are retrieved, the model must process a much longer input context

So retrieval, instead of helping, may sometimes reduce semantic parsing performance.

### 4.3 Overly complex pipelines

Previous work often decomposed KBQA into many separate sub-tasks, creating long and fragile pipelines.

This causes several issues:

- difficult reproduction
- difficult migration to new datasets or KBs
- error propagation across stages
- higher engineering complexity

---

## 5. ChatKBQA method

ChatKBQA simplifies KBQA into **two main phases**:

1. **Generate logical forms**
2. **Retrieve entities and relations**

### 5.1 Generation phase

In the first phase, ChatKBQA uses an instruction-tuned LLM to generate a **logical form without exact KB IDs**.

The key idea is:

> Let the LLM focus on understanding the semantic structure of the question and generating the logical query skeleton first.
> 

The paper shows that after instruction tuning, the LLM can generate logical forms whose:

- overall skeleton is mostly correct
- entity and relation phrases are semantically close to the ground truth
- structure is good enough for later grounding

So the LLM is mainly responsible for **semantic parsing**.

### 5.2 Retrieval phase

In the second phase, ChatKBQA performs **unsupervised phrase-level retrieval** to replace entity phrases and relation phrases in the generated logical form with exact KB entities and relations.

The key idea is:

> Use retrieval only after the question has already been converted into a structured logical form.
> 

This retrieval process fills in the “blanks” of the logical form:

- entity phrase → KB entity ID
- relation phrase → KB relation name

As a result, the final logical form becomes executable and can be converted into SPARQL.

### 5.3 Key characteristics of ChatKBQA

ChatKBQA has several important properties:

- **generate-then-retrieve**
- **reduced pipeline complexity**
- **unsupervised retrieval**
- **plug-and-play design**
- **compatibility with different LLMs and retrievers**

This makes the framework more flexible and easier to adapt.

---

## 6. Datasets

The paper evaluates ChatKBQA on two benchmark datasets.

### 6.1 WebQSP

**WebQSP (WebQuestions Semantic Parses)** is designed to evaluate the importance of semantic parses rather than just answer supervision.

Key statistics:

- **Total questions**: 4,737
- **Train**: 3,098
- **Test**: 1,639
- **Logical skeleton types**: 34
- **Entities**: 2,461
- **Relations**: 628

This dataset is relatively smaller and structurally simpler.

### 6.2 CWQ

**Complex WebQuestions (CWQ)** is larger and more difficult, with more complex reasoning requirements.

Key statistics:

- **Total questions**: 34,689
- **Train**: 27,639
- **Validation**: 3,519
- **Test**: 3,531
- **Logical skeleton types**: 174
- **Entities**: 11,422
- **Relations**: 845

CWQ contains more diverse and compositional questions than WebQSP.

---

## 7. Input and output of ChatKBQA

### Input

A **natural language question**.

Example:

> Who plays Ken Barlow in Coronation Street?
> 

### Intermediate output

A generated **logical form skeleton** in S-expression style, where entities and relations may still appear as phrases rather than exact KB items.

### Final output

A fully grounded logical form that can be:

1. converted into a SPARQL query
2. executed against the KB
3. used to produce the final answer set

---

## 8. Architecture analysis

### 8.1 Overall framework

ChatKBQA is a **generate-then-retrieve** KBQA framework built on fine-tuned LLMs.

The overall process is:

1. fine-tune an open-source LLM on **(question, logical form)** pairs using instruction tuning
2. use the fine-tuned LLM to generate candidate logical forms for new questions
3. retrieve entities and relations at the phrase level from the generated logical forms
4. convert grounded logical forms into SPARQL queries
5. execute the SPARQL queries on the KB
6. return the final answers

This design allows the system to produce answers that are both:

- **knowledge-grounded**
- **interpretable**

### 8.2 Efficient fine-tuning on LLMs

The instruction tuning stage is implemented with parameter-efficient methods, which makes training feasible on open-source LLMs.

Instead of fully fine-tuning all parameters, the framework can use methods like LoRA or QLoRA to reduce memory and computational cost.

This is important because KBQA datasets are relatively small compared with the size of modern LLMs.

---

## 9. Preliminaries

### 9.1 Knowledge base

A knowledge base KKK is defined as an RDF graph consisting of triples:

(s,r,o)(s, r, o)

(s,r,o)

where:

- sss: subject
- rrr: relation
- ooo: object

These triples form a structured knowledge graph.

### 9.2 Logical form

A logical form is a structured representation of a natural language question.

In this paper, logical forms are represented using **S-expressions**.

Common operators include:

- **JOIN**: one-hop triple query
- **R**: reverse relation
- **AND**: intersection
- **COUNT**: counting
- **ARGMAX / ARGMIN**: selecting maximum or minimum values
- **GT, GE, LT, LE**: comparison operators

Examples:

- (?,r,o)(? , r, o)(?,r,o) can be represented as `(JOIN r o)`
- (s,r,?)(s, r, ?)(s,r,?) can be represented as `(JOIN (R r) s)`

### 9.3 Problem statement

Given:

- a natural language question QQQ
- a knowledge base KKK

the KBQA task can be defined in three steps:

1. **Semantic Parsing**
    
    Convert the question into a logical form:
    

F=Sp(Q)F = Sp(Q)

F=Sp(Q)

1. **Query Conversion**
    
    Convert the logical form into an equivalent SPARQL query:
    

q=Convert(F)q = Convert(F)

q=Convert(F)

1. **Execution**
    
    Execute the query against the KB to obtain the final answer set:
    

A=q(K)A = q(K)

A=q(K)

---

## 10. Why ChatKBQA matters

The main contribution of ChatKBQA is not just using an LLM, but **using the LLM in the right place**.

Instead of asking the model to memorize entities or depend heavily on pre-retrieved triples, ChatKBQA lets the LLM do what it is best at:

- understanding the structure of the question
- generating the logical form skeleton

Then retrieval is used only for what retrieval is best at:

- grounding entities
- grounding relations
- mapping phrases to exact KB symbols

This division of labor makes the pipeline:

- simpler
- more robust
- more interpretable
- more effective

---

## 11. Remaining points to expand

These are good topics to add next in your full report:

### 11.1 Freebase, Wikidata, DBpedia

You can add a short subsection like this:

- **Freebase**: a large collaborative knowledge base, widely used in KBQA research
- **Wikidata**: a collaboratively edited structured knowledge base maintained by Wikimedia
- **DBpedia**: a structured KB extracted from Wikipedia

These are common resources used to build knowledge graphs for QA systems.

### 11.2 Knowledge graphs

A knowledge graph is a graph-structured representation of knowledge built from triples:

(head entity, relation, tail entity)(\text{head entity}, \text{relation}, \text{tail entity})

(head entity, relation, tail entity)

It enables machines to represent entities and their relationships in a structured, queryable form.

### 11.3 Problem remaining

Bạn đang để trống phần này, mình gợi ý viết như sau:

**Remaining Challenges of ChatKBQA**

Although ChatKBQA simplifies the KBQA pipeline and improves performance, several challenges remain:

- the generated logical form may still contain structural errors
- entity retrieval remains difficult because KB entity space is extremely large
- relation retrieval still suffers from semantic ambiguity
- the system depends on successful conversion from logical form to executable SPARQL
- beam search and retrieval permutations may increase inference cost

---

## 12. One-paragraph summary

**ChatKBQA is a generate-then-retrieve framework for knowledge base question answering. It first fine-tunes an open-source LLM to translate natural language questions into logical form skeletons, then uses unsupervised phrase-level retrieval to ground entity and relation phrases to exact knowledge base items. The grounded logical forms are converted into SPARQL and executed against the KB to obtain interpretable and knowledge-grounded answers. Compared with previous KBQA methods, ChatKBQA reduces pipeline complexity, avoids early retrieval noise, and better separates semantic parsing from knowledge grounding.**