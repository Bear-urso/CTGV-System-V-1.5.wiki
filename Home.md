Welcome to the CTGV-System-V-1.5 wiki!
# 📚 CTGV-System Wiki

Welcome to the official wiki for the **CTGV-System** (Versatile Geometric Topological Computing). This wiki provides comprehensive documentation for understanding, installing, and using the CTGV computational framework.

---

## 🌐 Overview

- **Home** – Introduction to CTGV-System
- **Philosophy** – Design principles and theoretical background
- **Changelog** – Version history and updates

---

## 🚀 Getting Started

- **Installation** – How to install CTGV-System
- **Quick Start** – Your first CTGV simulation
- **Examples** – Practical code examples
- **Troubleshooting** – Common issues and solutions

---

## 📐 Core Concepts

- **Gebits** – Understanding geometric units
- **Shapes** – Shape types and their behaviors
- **Field Interference** – Mathematical model of field interactions
- **Propagation Algorithm** – How activation spreads through the network
- **Temporal Binding Arbiter** – Ambiguity resolution mechanism

---

## 🔧 API Reference

- **CTGVEngine** – Main engine class
- **Gebit Class** – Geometric unit class
- **Shape Enum** – Available shape types
- **VectorField** – Field implementation
- **GeometricDataModeler** – Data conversion utilities

---

## 🧪 Advanced Topics

- **Custom Shapes** – Creating new shape types
- **Parameter Tuning** – Optimizing system behavior
- **Performance Guide** – Scaling and optimization
- **Extensions** – Extending CTGV functionality

---

## 📊 Analysis & Metrics

- **Coherence Metrics** – Measuring system organization
- **Visualization** – Tools for visualizing CTGV networks
- **Data Export** – Exporting simulation results

---

## 🔬 Research & Theory

- **Formal Specification** – Complete mathematical formalism
- **Experimental Results** – Published findings
- **Applications** – Use cases and domains
- **Future Work** – Planned developments

---

## 👥 Community

- **Contributing** – How to contribute to CTGV
- **Code of Conduct** – Community guidelines
- **Citation** – How to cite CTGV in publications
- **FAQ** – Frequently asked questions

---

## 🔗 Resources

- **Repository** – Source code
- **Paper** – Research paper (if published)
- **Issues** – Bug reports and feature requests
- **Discussions** – Community forum

---

## 📄 License

This project is available for academic and research use. For commercial applications, please contact the author.

- **Author**: Begnomar dos Santos Porto  
- **ORCID**: 0009-0002-6109-7443  
- **Version**: V1.3 (January 2026)  

Last updated: January 2026  
*CTGV-System © 2026*


# 🧠 VERSÂO Em Português:

---

## 📌 Visão Geral

O **CTGV-System** é um sistema computacional dinâmico e adaptativo que combina geometria, topologia e interferência de campos para modelagem e processamento de dados estruturados. Cada elemento do sistema é formalizado matematicamente e implementado em Python, garantindo alinhamento total entre teoria e código.

> 📘 **Especificação Formal:** [CTGV-System v1.3A Formal Specification](CTGV-System_v1.3A_Formal_Specification.pdf)

---

## 🧩 Componentes Principais

| Componente | Descrição |
|------------|-----------|
| **Gebit** | Unidade geométrica fundamental com formato, campo vetorial e histórico |
| **CTGVEngine** | Motor de propagação com regras dependentes do formato |
| **TemporalBindingArbiter (TBA)** | Mecanismo de resolução de ambiguidades narrativas |
| **GeometricDataModeler** | Conversor de dados para topologia geométrica |

---

## 📐 Formalização Matemática

### Gebit
Um gebit \( G_i \) é definido como:

\[
G_i = (\mathrm{shape}_i, x_i(t), \vec{f}_i(t), H_i(t), C_i)
\]

- **shape**: tipo geométrico (ORIGIN, FLOW, DECISOR, etc.)
- **x_i(t)**: estado escalar (ativação)
- **f_i(t)**: campo vetorial
- **H_i(t)**: histórico de estados
- **C_i**: restrições geométricas

### Interferência entre Gebits
\[
\mathcal{I}_{ij}(t) = w_{ij} \cdot (\vec{f_i} \cdot \vec{f_j}) \cdot \cos(\phi_i - \phi_j) \cdot c_i
\]

### Regras de Atualização por Formato
Cada formato segue uma regra específica:

| Formato | Regra Matemática | Código Referência |
|---------|------------------|-------------------|
| DECISOR | \( \min\left((x + I)^{\gamma(k)} \cdot d, 1\right) \) | Linhas 287–291 |
| RESONATOR | \( \frac{(x + I) \cdot d \cdot r}{1 + \|(x + I) \cdot d \cdot r\|} \) | Linhas 292–296 |
| LOOP | \( (0.7x + 0.3I + 0.1 \cdot \mathrm{avg}(H_{[-10:]})) \cdot d \) | Linhas 297–301 |
| INHIBITOR | \( \max(0, (x + I) \cdot d \cdot 0.3) \) | Linhas 302–304 |

---

## 📊 Métricas do Sistema

### Coerência Global
\[
\kappa(t) = 0.6 \cdot \left(1 - \frac{\sigma_x}{\mu_x}\right) + 0.4 \cdot \left(1 - \frac{\sigma_k}{\mu_k}\right)
\]

### Força Narrativa (TBA)
\[
\Psi(s_k) = 0.4 \cdot R(s_k) + 0.4 \cdot C(s_k) + 0.2 \cdot S(s_k)
\]

### Ambiguidade
\[
\mathcal{A} = \frac{\Psi_{(2)}}{\Psi_{(1)}}
\]

---

## 🧠 Algoritmo de Propagação

1. Inicializa conjunto ativo \( A \) com nós iniciais
2. Para cada nó ativo:
   - Calcula entrada total via interferência
   - Atualiza estado conforme regra do formato
   - Atualiza campo vetorial
   - Propaga ativação se variação superar limiar
3. Repete até convergência ou limite de iterações

> 🔍 Implementação detalhada nas linhas 196–276 do código.

---

## 🧾 Parâmetros do Sistema

### DECAY por Formato
| Formato | DECAY |
|---------|-------|
| ORIGIN | 1.00 |
| FLOW | 0.98 |
| DECISOR | 0.90 |
| RESONATOR | 1.05 |
| INHIBITOR | 0.40 |
| LOOP | 0.98 |

### Restrições Geométricas
| Formato | Máx. Conexões | Ciclos Permitidos | Simetria Obrigatória |
|---------|---------------|-------------------|---------------------|
| FLOW | 2 | ❌ | ❌ |
| DECISOR | 3 | ✅ | ✅ |
| RESONATOR | 4 | ✅ | ✅ |
| LOOP | 2 | ✅ | ✅ |

---

## 🧪 Resultados Experimentais

- **Rede simples:** coerência = `0.769`
- **Teste TBA:** ambiguidade = `1.000` (narrativas equilibradas)
- **Processamento de padrões:** diferença média = `0.5239`
- **Loop de feedback:** propagação limitada a vizinhos diretos



---

## 🚀 Como Usar

```python
from ctgv import CTGVEngine, Gebit, Shape

# Crie gebits
g1 = Gebit(Shape.DECISOR, intensity=1.0)
g2 = Gebit(Shape.FLOW, intensity=0.8)

# Configure motor
engine = CTGVEngine()
engine.add_gebit(g1)
engine.add_gebit(g2)

# Execute propagação
result = engine.propagate(start_nodes=[g1], max_iterations=100)# ## # ### #


**Versão:** `V1.3`  
**Autor:** Begnomar dos Santos Porto  
**ORCID:** 0009-0002-6109-7443  
**Data:** 21 de janeiro de 2026