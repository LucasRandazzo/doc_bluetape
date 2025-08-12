# Desenvolvimento de Robôs para Automação Jurídica

## 🏛 1. O que são Tribunais?

Um **tribunal** é um órgão do Poder Judiciário responsável por julgar processos judiciais.

No Brasil, existem diferentes tipos de tribunais:

- **Tribunais de Justiça (TJ)** — Justiça Estadual (ex.: TJSP, TJMG, TJBA).
- **Tribunais Regionais Federais (TRF)** — Justiça Federal (ex.: TRF1, TRF2, TRF3).
- **Tribunais do Trabalho (TRT)** — Justiça do Trabalho (ex.: TRT3, TRT15).
- **Tribunais Eleitorais (TRE)** — Justiça Eleitoral (ex.: TRE-MG, TRE-SP).
- **Tribunais Superiores** — Nível mais alto de julgamento (STF, STJ, TST).

💡 **Exemplo no dia a dia:**  
Nosso robô pode precisar acessar o site do TJSP para baixar um processo, enquanto outro robô acessa o JFRJ para buscar uma audiência.

🤔 **Possível dúvida:**  
"Mas cada tribunal possui um site próprio? Como eu sei onde encontrar o processo?"

✅ **Explicação:**  
Sim, cada tribunal geralmente possui um **portal oficial** na internet.  
Mas esses portais **não são todos iguais**: cada um utiliza um **sistema eletrônico próprio** para tramitação e consulta processual.  
Esses sistemas podem mudar de um tribunal para outro — e até dentro do mesmo tribunal pode haver **mais de um sistema ativo**.

E é exatamente aí que entram os **Sistemas Jurídicos**, que vamos ver na próxima seção.
---

## 🖥 2. Sistemas Jurídicos

Cada tribunal possui um **sistema eletrônico** para tramitação e consulta processual.  
Esses sistemas variam conforme a tecnologia escolhida, tipos de processos e decisões administrativas.

Alguns sistemas encontrados:
- **PJe** (Processo Judicial Eletrônico)  
- **e-SAJ**  
- **Projudi**  
- **e-Proc**  

---

### 📌 Um tribunal pode ter mais de um sistema?
Sim, e isso é **muito comum**.

**Motivos:**
1. Tipos de processos diferentes.
2. Migração de plataforma.
3. Competências específicas (ex.: juizados especiais).
4. Diferença entre processos físicos digitalizados e processos nativos eletrônicos.

---

### 📍 Exemplo Real — TJMG (Tribunal de Justiça de Minas Gerais)

O TJMG atualmente utiliza **três sistemas principais**:

- **PJe (Processo Judicial Eletrônico)** — sistema usado historicamente para a maioria das varas de **primeira instância**.
- **e-Proc** — sistema que está substituindo gradualmente o PJe na primeira instância.
- **JPe** — sistema utilizado para **processos em segunda instância** (Tribunal de Justiça), geralmente para recursos e ações que subiram da primeira instância.

**Por que isso acontece?**  
O tribunal está migrando do **PJe para o e-Proc** na primeira instância, mas essa transição é gradual:
- Processos antigos continuam no PJe.
- Novos processos ou varas já migradas passam para o e-Proc.
- Processos que estão em **segunda instância** permanecem no **JPe**.

💡 **Impacto para automação:**
- É obrigatório identificar o sistema do processo antes da automação.
- Layouts, logins e fluxos são diferentes.
- Pode ser necessário desenvolver **fluxos separados** dentro de um mesmo robô.
- O **JPe** tem requisitos próprios para login, pesquisa e captura de informações, diferentes dos usados na primeira instância.

---

## ⚖ 3. Instâncias de um Processo

Um processo pode passar por diferentes níveis de julgamento:

1. **Primeira Instância** — onde o processo começa, julgado por um juiz.
2. **Segunda Instância** — recurso julgado por desembargadores.
3. **Instâncias Superiores** — STF, STJ, TST.

💡 **Por que importa para nós?**  
Sistemas e fluxos mudam de acordo com a instância do processo.

---

## 🔒 4. Segredo de Justiça

Alguns processos têm acesso restrito para proteger informações sensíveis.

Exemplos:
- Direito de família.
- Crimes sexuais.
- Processos com menores de idade.

💡 **Impacto:**  
Para acessar, o robô precisa usar um **certificado digital autorizado**.

---

## 🔐 5. Certificados Digitais

Identidade eletrônica que comprova a identidade do usuário no mundo digital.

Funções:
- Login em sistemas jurídicos.
- Acesso a processos em segredo de justiça.

---

## 🤖 6. Exemplos de Robôs que Desenvolvemos

Aqui estão alguns casos reais de robôs que criamos e que você encontrará no nosso código:

### 6.1 Robô de Cópia Integral
- Faz download completo do processo em PDF.
- Funciona em vários tribunais e sistemas diferentes.
- Identifica automaticamente o sistema e adapta o fluxo.

### 6.2 Robô de Busca de Audiências
- Realiza consultas diárias de audiências para um cliente em diversos tribunais.  
- Identifica as audiências futuras e registra automaticamente em um sistema auxiliar, de onde serão integradas à agenda eletrônica do advogado.


💡 **Importante:**  
Cada robô pode ter fluxos e requisitos técnicos muito diferentes dependendo:
- Do tribunal.
- Do sistema (PJe, e-Proc, e-SAJ…).
- Do tipo de processo.
- Do nível de sigilo.

---

## 📚 Glossário Rápido

| Termo                | Significado                                                                 |
|----------------------|-----------------------------------------------------------------------------|
| Tribunal             | Órgão que julga processos.                                                  |
| Sistema Judicial     | Plataforma online para tramitação processual.                               |
| Instância            | Nível de julgamento (1ª, 2ª ou superiores).                                 |
| Segredo de Justiça   | Acesso restrito a processos sigilosos.                                      |
| Certificado Digital  | Identidade eletrônica para login e assinatura.                              |
| Andamento Processual | Histórico de movimentações do processo.   
